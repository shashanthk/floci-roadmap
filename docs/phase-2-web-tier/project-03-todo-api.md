# Project 3 — Todo REST API

## What You Will Build

A full CRUD REST API for a Todo list, backed by PostgreSQL (RDS) and with Redis (ElastiCache) caching on the read paths.

**Services used:** API Gateway · Lambda (Python) · RDS PostgreSQL · ElastiCache Redis

```
POST   /todos            Create a todo      → RDS INSERT  + cache evict
GET    /todos            List all todos     → Redis cache → RDS fallback
GET    /todos/{id}       Get one todo       → Redis cache → RDS fallback
PUT    /todos/{id}       Mark done/update   → RDS UPDATE  + cache evict
DELETE /todos/{id}       Delete a todo      → RDS DELETE  + cache evict
```

---

## Project Structure

```
project-03-todo-api/
├── lambda/
│   ├── handler.py       ← main Lambda entry point
│   ├── db.py            ← RDS helpers
│   ├── cache.py         ← Redis helpers
│   └── requirements.txt
└── sql/
    └── schema.sql       ← table definitions
```

---

## Step 1 — Set Up RDS PostgreSQL

```bash
aws rds create-db-instance \
  --db-instance-identifier todo-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password password123 \
  --allocated-storage 20 \
  --no-multi-az \
  --no-publicly-accessible

# Wait for it to be available
aws rds wait db-instance-available --db-instance-identifier todo-db
```

Apply the schema:
```bash
psql "postgres://admin:password123@localhost:5432/postgres" << 'EOF'
CREATE DATABASE todoapp;
EOF

psql "postgres://admin:password123@localhost:5432/todoapp" << 'EOF'
CREATE TABLE todos (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title       TEXT NOT NULL,
    description TEXT NOT NULL DEFAULT '',
    done        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
EOF
```

---

## Step 2 — Set Up ElastiCache Redis

```bash
aws elasticache create-cache-cluster \
  --cache-cluster-id todo-cache \
  --engine redis \
  --cache-node-type cache.t3.micro \
  --num-cache-nodes 1
```

---

## Step 3 — Lambda Code

```python
# lambda/requirements.txt
psycopg2-binary
redis
```

```python
# lambda/db.py
import os
import psycopg2
import psycopg2.extras

_conn = None

def get_conn():
    global _conn
    if _conn is None or _conn.closed:
        _conn = psycopg2.connect(
            host=os.environ.get("DB_HOST", "localhost"),
            port=int(os.environ.get("DB_PORT", "5432")),
            dbname=os.environ.get("DB_NAME", "todoapp"),
            user=os.environ.get("DB_USER", "admin"),
            password=os.environ.get("DB_PASSWORD", "password123"),
            connect_timeout=5,
        )
    return _conn

def dict_cursor(conn):
    return conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor)

def todo_row_to_dict(row):
    d = dict(row)
    d["id"] = str(d["id"])
    d["created_at"] = d["created_at"].isoformat()
    d["updated_at"] = d["updated_at"].isoformat()
    return d
```

```python
# lambda/cache.py
import os
import json
import redis as redis_lib

_r = None

def get_redis():
    global _r
    if _r is None:
        _r = redis_lib.Redis(
            host=os.environ.get("REDIS_HOST", "localhost"),
            port=int(os.environ.get("REDIS_PORT", "6379")),
            db=0,
            decode_responses=True,
        )
    return _r

TODO_TTL  = 120    # seconds for a single todo
LIST_TTL  = 30     # seconds for the list
LIST_KEY  = "todos:all"

def cache_get(key):
    val = get_redis().get(key)
    return json.loads(val) if val else None

def cache_set(key, value, ttl):
    get_redis().set(key, json.dumps(value), ex=ttl)

def cache_delete(*keys):
    get_redis().delete(*keys)

def invalidate_todo(todo_id):
    cache_delete(f"todo:{todo_id}", LIST_KEY)
```

```python
# lambda/handler.py
import json
import os
from db import get_conn, dict_cursor, todo_row_to_dict
from cache import cache_get, cache_set, cache_delete, invalidate_todo, TODO_TTL, LIST_TTL, LIST_KEY


def ok(data, status=200):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(data),
    }

def error(msg, status=400):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"error": msg}),
    }


def list_todos():
    cached = cache_get(LIST_KEY)
    if cached is not None:
        return ok(cached)

    conn = get_conn()
    with dict_cursor(conn) as cur:
        cur.execute(
            "SELECT id, title, description, done, created_at, updated_at "
            "FROM todos ORDER BY created_at DESC"
        )
        rows = [todo_row_to_dict(r) for r in cur.fetchall()]

    cache_set(LIST_KEY, rows, LIST_TTL)
    return ok(rows)


def get_todo(todo_id):
    key    = f"todo:{todo_id}"
    cached = cache_get(key)
    if cached is not None:
        return ok(cached)

    conn = get_conn()
    with dict_cursor(conn) as cur:
        cur.execute(
            "SELECT id, title, description, done, created_at, updated_at "
            "FROM todos WHERE id = %s",
            (todo_id,)
        )
        row = cur.fetchone()

    if row is None:
        return error("todo not found", 404)

    data = todo_row_to_dict(row)
    cache_set(key, data, TODO_TTL)
    return ok(data)


def create_todo(body):
    title = (body.get("title") or "").strip()
    if not title:
        return error("title is required")

    desc = (body.get("description") or "").strip()
    conn = get_conn()
    with dict_cursor(conn) as cur:
        cur.execute(
            "INSERT INTO todos (title, description) VALUES (%s, %s) "
            "RETURNING id, title, description, done, created_at, updated_at",
            (title, desc)
        )
        conn.commit()
        row = cur.fetchone()

    data = todo_row_to_dict(row)
    cache_delete(LIST_KEY)
    return ok(data, 201)


def update_todo(todo_id, body):
    fields = []
    values = []

    if "title" in body:
        fields.append("title = %s")
        values.append(body["title"])
    if "description" in body:
        fields.append("description = %s")
        values.append(body["description"])
    if "done" in body:
        fields.append("done = %s")
        values.append(bool(body["done"]))

    if not fields:
        return error("nothing to update")

    values.append(todo_id)
    conn = get_conn()
    with dict_cursor(conn) as cur:
        cur.execute(
            f"UPDATE todos SET {', '.join(fields)} WHERE id = %s "
            "RETURNING id, title, description, done, created_at, updated_at",
            values
        )
        conn.commit()
        row = cur.fetchone()

    if row is None:
        return error("todo not found", 404)

    data = todo_row_to_dict(row)
    invalidate_todo(todo_id)
    return ok(data)


def delete_todo(todo_id):
    conn = get_conn()
    with conn.cursor() as cur:
        cur.execute("DELETE FROM todos WHERE id = %s", (todo_id,))
        conn.commit()
        deleted = cur.rowcount > 0

    if not deleted:
        return error("todo not found", 404)

    invalidate_todo(todo_id)
    return {"statusCode": 204, "body": ""}


def lambda_handler(event, context):
    http   = event["requestContext"]["http"]
    method = http["method"]
    path   = http["path"]
    params = event.get("pathParameters") or {}

    try:
        if method == "GET" and path == "/todos":
            return list_todos()

        if method == "GET" and path.startswith("/todos/"):
            return get_todo(params["id"])

        if method == "POST" and path == "/todos":
            body = json.loads(event.get("body") or "{}")
            return create_todo(body)

        if method == "PUT" and path.startswith("/todos/"):
            body = json.loads(event.get("body") or "{}")
            return update_todo(params["id"], body)

        if method == "DELETE" and path.startswith("/todos/"):
            return delete_todo(params["id"])

    except Exception as exc:
        try:
            get_conn().rollback()
        except Exception:
            pass
        return error(str(exc), 500)

    return error("not found", 404)
```

---

## Step 4 — Package and Deploy

```bash
cd lambda/
pip3 install -r requirements.txt -t ./pkg/
cp handler.py db.py cache.py ./pkg/
cd pkg && zip -r ../../todo-api.zip . && cd ../..

aws lambda create-function \
  --function-name todo-api \
  --runtime python3.12 \
  --handler handler.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://todo-api.zip \
  --environment Variables='{
    "DB_HOST":     "host.docker.internal",
    "DB_PORT":     "5432",
    "DB_NAME":     "todoapp",
    "DB_USER":     "admin",
    "DB_PASSWORD": "password123",
    "REDIS_HOST":  "host.docker.internal",
    "REDIS_PORT":  "6379"
  }' \
  --timeout 30 \
  --memory-size 256
```

Create the API Gateway:
```bash
API_ID=$(aws apigatewayv2 create-api \
  --name todo-api \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins='["*"]',AllowMethods='["GET","POST","PUT","DELETE"]',AllowHeaders='["Content-Type"]' \
  --query 'ApiId' --output text)

LAMBDA_ARN=$(aws lambda get-function \
  --function-name todo-api \
  --query 'Configuration.FunctionArn' --output text)

INT_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN \
  --payload-format-version 2.0 \
  --query 'IntegrationId' --output text)

for ROUTE in "GET /todos" "POST /todos" "GET /todos/{id}" "PUT /todos/{id}" "DELETE /todos/{id}"; do
  aws apigatewayv2 create-route \
    --api-id $API_ID \
    --route-key "$ROUTE" \
    --target "integrations/$INT_ID"
done

aws apigatewayv2 create-stage \
  --api-id $API_ID --stage-name '$default' --auto-deploy

aws lambda add-permission \
  --function-name todo-api \
  --statement-id apigw-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"

echo "API Base URL: http://localhost:4566/restapis/$API_ID/\$default/_user_request_"
```

---

## Step 5 — Test the API

```bash
BASE="http://localhost:4566/restapis/$API_ID/\$default/_user_request_"

# Create todos
TODO1=$(curl -s -X POST "$BASE/todos" \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn DynamoDB","description":"Phase 1 topic"}')
echo $TODO1 | python3 -m json.tool

TODO2=$(curl -s -X POST "$BASE/todos" \
  -H "Content-Type: application/json" \
  -d '{"title":"Build URL shortener"}')

# Get the ID of the first todo
ID=$(echo $TODO1 | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")

# List all (first call hits DB, second hits Redis cache)
curl -s "$BASE/todos" | python3 -m json.tool

# Get one
curl -s "$BASE/todos/$ID" | python3 -m json.tool

# Mark done
curl -s -X PUT "$BASE/todos/$ID" \
  -H "Content-Type: application/json" \
  -d '{"done": true}' | python3 -m json.tool

# Verify cache was invalidated (should show done=true)
curl -s "$BASE/todos/$ID" | python3 -m json.tool

# Delete
curl -s -X DELETE "$BASE/todos/$ID"
# Returns 204 No Content

# Confirm it's gone
curl -s "$BASE/todos/$ID"
# {"error": "todo not found"}
```

---

## What You Learned

- Building a multi-file Lambda package with multiple helper modules
- Full CRUD operations against PostgreSQL from Lambda
- Cache-aside read pattern with Redis
- Cache invalidation on write operations
- Using path parameters in API Gateway routes (`{id}`)
- Handling DB errors and rolling back transactions in Lambda

---

Continue to [Phase 3 →](../phase-3-messaging/README.md)

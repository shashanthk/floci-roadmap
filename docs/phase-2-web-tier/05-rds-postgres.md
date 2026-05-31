# RDS — Relational Database Service (PostgreSQL)

## What Is RDS?

RDS is AWS's managed relational database service. Instead of installing and maintaining a database server yourself, RDS handles provisioning, backups, patching, and failover. Floci backs RDS with a real PostgreSQL Docker container, so you get full SQL compatibility.

**When to use RDS instead of DynamoDB:**
- Your data has complex relationships that need JOINs
- You need ACID transactions across multiple tables
- You need ad-hoc queries (reporting, analytics)
- The schema is well-defined and fairly stable

---

## Core Concepts

| Term | Meaning |
|------|---------|
| DB Instance | A running database server |
| DB Identifier | Unique name for your RDS instance |
| Engine | Database software — PostgreSQL, MySQL, etc. |
| Master credentials | Username and password for the DB admin |
| Endpoint | Hostname and port to connect to the DB |
| Subnet Group | Which VPC subnets the DB lives in (Floci ignores this) |
| Security Group | Firewall rules (Floci ignores this) |

---

## Creating a PostgreSQL Instance in Floci

```bash
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password password123 \
  --allocated-storage 20 \
  --no-multi-az \
  --no-publicly-accessible
```

Check the status (wait for `available`):
```bash
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].DBInstanceStatus'
```

Get the endpoint:
```bash
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].Endpoint'
# In Floci: {"Address": "localhost", "Port": 5432}
```

---

## Connecting with psql

```bash
# Install psql if needed
# Mac:   brew install libpq
# Linux: sudo apt install postgresql-client

psql -h localhost -p 5432 -U admin -d postgres
# Password: password123
```

Or with a connection string:
```bash
psql "postgres://admin:password123@localhost:5432/postgres"
```

---

## Schema Setup

```sql
-- Create a database
CREATE DATABASE todoapp;
\c todoapp

-- Create the todos table
CREATE TABLE todos (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title       TEXT NOT NULL,
    description TEXT,
    done        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index for common queries
CREATE INDEX idx_todos_done ON todos(done);
CREATE INDEX idx_todos_created ON todos(created_at DESC);

-- Trigger to auto-update updated_at
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER todos_updated_at
BEFORE UPDATE ON todos
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

---

## CLI SQL Operations

```sql
-- Insert
INSERT INTO todos (title, description)
VALUES ('Buy groceries', 'Milk, eggs, bread')
RETURNING id, created_at;

-- Select all
SELECT id, title, done, created_at FROM todos ORDER BY created_at DESC;

-- Select with filter
SELECT * FROM todos WHERE done = FALSE;

-- Update
UPDATE todos SET done = TRUE WHERE id = '<uuid>';

-- Delete
DELETE FROM todos WHERE id = '<uuid>';

-- Count
SELECT COUNT(*) FROM todos WHERE done = FALSE;
```

---

## Python — Connecting with psycopg2

```bash
pip3 install psycopg2-binary
```

```python
# db.py
import psycopg2
import psycopg2.extras
import os

def get_connection():
    return psycopg2.connect(
        host=os.environ.get("DB_HOST", "localhost"),
        port=int(os.environ.get("DB_PORT", "5432")),
        dbname=os.environ.get("DB_NAME", "todoapp"),
        user=os.environ.get("DB_USER", "admin"),
        password=os.environ.get("DB_PASSWORD", "password123"),
    )


def get_all_todos(conn):
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "SELECT id::text, title, description, done, created_at::text "
            "FROM todos ORDER BY created_at DESC"
        )
        return cur.fetchall()


def create_todo(conn, title, description=""):
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "INSERT INTO todos (title, description) VALUES (%s, %s) "
            "RETURNING id::text, title, description, done, created_at::text",
            (title, description)
        )
        conn.commit()
        return cur.fetchone()


def update_todo(conn, todo_id, done):
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "UPDATE todos SET done = %s WHERE id = %s "
            "RETURNING id::text, title, done",
            (done, todo_id)
        )
        conn.commit()
        return cur.fetchone()


def delete_todo(conn, todo_id):
    with conn.cursor() as cur:
        cur.execute("DELETE FROM todos WHERE id = %s", (todo_id,))
        conn.commit()
        return cur.rowcount > 0


# Quick test
if __name__ == "__main__":
    conn = get_connection()
    todo = create_todo(conn, "Learn RDS", "Connect Lambda to PostgreSQL")
    print("Created:", todo)
    todos = get_all_todos(conn)
    print("All todos:", todos)
    conn.close()
```

---

## Lambda + RDS Connection Pooling

Lambda creates a new process per cold start. To avoid exhausting DB connections, use a module-level connection that persists across warm invocations:

```python
import json
import os
import psycopg2
import psycopg2.extras

_conn = None

def get_conn():
    global _conn
    if _conn is None or _conn.closed:
        _conn = psycopg2.connect(
            host=os.environ["DB_HOST"],
            port=int(os.environ.get("DB_PORT", "5432")),
            dbname=os.environ["DB_NAME"],
            user=os.environ["DB_USER"],
            password=os.environ["DB_PASSWORD"],
            connect_timeout=5,
        )
    return _conn


def lambda_handler(event, context):
    conn = get_conn()
    method = event["requestContext"]["http"]["method"]
    path   = event["requestContext"]["http"]["path"]

    try:
        if method == "GET" and path == "/todos":
            with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
                cur.execute("SELECT id::text, title, done FROM todos ORDER BY created_at DESC")
                rows = cur.fetchall()
            return {"statusCode": 200, "body": json.dumps(list(rows))}

        if method == "POST" and path == "/todos":
            body = json.loads(event.get("body") or "{}")
            with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
                cur.execute(
                    "INSERT INTO todos (title, description) VALUES (%s, %s) RETURNING id::text, title",
                    (body["title"], body.get("description", ""))
                )
                conn.commit()
                row = cur.fetchone()
            return {"statusCode": 201, "body": json.dumps(dict(row))}

    except Exception as err:
        conn.rollback()
        return {"statusCode": 500, "body": json.dumps({"error": str(err)})}

    return {"statusCode": 404, "body": json.dumps({"error": "not found"})}
```

---

## Deleting the RDS Instance

```bash
aws rds delete-db-instance \
  --db-instance-identifier mydb \
  --skip-final-snapshot
```

---

## Key Things to Remember

- Use `psycopg2.extras.RealDictCursor` to get results as Python dicts instead of tuples.
- Always `commit()` after INSERT/UPDATE/DELETE; reads don't need it.
- Cast `UUID` and `TIMESTAMPTZ` to `text` in SQL when returning JSON — psycopg2 can't serialize them directly.
- In Lambda, keep the connection at module level for connection reuse across warm invocations.
- In real AWS, RDS is inside a VPC — Lambda must be in the same VPC. In Floci this doesn't matter.

---

Next: [06-elasticache-redis.md](06-elasticache-redis.md)

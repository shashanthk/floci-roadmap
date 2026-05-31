# ElastiCache — Redis

## What Is ElastiCache?

ElastiCache is AWS's managed in-memory caching service. It supports two engines — Redis and Memcached. In this roadmap we use **Redis** (more features, persistence options, richer data structures).

Floci backs ElastiCache with a real Redis Docker container, so you get complete Redis compatibility.

**When to use Redis / ElastiCache:**
- Cache expensive database query results
- Store user sessions
- Rate limiting (INCR + EXPIRE)
- Leaderboards (Sorted Sets)
- Pub/Sub messaging (covered more in Phase 3)

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Cluster | The Redis server (or cluster of servers) |
| Node | A single Redis instance |
| Endpoint | Host:port to connect to |
| TTL | Time-to-live — key auto-expires after N seconds |
| Eviction | What happens when memory is full (`allkeys-lru` is common) |

---

## Creating an ElastiCache Cluster in Floci

```bash
aws elasticache create-cache-cluster \
  --cache-cluster-id my-redis \
  --engine redis \
  --cache-node-type cache.t3.micro \
  --num-cache-nodes 1
```

Check status:
```bash
aws elasticache describe-cache-clusters \
  --cache-cluster-id my-redis \
  --query 'CacheClusters[0].CacheClusterStatus'
```

Get the endpoint:
```bash
aws elasticache describe-cache-clusters \
  --cache-cluster-id my-redis \
  --show-cache-node-info \
  --query 'CacheClusters[0].CacheNodes[0].Endpoint'
# In Floci: {"Address": "localhost", "Port": 6379}
```

---

## CLI (redis-cli) Walkthrough

```bash
# Install redis-cli
# Mac:   brew install redis
# Linux: sudo apt install redis-tools

redis-cli -h localhost -p 6379

# Basic key-value
SET greeting "hello"
GET greeting
DEL greeting

# With expiry (TTL in seconds)
SET session:abc123 '{"userId": "user-001"}' EX 3600
TTL session:abc123    # seconds remaining
PERSIST session:abc123  # remove expiry

# Check if key exists
EXISTS session:abc123

# List all keys matching a pattern (never use in prod on large datasets)
KEYS session:*

# Flush everything
FLUSHALL
```

---

## Python — Connecting with redis-py

```bash
pip3 install redis
```

```python
import redis
import json
import os

def get_redis():
    return redis.Redis(
        host=os.environ.get("REDIS_HOST", "localhost"),
        port=int(os.environ.get("REDIS_PORT", "6379")),
        db=0,
        decode_responses=True,  # return str instead of bytes
    )


r = get_redis()

# String operations
r.set("key", "value")
r.set("key", "value", ex=300)   # expires in 5 minutes
val = r.get("key")               # returns str or None

# JSON objects — serialize to string
user = {"id": "u1", "name": "Alice", "email": "alice@example.com"}
r.set("user:u1", json.dumps(user), ex=600)

cached = r.get("user:u1")
if cached:
    user = json.loads(cached)

# Atomic counter (no race condition)
r.incr("page:views")
r.incrby("page:views", 5)
count = int(r.get("page:views") or 0)

# Delete a key (cache invalidation)
r.delete("user:u1")

# Delete multiple keys
r.delete("user:u1", "user:u2", "user:u3")

# Delete by pattern (use carefully)
keys = r.keys("user:*")
if keys:
    r.delete(*keys)
```

---

## Caching Pattern: Cache-Aside (Read-Through)

The most common caching strategy. Check cache first; on miss, read from DB and populate cache.

```python
import json
import redis
import psycopg2
import psycopg2.extras
import os

_redis = None
_conn  = None

def get_redis():
    global _redis
    if _redis is None:
        _redis = redis.Redis(
            host=os.environ.get("REDIS_HOST", "localhost"),
            port=6379,
            decode_responses=True,
        )
    return _redis

def get_conn():
    global _conn
    if _conn is None or _conn.closed:
        _conn = psycopg2.connect(
            host=os.environ.get("DB_HOST", "localhost"),
            dbname=os.environ.get("DB_NAME", "todoapp"),
            user=os.environ.get("DB_USER", "admin"),
            password=os.environ.get("DB_PASSWORD", "password123"),
        )
    return _conn


CACHE_TTL = 60  # seconds

def get_todo_by_id(todo_id: str) -> dict | None:
    r    = get_redis()
    key  = f"todo:{todo_id}"

    # 1. Try cache
    cached = r.get(key)
    if cached:
        print(f"Cache HIT for {key}")
        return json.loads(cached)

    # 2. Cache miss — query DB
    print(f"Cache MISS for {key}")
    conn = get_conn()
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "SELECT id::text, title, description, done FROM todos WHERE id = %s",
            (todo_id,)
        )
        row = cur.fetchone()

    if row is None:
        return None

    # 3. Populate cache
    r.set(key, json.dumps(dict(row)), ex=CACHE_TTL)
    return dict(row)


def update_todo(todo_id: str, done: bool) -> dict | None:
    conn = get_conn()
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "UPDATE todos SET done = %s WHERE id = %s RETURNING id::text, title, done",
            (done, todo_id)
        )
        conn.commit()
        row = cur.fetchone()

    if row is None:
        return None

    # Invalidate cache so next read gets fresh data
    get_redis().delete(f"todo:{todo_id}")
    return dict(row)
```

---

## List Caching (Bulk Cache)

Cache the entire list result as a single JSON key:

```python
LIST_CACHE_KEY = "todos:list"
LIST_CACHE_TTL = 30  # shorter TTL for lists as they change more often

def get_all_todos():
    r = get_redis()
    cached = r.get(LIST_CACHE_KEY)
    if cached:
        return json.loads(cached)

    conn = get_conn()
    with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute("SELECT id::text, title, done FROM todos ORDER BY created_at DESC")
        rows = [dict(r) for r in cur.fetchall()]

    r.set(LIST_CACHE_KEY, json.dumps(rows), ex=LIST_CACHE_TTL)
    return rows


def invalidate_list_cache():
    get_redis().delete(LIST_CACHE_KEY)
```

Call `invalidate_list_cache()` after any INSERT, UPDATE, or DELETE.

---

## Session Storage

```python
import secrets
import json

SESSION_TTL = 86400  # 24 hours

def create_session(user_data: dict) -> str:
    token = secrets.token_urlsafe(32)
    get_redis().set(f"session:{token}", json.dumps(user_data), ex=SESSION_TTL)
    return token

def get_session(token: str) -> dict | None:
    data = get_redis().get(f"session:{token}")
    return json.loads(data) if data else None

def delete_session(token: str):
    get_redis().delete(f"session:{token}")
```

---

## Rate Limiting

```python
def is_rate_limited(client_ip: str, limit: int = 100, window: int = 60) -> bool:
    key = f"rate:{client_ip}"
    r   = get_redis()
    count = r.incr(key)
    if count == 1:
        r.expire(key, window)  # set TTL only on first request
    return count > limit
```

---

## Delete the Cluster

```bash
aws elasticache delete-cache-cluster --cache-cluster-id my-redis
```

---

## Key Things to Remember

- Always set a TTL — unbounded cache keys eventually fill memory.
- Invalidate on write — when you update DB, delete the corresponding cache key.
- Use `decode_responses=True` in redis-py to get strings instead of bytes.
- Don't use `KEYS *` in production — use `SCAN` instead (non-blocking).
- Redis is single-threaded — all commands are atomic; no need for locks on simple operations.

---

Next: [project-02-url-shortener.md](project-02-url-shortener.md)

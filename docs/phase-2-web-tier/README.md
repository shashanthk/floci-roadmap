# Phase 2 — Web Tier

**Goal:** Build real REST APIs using API Gateway + Lambda, connect them to a relational database (RDS PostgreSQL), and add caching (ElastiCache Redis) for fast repeated reads.

**Duration:** ~2 weeks

---

## Services Covered

| Service | What It Does | Real-World Use Case |
|---------|-------------|-------------------|
| API Gateway | Managed HTTP router — maps URLs to Lambda functions | REST APIs, WebSocket APIs |
| RDS (PostgreSQL) | Managed relational database | User data, orders, structured records with joins |
| ElastiCache (Redis) | In-memory key-value cache | Session storage, hot-path caching, rate limiting |

---

## Concepts You Will Learn

- Defining REST APIs with resources, methods, and integrations in API Gateway
- Deploying to stages (`dev`, `prod`) and mapping paths to Lambda functions
- Connecting Lambda to a real PostgreSQL database inside Floci using psycopg2
- Caching expensive DB queries in Redis so repeated reads are instant
- Cache invalidation strategies (TTL, manual delete-on-write)

---

## Files in This Phase

| File | Description |
|------|-------------|
| [04-api-gateway.md](04-api-gateway.md) | API Gateway concepts, REST API setup, proxy integration |
| [05-rds-postgres.md](05-rds-postgres.md) | RDS PostgreSQL — launch, connect, schema, CRUD |
| [06-elasticache-redis.md](06-elasticache-redis.md) | ElastiCache Redis — caching patterns, TTL, invalidation |
| [project-02-url-shortener.md](project-02-url-shortener.md) | **Project:** URL shortener API (API Gateway + Lambda + DynamoDB) |
| [project-03-todo-api.md](project-03-todo-api.md) | **Project:** Todo REST API (API Gateway + Lambda + RDS + Redis cache) |

---

## Architecture of Project 3

```
Client (curl / browser)
   │
   ▼
API Gateway  (HTTP API)
   │  POST /todos        → CreateTodo Lambda  → RDS (INSERT)
   │  GET  /todos        → ListTodos Lambda   → Redis cache → RDS fallback
   │  GET  /todos/{id}   → GetTodo Lambda     → Redis cache → RDS fallback
   │  PUT  /todos/{id}   → UpdateTodo Lambda  → RDS (UPDATE) + Redis evict
   └─ DELETE /todos/{id} → DeleteTodo Lambda  → RDS (DELETE) + Redis evict
```

---

## Learning Order

1. `04-api-gateway.md` — understand routing and stages
2. `05-rds-postgres.md` — spin up Postgres, create a schema, run queries
3. `06-elasticache-redis.md` — connect to Redis, cache and invalidate
4. `project-02-url-shortener.md` — quick win (DynamoDB, no RDS)
5. `project-03-todo-api.md` — full-stack REST with RDS + Redis

---

Continue to [Phase 3 →](../phase-3-messaging/README.md) after completing both projects.

# Phase 1 — Foundation

**Goal:** Understand the three building blocks of almost every AWS application: object storage (S3), a NoSQL database (DynamoDB), and serverless compute (Lambda).

**Duration:** ~1.5 weeks

---

## Services Covered

| Service | What It Does | Real-World Use Case |
|---------|-------------|-------------------|
| S3 | Object / file storage | Static websites, file uploads, backups |
| DynamoDB | Serverless NoSQL key-value / document store | User profiles, session data, leaderboards |
| Lambda | Run code without managing servers | APIs, event handlers, background jobs |

---

## Concepts You Will Learn

- Creating and managing S3 buckets, uploading/downloading objects, hosting a static website
- Designing DynamoDB tables with partition keys and sort keys, performing CRUD operations
- Writing Lambda functions in Python, packaging dependencies, triggering them manually and via S3 events

---

## Files in This Phase

| File | Description |
|------|-------------|
| [01-s3-basics.md](01-s3-basics.md) | S3 core concepts + CLI & Python walkthrough |
| [02-dynamodb-basics.md](02-dynamodb-basics.md) | DynamoDB data modelling + CRUD operations |
| [03-lambda-intro.md](03-lambda-intro.md) | Lambda functions, handlers, events, and packaging |
| [project-01-visitor-counter.md](project-01-visitor-counter.md) | **Project:** Static site on S3 + Lambda-powered visitor counter in DynamoDB |

---

## Learning Order

1. Read `01-s3-basics.md` and run all the CLI examples.
2. Read `02-dynamodb-basics.md` and experiment with different query patterns.
3. Read `03-lambda-intro.md` and deploy your first function.
4. Build `project-01-visitor-counter.md` — it combines all three services.

---

## What You Will Build (Project 1)

A simple static HTML page hosted on S3 with a visitor counter. Every time a user loads the page, a Lambda function is invoked (via an S3 static URL's JavaScript fetch call) which increments a DynamoDB counter and returns the current count.

```
Browser → S3 (static HTML/JS)
       → Lambda (HTTP Function URL)
              → DynamoDB (increment counter)
              ← return count
       ← display count on page
```

---

Continue to [Phase 2 →](../phase-2-web-tier/README.md) after completing the project.

# Phase 4 — Containers

**Goal:** Package your application into a Docker image, store it in ECR, and run it on ECS. Understand how containerised workloads differ from Lambda (always-on, long-running, port-based).

**Duration:** ~1.5 weeks

---

## Services Covered

| Service | What It Does | Real-World Use Case |
|---------|-------------|-------------------|
| ECR | Docker image registry (like DockerHub, but inside AWS) | Store and version app images |
| ECS | Container orchestration — run Docker containers at scale | Long-running APIs, web servers, workers |

---

## Lambda vs ECS — When to Use Which

| | Lambda | ECS |
|--|--------|-----|
| Execution model | Short bursts (up to 15 min) | Long-running (always on) |
| Scaling | Automatic, per request | Manual or auto-scaling groups |
| Cost | Pay per invocation | Pay per running container hour |
| Cold start | Yes (100ms–1s) | No cold start |
| State | Stateless (per invocation) | Can hold in-memory state |
| Good for | Event handlers, APIs, background jobs | Web servers, streaming workers, microservices |

---

## Files in This Phase

| File | Description |
|------|-------------|
| [10-ecr-basics.md](10-ecr-basics.md) | ECR — create registry, build image, push, pull |
| [11-ecs-fargate.md](11-ecs-fargate.md) | ECS Fargate — task definitions, services, networking |
| [project-05-containerized-api.md](project-05-containerized-api.md) | **Project:** Containerised Node.js API deployed to ECS, image stored in ECR |

---

## Architecture of Project 5

```
Docker image (Node.js Express API)
   │
   ├─ pushed to ECR repository
   └─ ECS Task Definition references ECR image
          └─ ECS Service runs N tasks (containers)
                 └─ each container listens on port 3000
                        └─ curl localhost:3000/items
```

---

## Prerequisites

Make sure Docker is installed and the Docker daemon is running before starting this phase.

```bash
docker --version
docker ps
```

---

Continue to [Phase 5 →](../phase-5-security/README.md) after completing the project.

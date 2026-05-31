# AWS Learning Roadmap with Floci

A hands-on, project-driven learning path for AWS using [Floci](https://floci.io/) — the free, open-source AWS emulator you run locally. No cloud account. No credit card. No auth tokens.

---

## What is Floci?

Floci is a lightweight local AWS emulator that starts in 24ms and idles at ~13 MiB. It exposes a standard AWS-compatible endpoint at `http://localhost:4566`, so every AWS CLI command, SDK call, and IaC tool you already know works unchanged. It supports 45+ AWS services, with key ones like Lambda, RDS, and ElastiCache backed by real Docker containers for maximum fidelity.

**Install:**
```bash
curl -fsSL https://floci.io/install.sh | sh
floci start
```

**Configure AWS CLI to point at Floci:**
```bash
aws configure set aws_access_key_id test
aws configure set aws_secret_access_key test
aws configure set region us-east-1
export AWS_ENDPOINT_URL=http://localhost:4566
```

See [`docs/00-setup.md`](docs/00-setup.md) for the full setup guide.

---

## Learning Path Overview

The roadmap is split into 6 progressive phases. Each phase builds on the previous one and concludes with a project that ties the services together.

```
Phase 1 → Foundation          (S3, DynamoDB, Lambda)
Phase 2 → Web Tier            (API Gateway, RDS, ElastiCache)
Phase 3 → Messaging & Events  (SQS, SNS, EventBridge)
Phase 4 → Containers          (ECR, ECS)
Phase 5 → Security & Auth     (IAM, Cognito, KMS)
Phase 6 → Advanced & IaC      (Step Functions, CloudFormation)
```

**Estimated time:** 6–10 weeks at a comfortable pace (1–2 sessions per week).

---

## Phase Map

| Phase | Focus | Key Services | Project |
|-------|-------|-------------|---------|
| [1 — Foundation](docs/phase-1-foundation/README.md) | Core building blocks | S3, DynamoDB, Lambda | Static site + visitor counter |
| [2 — Web Tier](docs/phase-2-web-tier/README.md) | APIs and databases | API Gateway, RDS, ElastiCache | URL shortener + Todo REST API |
| [3 — Messaging](docs/phase-3-messaging/README.md) | Async communication | SQS, SNS, EventBridge | Order processing pipeline |
| [4 — Containers](docs/phase-4-containers/README.md) | Containerised workloads | ECR, ECS | Dockerised Node.js API on ECS |
| [5 — Security](docs/phase-5-security/README.md) | Auth and encryption | IAM, Cognito, KMS | Authenticated & encrypted API |
| [6 — Advanced](docs/phase-6-advanced/README.md) | Orchestration & IaC | Step Functions, CloudFormation | Multi-step order workflow |

---

## Folder Structure

```
docs/
├── 00-setup.md                        ← Start here
├── phase-1-foundation/
│   ├── README.md                      ← Phase overview
│   ├── 01-s3-basics.md
│   ├── 02-dynamodb-basics.md
│   ├── 03-lambda-intro.md
│   └── project-01-visitor-counter.md
├── phase-2-web-tier/
│   ├── README.md
│   ├── 04-api-gateway.md
│   ├── 05-rds-postgres.md
│   ├── 06-elasticache-redis.md
│   ├── project-02-url-shortener.md
│   └── project-03-todo-api.md
├── phase-3-messaging/
│   ├── README.md
│   ├── 07-sqs-basics.md
│   ├── 08-sns-basics.md
│   ├── 09-eventbridge.md
│   └── project-04-order-pipeline.md
├── phase-4-containers/
│   ├── README.md
│   ├── 10-ecr-basics.md
│   ├── 11-ecs-fargate.md
│   └── project-05-containerized-api.md
├── phase-5-security/
│   ├── README.md
│   ├── 12-iam-roles.md
│   ├── 13-cognito-auth.md
│   ├── 14-kms-encryption.md
│   └── project-06-secure-api.md
└── phase-6-advanced/
    ├── README.md
    ├── 15-step-functions.md
    ├── 16-cloudformation-iac.md
    └── project-07-order-workflow.md
```

---

## How to Use This Roadmap

1. **Read** the concept file (e.g., `01-s3-basics.md`) to understand the service.
2. **Run** every CLI command example directly — Floci is live at `localhost:4566`.
3. **Build** the project at the end of each phase to cement the knowledge.
4. **Experiment** by breaking things — it's all local, so nothing costs money.

---

## Prerequisites

- Docker Desktop (or Docker Engine on Linux) installed and running
- AWS CLI v2 installed
- Python 3.10+ or Node.js 18+ (depending on the project)
- Basic terminal familiarity

---

## Resources

- [Floci GitHub](https://github.com/floci-io/floci)
- [Floci Docs](https://floci.io/)
- [AWS CLI Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/index.html)
- [AWS Service Overview](https://aws.amazon.com/products/)

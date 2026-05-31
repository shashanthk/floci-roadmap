# ECS — Elastic Container Service (Fargate)

## What Is ECS?

ECS is AWS's container orchestration service. You define what container to run (Task Definition), ECS handles scheduling, placement, health checks, and scaling. With the **Fargate** launch type, AWS manages the underlying servers — you only think about containers.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Cluster | Logical grouping of tasks/services |
| Task Definition | Blueprint: which image, CPU, memory, ports, env vars, IAM role |
| Task | A running instance of a Task Definition (one or more containers) |
| Service | Manages N running tasks; replaces failed tasks; supports load balancer integration |
| Fargate | Serverless compute for containers — no EC2 instances to manage |
| Container Definition | Config for one container within a Task Definition |
| VPC / Subnets | Networking (Floci simplifies this, but the API calls still require IDs) |

---

## CLI Walkthrough

### Create a Cluster

```bash
aws ecs create-cluster --cluster-name my-cluster
```

List clusters:
```bash
aws ecs list-clusters
```

### Register a Task Definition

```bash
aws ecs register-task-definition --cli-input-json '{
  "family": "my-app-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu":    "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::000000000000:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name":  "my-app",
      "image": "localhost:4566/000000000000/my-app:latest",
      "portMappings": [
        {"containerPort": 3000, "protocol": "tcp"}
      ],
      "environment": [
        {"name": "PORT",     "value": "3000"},
        {"name": "NODE_ENV", "value": "production"}
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group":         "/ecs/my-app",
          "awslogs-region":        "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "essential": true
    }
  ]
}'
```

List task definitions:
```bash
aws ecs list-task-definitions
```

### Run a Task (one-shot)

```bash
aws ecs run-task \
  --cluster my-cluster \
  --task-definition my-app-task \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets":        ["subnet-12345"],
      "securityGroups": ["sg-12345"],
      "assignPublicIp": "ENABLED"
    }
  }'
```

### Create a Service (keeps N tasks running)

```bash
aws ecs create-service \
  --cluster my-cluster \
  --service-name my-app-service \
  --task-definition my-app-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets":        ["subnet-12345"],
      "securityGroups": ["sg-12345"],
      "assignPublicIp": "ENABLED"
    }
  }'
```

List services:
```bash
aws ecs list-services --cluster my-cluster
```

Describe a service:
```bash
aws ecs describe-services \
  --cluster my-cluster \
  --services my-app-service
```

### Update a Service (rolling deploy)

```bash
# Force new deployment with the latest image
aws ecs update-service \
  --cluster my-cluster \
  --service my-app-service \
  --force-new-deployment

# Scale up/down
aws ecs update-service \
  --cluster my-cluster \
  --service my-app-service \
  --desired-count 4
```

### List Running Tasks

```bash
aws ecs list-tasks --cluster my-cluster

aws ecs describe-tasks \
  --cluster my-cluster \
  --tasks <task-arn>
```

### Stop a Task

```bash
aws ecs stop-task \
  --cluster my-cluster \
  --task <task-arn>
```

### Delete a Service

```bash
# Scale to 0 first
aws ecs update-service \
  --cluster my-cluster \
  --service my-app-service \
  --desired-count 0

# Then delete
aws ecs delete-service \
  --cluster my-cluster \
  --service my-app-service
```

### Delete a Cluster

```bash
aws ecs delete-cluster --cluster my-cluster
```

---

## Task Definition — Key Fields

```json
{
  "family":                    "my-app-task",      // name group for versions
  "revision":                  3,                  // auto-incremented on each register
  "cpu":                       "256",              // 0.25 vCPU (256, 512, 1024, 2048, 4096)
  "memory":                    "512",              // MiB (must be compatible with cpu)
  "networkMode":               "awsvpc",           // required for Fargate
  "requiresCompatibilities":   ["FARGATE"],
  "executionRoleArn":          "...",              // allows ECS to pull image, write logs
  "taskRoleArn":               "...",              // IAM role your app code assumes
  "containerDefinitions": [...]
}
```

**CPU/Memory combinations for Fargate:**

| CPU | Memory options |
|-----|---------------|
| 256 | 512 MB – 2 GB |
| 512 | 1 GB – 4 GB |
| 1024 | 2 GB – 8 GB |
| 2048 | 4 GB – 16 GB |

---

## Container Definition — Key Fields

```json
{
  "name":       "my-app",
  "image":      "123456.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.2.0",
  "essential":  true,               // if this container exits, the task stops
  "portMappings": [
    {"containerPort": 3000, "protocol": "tcp"}
  ],
  "environment": [
    {"name": "NODE_ENV", "value": "production"},
    {"name": "DB_HOST",  "value": "my-db.cluster.us-east-1.rds.amazonaws.com"}
  ],
  "secrets": [
    {
      "name":      "DB_PASSWORD",
      "valueFrom": "arn:aws:secretsmanager:us-east-1:123:secret:myapp/db-password"
    }
  ],
  "healthCheck": {
    "command":     ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
    "interval":    30,
    "timeout":     5,
    "retries":     3,
    "startPeriod": 60
  },
  "logConfiguration": {
    "logDriver": "awslogs",
    "options": {
      "awslogs-group":         "/ecs/my-app",
      "awslogs-region":        "us-east-1",
      "awslogs-stream-prefix": "ecs"
    }
  }
}
```

---

## Blue/Green Deployment (Manual)

```bash
# 1. Build and push new image
docker build -t my-app:v2.0.0 .
docker tag my-app:v2.0.0 $REPO_URI:v2.0.0
docker push $REPO_URI:v2.0.0

# 2. Register new task definition with updated image tag
aws ecs register-task-definition --cli-input-json "$(
  aws ecs describe-task-definition --task-definition my-app-task \
    --query 'taskDefinition' | \
    python3 -c "
import sys,json
td=json.load(sys.stdin)
td['containerDefinitions'][0]['image']='$REPO_URI:v2.0.0'
for k in ['taskDefinitionArn','revision','status','registeredAt','registeredBy','compatibilities','requiresAttributes']:
    td.pop(k,None)
print(json.dumps(td))
")"

# 3. Update service to use new revision
aws ecs update-service \
  --cluster my-cluster \
  --service my-app-service \
  --task-definition my-app-task  # ECS picks the latest revision
```

---

## Key Things to Remember

- Task Definitions are versioned — register a new one for every change; you can roll back.
- `executionRoleArn` is for ECS infrastructure (pulling images, writing logs). `taskRoleArn` is for your app code (accessing S3, DynamoDB, etc.). Keep them separate.
- `essential: true` means the whole task stops if this container exits — use for your main app container.
- In Floci, networking (subnets, security groups) is simplified — use dummy IDs. In real AWS, these must be real VPC resources.
- Health checks are critical for services — without them ECS can't tell if a container is healthy.

---

Next: [project-05-containerized-api.md](project-05-containerized-api.md)

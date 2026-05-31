# Project 5 — Containerised Node.js API on ECS

## What You Will Build

A simple Node.js Express REST API that manages a list of items (in-memory). You will:

1. Build the Docker image
2. Push it to an ECR repository
3. Deploy it to ECS Fargate

**Services used:** ECR · ECS · (Node.js + Express)

---

## Project Structure

```
project-05-containerized-api/
├── src/
│   └── index.js         ← Express API
├── Dockerfile
├── package.json
└── deploy.sh
```

---

## Step 1 — Build the Node.js App

```json
// package.json
{
  "name": "items-api",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "express": "^4.19.2"
  },
  "scripts": {
    "start": "node src/index.js"
  }
}
```

```javascript
// src/index.js
import express from "express";

const app  = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

// In-memory store
const items = new Map();
let   nextId = 1;

app.get("/health", (_req, res) => {
  res.json({ status: "ok", uptime: process.uptime() });
});

app.get("/items", (_req, res) => {
  res.json(Array.from(items.values()));
});

app.get("/items/:id", (req, res) => {
  const item = items.get(Number(req.params.id));
  if (!item) return res.status(404).json({ error: "not found" });
  res.json(item);
});

app.post("/items", (req, res) => {
  const { name, description = "" } = req.body;
  if (!name) return res.status(400).json({ error: "name required" });

  const id   = nextId++;
  const item = { id, name, description, createdAt: new Date().toISOString() };
  items.set(id, item);
  res.status(201).json(item);
});

app.put("/items/:id", (req, res) => {
  const id   = Number(req.params.id);
  const item = items.get(id);
  if (!item) return res.status(404).json({ error: "not found" });

  Object.assign(item, req.body, { id });
  res.json(item);
});

app.delete("/items/:id", (req, res) => {
  const id = Number(req.params.id);
  if (!items.delete(id)) return res.status(404).json({ error: "not found" });
  res.status(204).send();
});

app.listen(PORT, () => {
  console.log(`Items API running on port ${PORT}`);
});
```

Test it locally first:
```bash
npm install
npm start
# Items API running on port 3000

curl -s http://localhost:3000/health
curl -s -X POST http://localhost:3000/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget","description":"A useful widget"}'
curl -s http://localhost:3000/items
```

---

## Step 2 — Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci --only=production

COPY src/ ./src/

RUN adduser -D appuser
USER appuser

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "src/index.js"]
```

Build and verify:
```bash
docker build -t items-api:latest .
docker run -p 3000:3000 --rm items-api:latest
# In another terminal:
curl http://localhost:3000/health
```

---

## Step 3 — Push to ECR

```bash
# Create the repository
aws ecr create-repository --repository-name items-api

REPO_URI=$(aws ecr describe-repositories \
  --repository-names items-api \
  --query 'repositories[0].repositoryUri' \
  --output text)

# Floci ECR URI example: localhost:4566/000000000000/items-api

# Tag and push
docker tag items-api:latest $REPO_URI:latest
docker tag items-api:latest $REPO_URI:v1.0.0

# For Floci, configure Docker to allow insecure registries
# Add to /etc/docker/daemon.json (or Docker Desktop settings):
# { "insecure-registries": ["localhost:4566"] }

docker push $REPO_URI:latest
docker push $REPO_URI:v1.0.0

# Verify
aws ecr list-images --repository-name items-api
```

---

## Step 4 — Deploy to ECS

```bash
# Create cluster
aws ecs create-cluster --cluster-name items-cluster

# Create CloudWatch log group for container logs
aws logs create-log-group --log-group-name /ecs/items-api

# Register task definition
aws ecs register-task-definition --cli-input-json "{
  \"family\":                   \"items-api-task\",
  \"networkMode\":              \"awsvpc\",
  \"requiresCompatibilities\":  [\"FARGATE\"],
  \"cpu\":                      \"256\",
  \"memory\":                   \"512\",
  \"executionRoleArn\":         \"arn:aws:iam::000000000000:role/ecsTaskExecutionRole\",
  \"containerDefinitions\": [{
    \"name\":      \"items-api\",
    \"image\":     \"$REPO_URI:latest\",
    \"essential\": true,
    \"portMappings\": [{\"containerPort\": 3000, \"protocol\": \"tcp\"}],
    \"environment\": [
      {\"name\": \"PORT\",     \"value\": \"3000\"},
      {\"name\": \"NODE_ENV\", \"value\": \"production\"}
    ],
    \"logConfiguration\": {
      \"logDriver\": \"awslogs\",
      \"options\": {
        \"awslogs-group\":         \"/ecs/items-api\",
        \"awslogs-region\":        \"us-east-1\",
        \"awslogs-stream-prefix\": \"ecs\"
      }
    }
  }]
}"

# Create service (2 tasks running)
aws ecs create-service \
  --cluster items-cluster \
  --service-name items-api-service \
  --task-definition items-api-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets":        ["subnet-00000000"],
      "securityGroups": ["sg-00000000"],
      "assignPublicIp": "ENABLED"
    }
  }'

# Wait for service to be stable
aws ecs wait services-stable \
  --cluster items-cluster \
  --services items-api-service

echo "Service is running"
```

---

## Step 5 — Find the Container IP and Test

In Floci, running containers are reachable on localhost:

```bash
# List running tasks
TASK_ARN=$(aws ecs list-tasks \
  --cluster items-cluster \
  --query 'taskArns[0]' --output text)

aws ecs describe-tasks \
  --cluster items-cluster \
  --tasks $TASK_ARN \
  --query 'tasks[0].containers[0]'

# Containers expose port 3000 — in Floci, ECS maps to a local port
# Check Floci's output when the service started for the mapped port
```

Test the API:
```bash
# Adjust port to what Floci mapped
BASE=http://localhost:3000

curl -s $BASE/health | python3 -m json.tool

# CRUD operations
curl -s -X POST $BASE/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget A","description":"First item"}' | python3 -m json.tool

curl -s -X POST $BASE/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget B"}' | python3 -m json.tool

curl -s $BASE/items | python3 -m json.tool

curl -s $BASE/items/1 | python3 -m json.tool

curl -s -X PUT $BASE/items/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget A (updated)"}' | python3 -m json.tool

curl -s -X DELETE $BASE/items/2
curl -s $BASE/items | python3 -m json.tool
```

---

## Step 6 — Rolling Deploy (Update the Image)

Edit `src/index.js` to add a version field to `/health`, then:

```bash
# Build new version
docker build -t items-api:v2.0.0 .
docker tag items-api:v2.0.0 $REPO_URI:v2.0.0
docker tag items-api:v2.0.0 $REPO_URI:latest
docker push $REPO_URI:v2.0.0
docker push $REPO_URI:latest

# Force new deployment (ECS pulls the new image and replaces tasks)
aws ecs update-service \
  --cluster items-cluster \
  --service items-api-service \
  --force-new-deployment

aws ecs wait services-stable \
  --cluster items-cluster \
  --services items-api-service

curl -s $BASE/health
# Should now show version: "2.0.0"
```

---

## Cleanup

```bash
aws ecs update-service \
  --cluster items-cluster \
  --service items-api-service \
  --desired-count 0

aws ecs delete-service \
  --cluster items-cluster \
  --service items-api-service

aws ecs delete-cluster --cluster items-cluster

aws ecr delete-repository --repository-name items-api --force
aws logs delete-log-group --log-group-name /ecs/items-api
```

---

## What You Learned

- Writing a production-ready Dockerfile (non-root user, health check, layer caching)
- Creating an ECR repository and pushing versioned images
- Registering ECS task definitions with CPU/memory constraints
- Creating an ECS Fargate service that keeps N tasks running
- Performing a rolling deploy by pushing a new image and forcing redeployment
- The difference between Lambda (event-driven, short-lived) and ECS (always-on, port-based)

---

Continue to [Phase 5 →](../phase-5-security/README.md)

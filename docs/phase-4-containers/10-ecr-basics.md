# ECR — Elastic Container Registry

## What Is ECR?

ECR is AWS's private Docker image registry. Think of it as a private DockerHub hosted inside your AWS account. You push images to ECR and pull them from ECS, Lambda (container images), or any Docker client that has AWS credentials.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Registry | Your account's container registry (one per account per region) |
| Repository | A named store for one application's images (like a GitHub repo, but for images) |
| Image | A built Docker image |
| Tag | A label on an image (`latest`, `v1.0.0`, `git-abc123`) |
| URI | The pull URL: `<account-id>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>` |

---

## CLI Walkthrough

### Create a Repository

```bash
aws ecr create-repository --repository-name my-app

# With image scanning and immutable tags
aws ecr create-repository \
  --repository-name my-app \
  --image-scanning-configuration scanOnPush=true \
  --image-tag-mutability IMMUTABLE
```

List repositories:
```bash
aws ecr describe-repositories
```

Get the repository URI:
```bash
REPO_URI=$(aws ecr describe-repositories \
  --repository-names my-app \
  --query 'repositories[0].repositoryUri' \
  --output text)
echo $REPO_URI
# localhost:4566/000000000000/my-app  (in Floci)
```

### Authenticate Docker with ECR

```bash
# Real AWS:
aws ecr get-login-password | docker login \
  --username AWS \
  --password-stdin \
  $(aws ecr describe-repositories --query 'repositories[0].registryId' --output text).dkr.ecr.us-east-1.amazonaws.com

# Floci — no real auth needed, but Docker needs to know where to push:
# Floci exposes ECR at localhost:4566
```

### Build, Tag, and Push an Image

```bash
# Build your Docker image
docker build -t my-app:latest .

# Tag it with the ECR URI
docker tag my-app:latest $REPO_URI:latest
docker tag my-app:latest $REPO_URI:v1.0.0

# Push
docker push $REPO_URI:latest
docker push $REPO_URI:v1.0.0
```

### List Images in a Repository

```bash
aws ecr list-images --repository-name my-app
```

### Pull an Image

```bash
docker pull $REPO_URI:latest
```

### Delete Images

```bash
# Delete by tag
aws ecr batch-delete-image \
  --repository-name my-app \
  --image-ids imageTag=v0.9.0

# Delete by digest
aws ecr batch-delete-image \
  --repository-name my-app \
  --image-ids imageDigest=sha256:abc123...
```

### Delete a Repository

```bash
aws ecr delete-repository \
  --repository-name my-app \
  --force   # deletes even if images exist
```

---

## Lifecycle Policies

In real AWS you can set rules to automatically delete old images (keep only last 10, delete untagged after 7 days):

```bash
aws ecr put-lifecycle-policy \
  --repository-name my-app \
  --lifecycle-policy-text '{
    "rules": [
      {
        "rulePriority": 1,
        "description": "Keep last 10 images",
        "selection": {
          "tagStatus": "tagged",
          "tagPrefixList": ["v"],
          "countType": "imageCountMoreThan",
          "countNumber": 10
        },
        "action": {"type": "expire"}
      },
      {
        "rulePriority": 2,
        "description": "Delete untagged images after 7 days",
        "selection": {
          "tagStatus": "untagged",
          "countType": "sinceImagePushed",
          "countUnit": "days",
          "countNumber": 7
        },
        "action": {"type": "expire"}
      }
    ]
  }'
```

---

## Dockerfile Best Practices

```dockerfile
# Use a specific version, not latest
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy dependency files first (layer caching)
COPY package.json package-lock.json ./
RUN npm ci --only=production

# Copy source
COPY src/ ./src/

# Non-root user for security
RUN adduser -D appuser
USER appuser

EXPOSE 3000
CMD ["node", "src/index.js"]
```

Key practices:
- **Copy package files before source** — Docker caches the `npm install` layer as long as `package.json` hasn't changed.
- **Use multi-stage builds** for compiled languages to keep the final image small.
- **Never store secrets** in the image — pass them as environment variables at runtime.
- **Use Alpine or Distroless** base images to reduce attack surface and image size.

---

## Key Things to Remember

- ECR repository names follow the pattern `org/app` or just `app`.
- In Floci, the registry URL is `localhost:4566/000000000000/` instead of the real AWS URL.
- Always tag images with a version — never rely only on `latest` in production.
- Image digests (sha256 hashes) are immutable; tags are not.

---

Next: [11-ecs-fargate.md](11-ecs-fargate.md)

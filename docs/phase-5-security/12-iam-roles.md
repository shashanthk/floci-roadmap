# IAM — Identity and Access Management

## What Is IAM?

IAM is AWS's permission system. Everything in AWS — every API call — is checked against IAM. You grant permissions by creating **policies** and attaching them to **identities** (users, groups, roles).

**Rule of thumb — least privilege:** Give each identity only the permissions it actually needs to do its job. A Lambda that reads from S3 should not have permission to delete DynamoDB tables.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Principal | The identity making a request (user, role, service) |
| Policy | A JSON document listing what is allowed or denied |
| User | A human identity (use roles for services, not users) |
| Group | A collection of users sharing policies |
| Role | A temporary identity assumed by a service or person |
| Assume Role | When a service (like Lambda) temporarily takes on a role to make API calls |
| Trust Policy | Who is allowed to assume a role |
| Permission Policy | What the role/user/group can do |

---

## IAM Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid":      "AllowS3ReadMyBucket",
      "Effect":   "Allow",
      "Action":   ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    },
    {
      "Sid":      "DenyDeleteAllS3",
      "Effect":   "Deny",
      "Action":   "s3:DeleteObject",
      "Resource": "*"
    }
  ]
}
```

- `Effect`: `Allow` or `Deny`. Deny always wins.
- `Action`: AWS API actions (`service:Operation`). Use `*` for all.
- `Resource`: Which specific resources. Use `*` for all (avoid in production).
- `Condition`: Optional constraints (IP range, time, MFA required, etc.).

---

## CLI Walkthrough

### Create a Policy

```bash
# Save policy JSON to a file
cat > s3-read-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect":   "Allow",
      "Action":   ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
EOF

POLICY_ARN=$(aws iam create-policy \
  --policy-name S3ReadMyBucket \
  --policy-document file://s3-read-policy.json \
  --query 'Policy.Arn' --output text)

echo $POLICY_ARN
```

### Create a Role

Roles have two parts: a **trust policy** (who can assume it) and **permission policies** (what the role can do).

```bash
# Trust policy: allow Lambda to assume this role
cat > lambda-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect":    "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action":    "sts:AssumeRole"
  }]
}
EOF

ROLE_ARN=$(aws iam create-role \
  --role-name lambda-s3-reader \
  --assume-role-policy-document file://lambda-trust.json \
  --query 'Role.Arn' --output text)

# Attach the permission policy
aws iam attach-role-policy \
  --role-name lambda-s3-reader \
  --policy-arn $POLICY_ARN

# Also attach the basic Lambda execution policy (write to CloudWatch Logs)
aws iam attach-role-policy \
  --role-name lambda-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

### List Policies Attached to a Role

```bash
aws iam list-attached-role-policies --role-name lambda-s3-reader
```

### Inline Policies (attached directly, not reusable)

```bash
aws iam put-role-policy \
  --role-name lambda-s3-reader \
  --policy-name DynamoDBReadOrders \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect":   "Allow",
      "Action":   ["dynamodb:GetItem", "dynamodb:Query"],
      "Resource": "arn:aws:dynamodb:us-east-1:000000000000:table/Orders"
    }]
  }'
```

---

## Common Lambda Execution Role

Every Lambda needs at minimum the ability to write logs. Create a base role you reuse:

```bash
# Trust policy
cat > lambda-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document file://lambda-trust.json

aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

LAMBDA_ROLE=$(aws iam get-role \
  --role-name lambda-execution-role \
  --query 'Role.Arn' --output text)
```

---

## Lambda Role with DynamoDB Access

```bash
aws iam put-role-policy \
  --role-name lambda-execution-role \
  --policy-name DynamoDBFullAccess \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect":   "Allow",
      "Action":   [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:000000000000:table/*"
    }]
  }'
```

---

## ECS Task Execution Role

ECS needs two roles:

1. **Execution Role** — used by ECS infrastructure to pull images and write logs.
2. **Task Role** — used by your application code (e.g., to call S3 or DynamoDB).

```bash
# Execution role
cat > ecs-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ecs-tasks.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
  --role-name ecsTaskExecutionRole \
  --assume-role-policy-document file://ecs-trust.json

aws iam attach-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

---

## Resource-Based Policies

Some AWS resources (S3 buckets, SQS queues, Lambda functions) have their own attached policies. For example, allowing SNS to write to SQS:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect":    "Allow",
    "Principal": {"Service": "sns.amazonaws.com"},
    "Action":    "sqs:SendMessage",
    "Resource":  "arn:aws:sqs:us-east-1:000000000000:my-queue",
    "Condition": {
      "ArnEquals": {"aws:SourceArn": "arn:aws:sns:us-east-1:000000000000:my-topic"}
    }
  }]
}
```

---

## Key Things to Remember

- In Floci, IAM policies are not enforced by default — but always write correct policies so your code works in real AWS without changes.
- Never use `Action: "*"` or `Resource: "*"` in production policies.
- Prefer roles over users for services — roles issue temporary credentials; users have permanent keys.
- Separate execution roles (infra) from task roles (app code).
- IAM is global — not region-specific.

---

Next: [13-cognito-auth.md](13-cognito-auth.md)

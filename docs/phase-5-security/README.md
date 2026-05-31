# Phase 5 — Security & Auth

**Goal:** Add authentication, authorization, and encryption to your applications. Understand how IAM controls access, Cognito handles user identity, and KMS manages encryption keys.

**Duration:** ~1.5 weeks

---

## Services Covered

| Service | What It Does | Real-World Use Case |
|---------|-------------|-------------------|
| IAM | Identity and Access Management — roles, policies, permissions | Control which code can call which AWS services |
| Cognito | User pool (sign-up/sign-in) + identity federation | User authentication for web/mobile apps |
| KMS | Key Management Service — create and use encryption keys | Encrypt data at rest, sign tokens |

---

## Why Security Matters Early

Most developers build features first and bolt on security later. In AWS, security is deeply integrated — you need IAM roles for Lambda to access DynamoDB, you need Cognito authorizers in API Gateway to protect endpoints, and you need KMS to encrypt sensitive data. Understanding these services changes how you design systems.

---

## Files in This Phase

| File | Description |
|------|-------------|
| [12-iam-roles.md](12-iam-roles.md) | IAM users, roles, policies — principle of least privilege |
| [13-cognito-auth.md](13-cognito-auth.md) | Cognito user pools — sign-up, sign-in, JWT tokens |
| [14-kms-encryption.md](14-kms-encryption.md) | KMS keys — encrypt/decrypt data, envelope encryption |
| [project-06-secure-api.md](project-06-secure-api.md) | **Project:** Todo API with Cognito auth + KMS-encrypted notes |

---

## Architecture of Project 6

```
Client
  └─ POST /auth/signup    → Cognito: create user
  └─ POST /auth/login     → Cognito: authenticate → JWT token

  └─ GET /notes            (Authorization: Bearer <token>)
        └─ API Gateway: validate JWT via Cognito authorizer
        └─ Lambda: get notes for the authenticated user
               └─ KMS: decrypt note content before returning

  └─ POST /notes           (Authorization: Bearer <token>)
        └─ API Gateway: validate JWT
        └─ Lambda: create note
               └─ KMS: encrypt note content before storing
               └─ DynamoDB: save encrypted note
```

---

## Learning Order

1. `12-iam-roles.md` — foundational; every AWS resource depends on IAM.
2. `13-cognito-auth.md` — user identity.
3. `14-kms-encryption.md` — encryption keys.
4. `project-06-secure-api.md` — combine all three.

---

Continue to [Phase 6 →](../phase-6-advanced/README.md) after completing the project.

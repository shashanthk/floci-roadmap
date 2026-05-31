# API Gateway

## What Is API Gateway?

API Gateway is a managed service that acts as the "front door" for your backend. It:

- Accepts HTTP requests from clients
- Routes them to Lambda functions, HTTP backends, or AWS services
- Handles authentication, throttling, CORS, and request/response transformation
- Manages multiple versions via **stages** (dev, prod)

There are two flavours in AWS:

| Type | Best For |
|------|---------|
| **REST API** | Full control, transformations, usage plans, API keys |
| **HTTP API** | Simpler, cheaper, faster. Best for Lambda proxy integrations. |

For this roadmap we use **HTTP API** (simpler to set up, Floci supports it well).

---

## Core Concepts

| Term | Meaning |
|------|---------|
| API | The top-level container |
| Route | A method + path combination (`GET /users`, `POST /orders`) |
| Integration | What the route calls (Lambda, HTTP URL, etc.) |
| Stage | A named deployment snapshot — `$default`, `dev`, `prod` |
| Deployment | A snapshot of the API config, mapped to a stage |
| Lambda Proxy | The most common integration — API Gateway passes the full request to Lambda as an event |

---

## CLI Walkthrough

### Create an HTTP API

```bash
# Create the API
aws apigatewayv2 create-api \
  --name my-http-api \
  --protocol-type HTTP \
  --cors-configuration \
    AllowOrigins='["*"]',AllowMethods='["GET","POST","PUT","DELETE"]',AllowHeaders='["Content-Type"]'
```

Note the `ApiId` in the response — you'll use it for every subsequent command.

```bash
API_ID=<paste ApiId here>
```

### Create a Lambda Integration

```bash
LAMBDA_ARN=$(aws lambda get-function \
  --function-name my-handler \
  --query 'Configuration.FunctionArn' \
  --output text)

INTEGRATION_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN \
  --payload-format-version 2.0 \
  --query 'IntegrationId' \
  --output text)
```

### Create Routes

```bash
# GET /hello
aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key "GET /hello" \
  --target "integrations/$INTEGRATION_ID"

# POST /hello
aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key "POST /hello" \
  --target "integrations/$INTEGRATION_ID"

# Wildcard — catches everything
aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key '$default' \
  --target "integrations/$INTEGRATION_ID"
```

### Create a Stage and Deploy

```bash
# Create the $default stage (auto-deploys)
aws apigatewayv2 create-stage \
  --api-id $API_ID \
  --stage-name '$default' \
  --auto-deploy

# The invoke URL in Floci is:
# http://localhost:4566/restapis/$API_ID/$default/_user_request_/
```

### Grant API Gateway Permission to Invoke Lambda

```bash
aws lambda add-permission \
  --function-name my-handler \
  --statement-id apigw-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"
```

### Test the API

```bash
curl -s "http://localhost:4566/restapis/$API_ID/\$default/_user_request_/hello"
```

---

## Lambda Handler for API Gateway (HTTP API v2)

When API Gateway calls your Lambda, the `event` contains the full HTTP request:

```python
# handler.py
import json

def lambda_handler(event, context):
    # Route info
    method = event["requestContext"]["http"]["method"]   # GET / POST / ...
    path   = event["requestContext"]["http"]["path"]     # /hello

    # Path parameters  (e.g. /users/{id}  → {"id": "123"})
    path_params = event.get("pathParameters") or {}

    # Query string  (e.g. ?page=2  → {"page": "2"})
    qs = event.get("queryStringParameters") or {}

    # Request body
    body_raw = event.get("body") or "{}"
    body     = json.loads(body_raw)

    # Headers
    headers = event.get("headers") or {}

    # Build response
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({
            "method": method,
            "path":   path,
            "params": path_params,
            "query":  qs,
            "body":   body,
        }),
    }
```

**Response must include** `statusCode` (int) and `body` (string). `headers` is optional but always include `Content-Type`.

---

## Path Parameters

Route with a path parameter:
```bash
aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key "GET /users/{userId}" \
  --target "integrations/$INTEGRATION_ID"
```

In the Lambda:
```python
user_id = event["pathParameters"]["userId"]
```

---

## Query String Parameters

```
GET /search?term=hello&page=2
```

```python
term = event["queryStringParameters"].get("term", "")
page = int(event["queryStringParameters"].get("page", 1))
```

---

## Returning Different Status Codes

```python
# 404
return {"statusCode": 404, "body": json.dumps({"error": "not found"})}

# 400
return {"statusCode": 400, "body": json.dumps({"error": "invalid input"})}

# 201 Created
return {"statusCode": 201, "body": json.dumps({"id": new_id})}
```

---

## Listing & Deleting APIs

```bash
# List all APIs
aws apigatewayv2 get-apis

# Delete an API
aws apigatewayv2 delete-api --api-id $API_ID
```

---

## Key Things to Remember

- Always grant API Gateway the `lambda:InvokeFunction` permission — it's easy to forget.
- Use **HTTP API** (v2) not REST API (v1) unless you need advanced features — it's simpler.
- The `payload-format-version 2.0` event shape differs from 1.0 — use 2.0 with HTTP API.
- In Floci, the base URL format for HTTP API is `http://localhost:4566/restapis/{id}/$default/_user_request_/`.
- Set `--cors-configuration` at the API level to avoid cross-origin errors from browsers.

---

Next: [05-rds-postgres.md](05-rds-postgres.md)

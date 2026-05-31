# Project 2 — URL Shortener

## What You Will Build

A URL shortener API. You POST a long URL and get back a short code. You GET the short code and get redirected to the original URL.

**Services used:** API Gateway · Lambda (Python) · DynamoDB

```
POST /shorten   {"url": "https://very-long-url.com/..."}
  → stores in DynamoDB
  ← {"shortCode": "abc12", "shortUrl": "http://localhost:.../r/abc12"}

GET /r/{shortCode}
  → looks up DynamoDB
  ← 301 redirect to original URL   (or 404 if not found)
```

---

## Project Structure

```
project-02-url-shortener/
├── lambda/
│   └── handler.py
└── deploy.sh
```

---

## Step 1 — DynamoDB Table

```bash
aws dynamodb create-table \
  --table-name UrlShortener \
  --attribute-definitions AttributeName=shortCode,AttributeType=S \
  --key-schema AttributeName=shortCode,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

---

## Step 2 — Lambda Handler

```python
# lambda/handler.py
import json
import os
import string
import random
import boto3

_table = None

def get_table():
    global _table
    if _table is None:
        dynamodb = boto3.resource(
            "dynamodb",
            region_name="us-east-1",
            endpoint_url=os.environ.get("DYNAMODB_ENDPOINT", "http://localhost:4566"),
            aws_access_key_id="test",
            aws_secret_access_key="test",
        )
        _table = dynamodb.Table(os.environ.get("TABLE_NAME", "UrlShortener"))
    return _table


def generate_code(length=6):
    chars = string.ascii_letters + string.digits
    return "".join(random.choices(chars, k=length))


def lambda_handler(event, context):
    http   = event["requestContext"]["http"]
    method = http["method"]
    path   = http["path"]

    # POST /shorten — create a short URL
    if method == "POST" and path == "/shorten":
        body = json.loads(event.get("body") or "{}")
        url  = body.get("url", "").strip()

        if not url or not url.startswith("http"):
            return {"statusCode": 400, "body": json.dumps({"error": "valid url required"})}

        # Generate a unique short code
        table = get_table()
        for _ in range(5):
            code = generate_code()
            try:
                table.put_item(
                    Item={"shortCode": code, "url": url, "hits": 0},
                    ConditionExpression="attribute_not_exists(shortCode)",
                )
                break
            except table.meta.client.exceptions.ConditionalCheckFailedException:
                continue
        else:
            return {"statusCode": 500, "body": json.dumps({"error": "could not generate code"})}

        base_url   = os.environ.get("BASE_URL", "http://localhost:4566/restapis")
        api_id     = os.environ.get("API_ID", "")
        short_url  = f"{base_url}/{api_id}/$default/_user_request_/r/{code}"

        return {
            "statusCode": 201,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"shortCode": code, "shortUrl": short_url}),
        }

    # GET /r/{shortCode} — redirect
    if method == "GET" and path.startswith("/r/"):
        code  = event.get("pathParameters", {}).get("shortCode", "")
        table = get_table()

        resp = table.get_item(Key={"shortCode": code})
        item = resp.get("Item")

        if not item:
            return {"statusCode": 404, "body": json.dumps({"error": "not found"})}

        # Increment hit counter (fire-and-forget, no need to await)
        table.update_item(
            Key={"shortCode": code},
            UpdateExpression="ADD hits :one",
            ExpressionAttributeValues={":one": 1},
        )

        return {
            "statusCode": 301,
            "headers": {"Location": item["url"]},
            "body": "",
        }

    # GET /stats/{shortCode} — view hit count
    if method == "GET" and path.startswith("/stats/"):
        code  = event.get("pathParameters", {}).get("shortCode", "")
        table = get_table()

        resp = table.get_item(Key={"shortCode": code})
        item = resp.get("Item")

        if not item:
            return {"statusCode": 404, "body": json.dumps({"error": "not found"})}

        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({
                "shortCode": code,
                "url":       item["url"],
                "hits":      int(item.get("hits", 0)),
            }),
        }

    return {"statusCode": 404, "body": json.dumps({"error": "route not found"})}
```

---

## Step 3 — Deploy

```bash
cd lambda/
pip3 install boto3 -t ./pkg/
cp handler.py ./pkg/
cd pkg && zip -r ../../handler.zip . && cd ../..

aws lambda create-function \
  --function-name url-shortener \
  --runtime python3.12 \
  --handler handler.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://handler.zip \
  --environment Variables='{
    "TABLE_NAME":         "UrlShortener",
    "DYNAMODB_ENDPOINT":  "http://host.docker.internal:4566"
  }'

# Create HTTP API
API_ID=$(aws apigatewayv2 create-api \
  --name url-shortener-api \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins='["*"]',AllowMethods='["GET","POST"]' \
  --query 'ApiId' --output text)

LAMBDA_ARN=$(aws lambda get-function \
  --function-name url-shortener \
  --query 'Configuration.FunctionArn' --output text)

INT_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN \
  --payload-format-version 2.0 \
  --query 'IntegrationId' --output text)

# Routes
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /shorten" --target "integrations/$INT_ID"
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "GET /r/{shortCode}" --target "integrations/$INT_ID"
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "GET /stats/{shortCode}" --target "integrations/$INT_ID"

aws apigatewayv2 create-stage \
  --api-id $API_ID --stage-name '$default' --auto-deploy

aws lambda add-permission \
  --function-name url-shortener \
  --statement-id apigw-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"

# Update Lambda with API ID for short URL generation
aws lambda update-function-configuration \
  --function-name url-shortener \
  --environment Variables="{
    \"TABLE_NAME\":        \"UrlShortener\",
    \"DYNAMODB_ENDPOINT\": \"http://host.docker.internal:4566\",
    \"API_ID\":            \"$API_ID\"
  }"

echo "Base URL: http://localhost:4566/restapis/$API_ID/\$default/_user_request_"
```

---

## Step 4 — Test

```bash
BASE="http://localhost:4566/restapis/$API_ID/\$default/_user_request_"

# Shorten a URL
curl -s -X POST "$BASE/shorten" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com/floci-io/floci"}' | python3 -m json.tool

# Output:
# {
#   "shortCode": "xK7mNp",
#   "shortUrl": "http://localhost:4566/restapis/.../r/xK7mNp"
# }

# Redirect (follow the redirect with -L)
curl -sL "$BASE/r/xK7mNp"

# Check stats
curl -s "$BASE/stats/xK7mNp" | python3 -m json.tool
# {"shortCode": "xK7mNp", "url": "https://...", "hits": 1}
```

---

## What You Learned

- Building a multi-route Lambda handler (routing inside the function)
- Using DynamoDB conditional writes to prevent duplicate short codes
- Returning HTTP redirects (301) from Lambda via API Gateway
- Atomic counter increment for hit tracking
- Deploying an HTTP API with path parameters (`{shortCode}`)

---

Next: [project-03-todo-api.md](project-03-todo-api.md)

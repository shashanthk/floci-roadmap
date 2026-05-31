# Project 1 — Static Site with Visitor Counter

## What You Will Build

A static HTML page hosted on S3. Every page load fires a JavaScript fetch to a Lambda Function URL, which atomically increments a DynamoDB counter and returns the current count. The page displays "You are visitor number N."

**Services used:** S3 · DynamoDB · Lambda

```
Browser
  └─ loads index.html from S3
       └─ JS fetch → Lambda Function URL
                         └─ DynamoDB: increment & return count
                    ← JSON { count: 42 }
  └─ renders "You are visitor #42"
```

---

## Project Structure

```
project-01-visitor-counter/
├── site/
│   └── index.html          ← static page (reads the Lambda URL from a config)
├── lambda/
│   ├── counter.py          ← Lambda handler
│   └── requirements.txt
└── deploy.sh               ← one-shot setup script
```

---

## Step 1 — Create DynamoDB Table

```bash
aws dynamodb create-table \
  --table-name VisitorCounters \
  --attribute-definitions AttributeName=counterId,AttributeType=S \
  --key-schema AttributeName=counterId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Seed the counter at 0
aws dynamodb put-item \
  --table-name VisitorCounters \
  --item '{"counterId": {"S": "main"}, "count": {"N": "0"}}'
```

---

## Step 2 — Write the Lambda

```python
# lambda/counter.py
import json
import os
import boto3

_dynamodb = None

def get_table():
    global _dynamodb
    if _dynamodb is None:
        _dynamodb = boto3.resource(
            "dynamodb",
            region_name="us-east-1",
            endpoint_url=os.environ.get("DYNAMODB_ENDPOINT", "http://host.docker.internal:4566"),
            aws_access_key_id="test",
            aws_secret_access_key="test",
        )
    return _dynamodb.Table(os.environ.get("TABLE_NAME", "VisitorCounters"))


def lambda_handler(event, context):
    table = get_table()

    resp = table.update_item(
        Key={"counterId": "main"},
        UpdateExpression="ADD #c :one",
        ExpressionAttributeNames={"#c": "count"},
        ExpressionAttributeValues={":one": 1},
        ReturnValues="UPDATED_NEW",
    )

    count = int(resp["Attributes"]["count"])

    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET",
        },
        "body": json.dumps({"count": count}),
    }
```

> **Note on `host.docker.internal`:** Lambda runs inside a Docker container managed by Floci. To reach the Floci endpoint from inside that container, use `host.docker.internal:4566` (Mac/Windows) or your host's Docker bridge IP on Linux (usually `172.17.0.1`). Set this via the `DYNAMODB_ENDPOINT` env var.

```
# lambda/requirements.txt
boto3
```

---

## Step 3 — Package and Deploy the Lambda

```bash
cd lambda/

# Install dependencies into the package folder
pip3 install -r requirements.txt -t ./package/
cp counter.py ./package/

# Zip
cd package && zip -r ../../counter.zip . && cd ..
cd ..

# Deploy
aws lambda create-function \
  --function-name visitor-counter \
  --runtime python3.12 \
  --handler counter.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://counter.zip \
  --environment Variables='{
    "TABLE_NAME": "VisitorCounters",
    "DYNAMODB_ENDPOINT": "http://host.docker.internal:4566"
  }' \
  --timeout 10 \
  --memory-size 128
```

---

## Step 4 — Create a Function URL

```bash
aws lambda create-function-url-config \
  --function-name visitor-counter \
  --auth-type NONE

# Note the FunctionUrl in the response — you will put it in index.html
# In Floci it looks like: http://localhost:4566/2021-10-31/functions/visitor-counter/url
```

Test the Lambda directly:
```bash
curl -s "http://localhost:4566/2021-10-31/functions/visitor-counter/url"
# {"count": 1}
curl -s "http://localhost:4566/2021-10-31/functions/visitor-counter/url"
# {"count": 2}
```

---

## Step 5 — Build the Static Site

```html
<!-- site/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Visitor Counter — AWS with Floci</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      background: #0f172a;
      color: #e2e8f0;
    }
    h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    #counter {
      font-size: 5rem;
      font-weight: 700;
      color: #38bdf8;
      margin: 1rem 0;
    }
    p { color: #94a3b8; }
    .badge {
      margin-top: 2rem;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 8px;
      padding: 0.5rem 1rem;
      font-size: 0.85rem;
      color: #64748b;
    }
  </style>
</head>
<body>
  <h1>Welcome</h1>
  <div id="counter">...</div>
  <p>total visitors to this page</p>
  <div class="badge">Powered by S3 + Lambda + DynamoDB on Floci</div>

  <script>
    // Replace with your Floci Lambda Function URL
    const LAMBDA_URL = "http://localhost:4566/2021-10-31/functions/visitor-counter/url";

    async function incrementAndShow() {
      try {
        const res  = await fetch(LAMBDA_URL);
        const data = await res.json();
        document.getElementById("counter").textContent = data.count;
      } catch (err) {
        document.getElementById("counter").textContent = "error";
        console.error(err);
      }
    }

    incrementAndShow();
  </script>
</body>
</html>
```

---

## Step 6 — Host the Site on S3

```bash
# Create and configure the bucket
aws s3 mb s3://visitor-counter-site

aws s3 website s3://visitor-counter-site \
  --index-document index.html

aws s3api put-bucket-acl \
  --bucket visitor-counter-site \
  --acl public-read

# Upload the page
aws s3 cp site/index.html s3://visitor-counter-site/index.html \
  --content-type "text/html" \
  --acl public-read

# Verify
curl -s http://localhost:4566/visitor-counter-site/index.html | grep "<title>"
```

---

## Step 7 — Open in a Browser

Because Floci runs locally, open the file directly in your browser:

```
http://localhost:4566/visitor-counter-site/index.html
```

Every refresh should increment the counter by 1.

---

## Verify in DynamoDB

```bash
aws dynamodb get-item \
  --table-name VisitorCounters \
  --key '{"counterId": {"S": "main"}}'
# {"Item": {"counterId": {"S": "main"}, "count": {"N": "7"}}}
```

---

## Cleanup

```bash
aws lambda delete-function --function-name visitor-counter
aws dynamodb delete-table --table-name VisitorCounters
aws s3 rb s3://visitor-counter-site --force
```

---

## What You Learned

- Hosting a static website on S3 and making it publicly accessible
- Creating a DynamoDB table and using atomic counters (`ADD` operation)
- Packaging a Python Lambda with dependencies
- Exposing a Lambda via a Function URL (no API Gateway needed)
- Connecting Lambda → DynamoDB when both run inside Floci's Docker environment
- CORS headers — required for browser-side `fetch` to work

---

Continue to [Phase 2 →](../phase-2-web-tier/README.md)

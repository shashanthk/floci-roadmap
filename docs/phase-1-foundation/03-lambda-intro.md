# Lambda — Serverless Functions

## What Is Lambda?

AWS Lambda lets you run code without provisioning or managing any servers. You upload a function, define a trigger, and AWS runs your code in response to events — charging only for the milliseconds it actually runs.

**Lambda is the glue of AWS.** It connects services together: S3 uploads trigger image processing, API Gateway requests invoke REST handlers, DynamoDB streams trigger side-effects, SQS messages trigger workers.

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| Function | A unit of code with a handler, runtime, and configuration |
| Handler | The entry point — `module.function_name` |
| Event | The input payload passed to the handler (JSON) |
| Context | Runtime metadata (function name, memory limit, request ID, etc.) |
| Runtime | Execution environment (Python 3.12, Node.js 20, etc.) |
| Deployment package | A ZIP containing your code and dependencies |
| Function URL | An HTTPS endpoint that invokes a Lambda directly (no API Gateway needed) |
| Layers | Shared libraries/dependencies attached to multiple functions |
| Timeout | Max execution time (15 min max in real AWS; Floci mirrors this) |
| Memory | RAM allocation (128 MB – 10 GB). More memory = more CPU too. |

---

## Your First Lambda Function

### Step 1 — Write the function

```python
# handler.py
import json

def lambda_handler(event, context):
    name = event.get("name", "World")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello, {name}!"})
    }
```

### Step 2 — Package it

```bash
zip function.zip handler.py
```

### Step 3 — Deploy to Floci

```bash
aws lambda create-function \
  --function-name hello-world \
  --runtime python3.12 \
  --handler handler.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://function.zip
```

> The IAM role ARN must be provided but Floci doesn't actually validate it — use the dummy ARN shown above.

### Step 4 — Invoke it

```bash
aws lambda invoke \
  --function-name hello-world \
  --payload '{"name": "Alice"}' \
  --cli-binary-format raw-in-base64-out \
  response.json

cat response.json
# {"statusCode": 200, "body": "{\"message\": \"Hello, Alice!\"}"}
```

---

## Updating a Function

After editing `handler.py`, repackage and update:

```bash
zip function.zip handler.py

aws lambda update-function-code \
  --function-name hello-world \
  --zip-file fileb://function.zip
```

---

## Lambda with Dependencies

When your function imports third-party packages, include them in the ZIP.

```bash
# Install dependencies into a local folder
pip3 install requests -t ./package/
cp handler.py ./package/

# Zip the entire folder
cd package && zip -r ../function.zip . && cd ..

aws lambda update-function-code \
  --function-name hello-world \
  --zip-file fileb://function.zip
```

---

## Environment Variables

```bash
aws lambda update-function-configuration \
  --function-name hello-world \
  --environment Variables='{
    "TABLE_NAME": "Users",
    "ENV": "dev"
  }'
```

In your handler:
```python
import os
TABLE_NAME = os.environ["TABLE_NAME"]
```

---

## Lambda + DynamoDB Example

```python
# counter.py
import json
import os
import boto3

dynamodb = boto3.resource(
    "dynamodb",
    region_name="us-east-1",
    endpoint_url=os.environ.get("DYNAMODB_ENDPOINT", "http://localhost:4566"),
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

def lambda_handler(event, context):
    table = dynamodb.Table(os.environ["TABLE_NAME"])

    resp = table.update_item(
        Key={"counterId": "page-views"},
        UpdateExpression="ADD #count :one",
        ExpressionAttributeNames={"#count": "count"},
        ExpressionAttributeValues={":one": 1},
        ReturnValues="UPDATED_NEW",
    )

    count = int(resp["Attributes"]["count"])
    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
        },
        "body": json.dumps({"count": count}),
    }
```

Deploy:
```bash
# Create the DynamoDB table first
aws dynamodb create-table \
  --table-name PageCounters \
  --attribute-definitions AttributeName=counterId,AttributeType=S \
  --key-schema AttributeName=counterId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Seed the counter
aws dynamodb put-item \
  --table-name PageCounters \
  --item '{"counterId": {"S": "page-views"}, "count": {"N": "0"}}'

# Package
pip3 install boto3 -t ./package/
cp counter.py ./package/
cd package && zip -r ../counter.zip . && cd ..

# Deploy
aws lambda create-function \
  --function-name page-counter \
  --runtime python3.12 \
  --handler counter.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://counter.zip \
  --environment Variables='{
    "TABLE_NAME": "PageCounters",
    "DYNAMODB_ENDPOINT": "http://localhost:4566"
  }'

# Test
aws lambda invoke \
  --function-name page-counter \
  --cli-binary-format raw-in-base64-out \
  --payload '{}' out.json && cat out.json
```

---

## Lambda Function URL (invoke via HTTP)

A Function URL gives your Lambda a direct HTTPS endpoint — no API Gateway needed.

```bash
aws lambda create-function-url-config \
  --function-name page-counter \
  --auth-type NONE

# Returns something like:
# "FunctionUrl": "http://localhost:4566/2021-10-31/functions/page-counter/url"
```

Now you can call it with curl:
```bash
curl http://localhost:4566/2021-10-31/functions/page-counter/url
```

And from JavaScript on a webpage:
```js
const res = await fetch('http://localhost:4566/2021-10-31/functions/page-counter/url');
const data = await res.json();
document.getElementById('count').textContent = data.count;
```

---

## Lambda Triggered by S3 Events

```bash
# 1. Create an S3 bucket
aws s3 mb s3://upload-bucket

# 2. Deploy a Lambda that processes uploads
# (handler reads the uploaded file)

# 3. Grant S3 permission to invoke the Lambda
aws lambda add-permission \
  --function-name process-upload \
  --statement-id s3-invoke \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::upload-bucket

# 4. Attach the S3 notification
aws s3api put-bucket-notification-configuration \
  --bucket upload-bucket \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:us-east-1:000000000000:function:process-upload",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'

# 5. Upload a file and watch the Lambda fire
aws s3 cp test.txt s3://upload-bucket/
```

---

## Viewing Lambda Logs

Lambda writes stdout/print output to CloudWatch Logs:

```bash
# List log groups for Lambda
aws logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/

# Get the latest log stream
aws logs describe-log-streams \
  --log-group-name /aws/lambda/page-counter \
  --order-by LastEventTime \
  --descending \
  --max-items 1

# Read log events
aws logs get-log-events \
  --log-group-name /aws/lambda/page-counter \
  --log-stream-name <stream-name>
```

---

## Node.js Lambda Example

```javascript
// handler.mjs (ES module)
export const handler = async (event) => {
  const name = event.name ?? "World";
  return {
    statusCode: 200,
    body: JSON.stringify({ message: `Hello, ${name}!` }),
  };
};
```

Deploy with runtime `nodejs20.x` and handler `handler.handler`.

---

## Key Things to Remember

- The handler signature is always `(event, context)` — context gives you request ID, remaining time, etc.
- Return a dict with `statusCode` and `body` when triggered by API Gateway or a Function URL.
- Package dependencies inside the ZIP alongside your handler file.
- Environment variables are the right way to pass config (table names, endpoints) into Lambda.
- In Floci, Lambda runs in real Docker — so if you install a Linux-specific binary it works.

---

Next: [project-01-visitor-counter.md](project-01-visitor-counter.md)

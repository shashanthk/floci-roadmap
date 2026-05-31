# Project 4 — Order Processing Pipeline

## What You Will Build

An event-driven order processing system. When a new order is placed via a REST API, a single SNS publish fans out to three independent SQS queues, each consumed by a dedicated Lambda worker.

**Services used:** API Gateway · Lambda · DynamoDB · SNS · SQS

```
POST /orders
   │
   ├─ DynamoDB: save order (status: PENDING)
   └─ SNS publish "OrderPlaced"
          │
          ├── inventory-queue → InventoryWorker Lambda
          │       └─ deducts stock in DynamoDB
          │
          ├── email-queue     → EmailWorker Lambda
          │       └─ logs "sending email to customer"
          │
          └── analytics-queue → AnalyticsWorker Lambda
                  └─ increments daily order counter in DynamoDB
```

---

## Project Structure

```
project-04-order-pipeline/
├── lambdas/
│   ├── order_api.py         ← POST /orders handler
│   ├── inventory_worker.py  ← SQS consumer
│   ├── email_worker.py      ← SQS consumer
│   └── analytics_worker.py  ← SQS consumer
└── deploy.sh
```

---

## Step 1 — DynamoDB Tables

```bash
# Orders table
aws dynamodb create-table \
  --table-name Orders \
  --attribute-definitions \
    AttributeName=orderId,AttributeType=S \
  --key-schema AttributeName=orderId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Inventory table
aws dynamodb create-table \
  --table-name Inventory \
  --attribute-definitions \
    AttributeName=sku,AttributeType=S \
  --key-schema AttributeName=sku,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Seed inventory
for SKU in WIDGET-1 GADGET-2 GIZMO-3; do
  aws dynamodb put-item \
    --table-name Inventory \
    --item "{\"sku\": {\"S\": \"$SKU\"}, \"stock\": {\"N\": \"100\"}}"
done

# Analytics table (daily counters)
aws dynamodb create-table \
  --table-name Analytics \
  --attribute-definitions \
    AttributeName=metricId,AttributeType=S \
  --key-schema AttributeName=metricId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

---

## Step 2 — SNS Topic and SQS Queues

```bash
# Create SNS topic
TOPIC_ARN=$(aws sns create-topic \
  --name OrderEvents \
  --query 'TopicArn' --output text)

# Create queues and subscribe each to the topic
for Q in inventory-queue email-queue analytics-queue; do
  QURL=$(aws sqs create-queue --queue-name $Q --query 'QueueUrl' --output text)
  QARN=$(aws sqs get-queue-attributes \
    --queue-url $QURL \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' --output text)

  aws sns subscribe \
    --topic-arn $TOPIC_ARN \
    --protocol sqs \
    --notification-endpoint $QARN

  aws sqs set-queue-attributes \
    --queue-url $QURL \
    --attributes "{\"Policy\":\"{\\\"Version\\\":\\\"2012-10-17\\\",\\\"Statement\\\":[{\\\"Effect\\\":\\\"Allow\\\",\\\"Principal\\\":{\\\"Service\\\":\\\"sns.amazonaws.com\\\"},\\\"Action\\\":\\\"sqs:SendMessage\\\",\\\"Resource\\\":\\\"$QARN\\\"}]}\"}"

  echo "Created and subscribed: $Q"
done
```

---

## Step 3 — Lambda Functions

```python
# lambdas/order_api.py
import json, os, uuid, boto3

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

_dynamodb = None
_sns      = None

def ddb():
    global _dynamodb
    if _dynamodb is None:
        _dynamodb = boto3.resource("dynamodb", region_name="us-east-1",
                                   endpoint_url=ENDPOINT, **CREDS)
    return _dynamodb

def sns_client():
    global _sns
    if _sns is None:
        _sns = boto3.client("sns", region_name="us-east-1",
                            endpoint_url=ENDPOINT, **CREDS)
    return _sns


def lambda_handler(event, context):
    body = json.loads(event.get("body") or "{}")

    if not body.get("customerId") or not body.get("items"):
        return {"statusCode": 400,
                "body": json.dumps({"error": "customerId and items required"})}

    order_id = str(uuid.uuid4())
    order    = {
        "orderId":    order_id,
        "customerId": body["customerId"],
        "items":      body["items"],
        "amount":     float(body.get("amount", 0)),
        "status":     "PENDING",
    }

    # Save to DynamoDB
    ddb().Table("Orders").put_item(Item=order)

    # Fan-out via SNS
    sns_client().publish(
        TopicArn=os.environ["TOPIC_ARN"],
        Message=json.dumps(order),
        MessageAttributes={
            "eventType": {"DataType": "String", "StringValue": "OrderPlaced"},
        },
    )

    return {
        "statusCode": 201,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"orderId": order_id, "status": "PENDING"}),
    }
```

```python
# lambdas/inventory_worker.py
import json, os, boto3

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

_ddb = None
def ddb():
    global _ddb
    if _ddb is None:
        _ddb = boto3.resource("dynamodb", region_name="us-east-1",
                               endpoint_url=ENDPOINT, **CREDS)
    return _ddb


def lambda_handler(event, context):
    for record in event["Records"]:
        sqs_body = json.loads(record["body"])
        order    = json.loads(sqs_body["Message"])
        process(order)


def process(order: dict):
    table = ddb().Table("Inventory")
    for item in order.get("items", []):
        sku = item["sku"]
        qty = int(item.get("qty", 1))
        try:
            table.update_item(
                Key={"sku": sku},
                UpdateExpression="SET stock = stock - :q",
                ConditionExpression="stock >= :q",
                ExpressionAttributeValues={":q": qty},
            )
            print(f"[Inventory] Deducted {qty} units of {sku}")
        except Exception as e:
            print(f"[Inventory] Stock check failed for {sku}: {e}")
```

```python
# lambdas/email_worker.py
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        sqs_body = json.loads(record["body"])
        order    = json.loads(sqs_body["Message"])

        print(f"[Email] Sending order confirmation to customer {order['customerId']}")
        print(f"[Email] Order #{order['orderId']} | Amount: ${order['amount']:.2f}")
        print(f"[Email] Items: {order['items']}")
```

```python
# lambdas/analytics_worker.py
import json, os, boto3
from datetime import datetime

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

_ddb = None
def ddb():
    global _ddb
    if _ddb is None:
        _ddb = boto3.resource("dynamodb", region_name="us-east-1",
                               endpoint_url=ENDPOINT, **CREDS)
    return _ddb


def lambda_handler(event, context):
    for record in event["Records"]:
        sqs_body = json.loads(record["body"])
        order    = json.loads(sqs_body["Message"])
        record_stats(order)


def record_stats(order: dict):
    today  = datetime.utcnow().strftime("%Y-%m-%d")
    table  = ddb().Table("Analytics")

    table.update_item(
        Key={"metricId": f"orders:{today}"},
        UpdateExpression="ADD orderCount :one, revenue :amt",
        ExpressionAttributeValues={":one": 1, ":amt": int(order.get("amount", 0) * 100)},
    )
    print(f"[Analytics] Recorded order {order['orderId']} for ${order['amount']:.2f}")
```

---

## Step 4 — Deploy All Lambdas

```bash
# Get queue ARNs
INV_ARN=$(aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name inventory-queue --query QueueUrl --output text) \
  --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)
EMAIL_ARN=$(aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name email-queue --query QueueUrl --output text) \
  --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)
ANALYTICS_ARN=$(aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name analytics-queue --query QueueUrl --output text) \
  --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)

TOPIC_ARN=$(aws sns list-topics --query 'Topics[0].TopicArn' --output text)

ENV_VARS="AWS_ENDPOINT=http://host.docker.internal:4566"

package_and_deploy() {
  FUNC=$1; FILE=$2; QUEUE_ARN=$3
  pip3 install boto3 -t ./pkg_$FUNC/ -q
  cp lambdas/$FILE ./pkg_$FUNC/
  cd pkg_$FUNC && zip -r ../${FUNC}.zip . -q && cd ..
  aws lambda create-function \
    --function-name $FUNC \
    --runtime python3.12 \
    --handler ${FILE%.py}.lambda_handler \
    --role arn:aws:iam::000000000000:role/lambda-role \
    --zip-file fileb://${FUNC}.zip \
    --environment Variables="{\"$ENV_VARS\"}" \
    --timeout 30 \
    --memory-size 128
  if [ -n "$QUEUE_ARN" ]; then
    aws lambda create-event-source-mapping \
      --function-name $FUNC \
      --event-source-arn "$QUEUE_ARN" \
      --batch-size 10
  fi
  echo "Deployed: $FUNC"
}

# Deploy order-api (needs TOPIC_ARN)
pip3 install boto3 -t ./pkg_order_api/ -q
cp lambdas/order_api.py ./pkg_order_api/
cd pkg_order_api && zip -r ../order_api.zip . -q && cd ..
aws lambda create-function \
  --function-name order-api \
  --runtime python3.12 \
  --handler order_api.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://order_api.zip \
  --environment Variables="{\"AWS_ENDPOINT\":\"http://host.docker.internal:4566\",\"TOPIC_ARN\":\"$TOPIC_ARN\"}" \
  --timeout 30

# Deploy workers with SQS triggers
package_and_deploy inventory_worker inventory_worker.py $INV_ARN
package_and_deploy email_worker     email_worker.py    $EMAIL_ARN
package_and_deploy analytics_worker analytics_worker.py $ANALYTICS_ARN

# API Gateway
API_ID=$(aws apigatewayv2 create-api \
  --name order-api --protocol-type HTTP \
  --cors-configuration AllowOrigins='["*"]',AllowMethods='["POST"]' \
  --query 'ApiId' --output text)

LAMBDA_ARN=$(aws lambda get-function \
  --function-name order-api --query 'Configuration.FunctionArn' --output text)

INT_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN --payload-format-version 2.0 \
  --query 'IntegrationId' --output text)

aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /orders" --target "integrations/$INT_ID"
aws apigatewayv2 create-stage \
  --api-id $API_ID --stage-name '$default' --auto-deploy
aws lambda add-permission \
  --function-name order-api --statement-id apigw --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"

echo "Ready: http://localhost:4566/restapis/$API_ID/\$default/_user_request_/orders"
```

---

## Step 5 — Test the Pipeline

```bash
BASE="http://localhost:4566/restapis/$API_ID/\$default/_user_request_"

# Place an order
curl -s -X POST "$BASE/orders" \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "cust-42",
    "amount": 149.99,
    "items": [
      {"sku": "WIDGET-1", "qty": 2},
      {"sku": "GADGET-2", "qty": 1}
    ]
  }' | python3 -m json.tool

# Check the order in DynamoDB
aws dynamodb scan --table-name Orders | python3 -m json.tool

# Check inventory was decremented
aws dynamodb get-item \
  --table-name Inventory \
  --key '{"sku": {"S": "WIDGET-1"}}' | python3 -m json.tool
# stock should be 98

# Check analytics
aws dynamodb scan --table-name Analytics | python3 -m json.tool

# View Lambda logs
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/
```

---

## What You Learned

- SNS fan-out: one publish delivers to multiple SQS queues simultaneously
- SQS → Lambda event source mapping (automatic message polling)
- Parsing SNS-wrapped messages inside SQS records (`json.loads(json.loads(body)["Message"])`)
- Conditional DynamoDB writes (fail if stock insufficient)
- Independent workers that fail without affecting each other
- Building a fully asynchronous, decoupled pipeline

---

Continue to [Phase 4 →](../phase-4-containers/README.md)

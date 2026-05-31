# Project 7 — Multi-Step Order Workflow

## What You Will Build

A multi-step order fulfillment workflow orchestrated by Step Functions, with all infrastructure defined in a CloudFormation template.

**Services used:** Step Functions · Lambda · DynamoDB · SNS · CloudFormation

```
POST /orders  (API Gateway → Lambda → Step Functions)
                │
                ├─ ValidateOrder    (Lambda) — check required fields
                ├─ CheckInventory   (Lambda) — check stock level in DynamoDB
                │       └─ Out of stock → NotifyOutOfStock → End
                ├─ Parallel:
                │       ├─ ChargePayment     (Lambda) — mock payment
                │       └─ ReserveInventory  (Lambda) — deduct stock
                ├─ FulfillOrder     (Lambda) — update order status to FULFILLED
                └─ SendConfirmation (Lambda) — log confirmation message

GET /orders/{id}/status  → returns current Step Functions execution status
```

---

## Project Structure

```
project-07-order-workflow/
├── lambdas/
│   ├── api_handler.py       ← starts execution, returns status
│   ├── validate_order.py
│   ├── check_inventory.py
│   ├── charge_payment.py
│   ├── reserve_inventory.py
│   ├── fulfill_order.py
│   ├── send_confirmation.py
│   └── notify_out_of_stock.py
├── workflow.json             ← Step Functions ASL definition
└── template.yaml             ← CloudFormation template
```

---

## Step 1 — Lambda Functions

```python
# lambdas/validate_order.py
def lambda_handler(event, context):
    required = ["orderId", "customerId", "items", "amount"]
    for field in required:
        if not event.get(field):
            raise ValueError(f"Missing required field: {field}")

    if float(event["amount"]) <= 0:
        raise ValueError("Amount must be positive")

    return {**event, "validationStatus": "PASSED"}
```

```python
# lambdas/check_inventory.py
import os, boto3

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

def lambda_handler(event, context):
    ddb   = boto3.resource("dynamodb", region_name="us-east-1",
                            endpoint_url=ENDPOINT, **CREDS)
    table = ddb.Table(os.environ["INVENTORY_TABLE"])

    for item in event["items"]:
        resp  = table.get_item(Key={"sku": item["sku"]})
        stock = int(resp.get("Item", {}).get("stock", 0))
        if stock < int(item["qty"]):
            return {**event, "inventoryStatus": "OUT_OF_STOCK",
                    "outOfStockSku": item["sku"]}

    return {**event, "inventoryStatus": "IN_STOCK"}
```

```python
# lambdas/charge_payment.py
import random, time

def lambda_handler(event, context):
    # Simulate payment processing (always succeeds in this demo)
    time.sleep(0.1)
    transaction_id = f"txn-{random.randint(100000, 999999)}"
    return {**event, "transactionId": transaction_id, "paymentStatus": "CHARGED"}
```

```python
# lambdas/reserve_inventory.py
import os, boto3

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

def lambda_handler(event, context):
    ddb   = boto3.resource("dynamodb", region_name="us-east-1",
                            endpoint_url=ENDPOINT, **CREDS)
    table = ddb.Table(os.environ["INVENTORY_TABLE"])

    for item in event["items"]:
        table.update_item(
            Key={"sku": item["sku"]},
            UpdateExpression="SET stock = stock - :q",
            ConditionExpression="stock >= :q",
            ExpressionAttributeValues={":q": int(item["qty"])},
        )

    return {**event, "inventoryReserved": True}
```

```python
# lambdas/fulfill_order.py
import os, boto3, datetime

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

def lambda_handler(event, context):
    # Parallel state output is a list — merge the two branch outputs
    # When called from Parallel, event is [charge_output, reserve_output]
    if isinstance(event, list):
        merged = {}
        for e in event:
            merged.update(e)
        event = merged

    ddb   = boto3.resource("dynamodb", region_name="us-east-1",
                            endpoint_url=ENDPOINT, **CREDS)
    table = ddb.Table(os.environ["ORDERS_TABLE"])
    table.update_item(
        Key={"orderId": event["orderId"]},
        UpdateExpression="SET #s = :s, fulfilledAt = :t, transactionId = :tx",
        ExpressionAttributeNames={"#s": "status"},
        ExpressionAttributeValues={
            ":s":  "FULFILLED",
            ":t":  datetime.datetime.utcnow().isoformat(),
            ":tx": event.get("transactionId", ""),
        },
    )
    return {**event, "orderStatus": "FULFILLED"}
```

```python
# lambdas/send_confirmation.py
def lambda_handler(event, context):
    print(f"[Email] Order {event['orderId']} confirmed for customer {event['customerId']}")
    print(f"[Email] Amount: ${event['amount']:.2f} | Transaction: {event.get('transactionId')}")
    return {**event, "confirmationSent": True}
```

```python
# lambdas/notify_out_of_stock.py
def lambda_handler(event, context):
    print(f"[Notification] Order {event['orderId']} failed: {event['outOfStockSku']} is out of stock")
    return {**event, "orderStatus": "OUT_OF_STOCK"}
```

```python
# lambdas/api_handler.py
import json, os, uuid, boto3, datetime

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

_sfn = _ddb = None

def sfn():
    global _sfn
    if _sfn is None:
        _sfn = boto3.client("stepfunctions", region_name="us-east-1",
                             endpoint_url=ENDPOINT, **CREDS)
    return _sfn

def ddb():
    global _ddb
    if _ddb is None:
        _ddb = boto3.resource("dynamodb", region_name="us-east-1",
                               endpoint_url=ENDPOINT, **CREDS)
    return _ddb


def lambda_handler(event, context):
    http   = event["requestContext"]["http"]
    method = http["method"]
    path   = http["path"]
    params = event.get("pathParameters") or {}

    if method == "POST" and path == "/orders":
        body     = json.loads(event.get("body") or "{}")
        order_id = body.get("orderId") or str(uuid.uuid4())

        # Save order to DynamoDB with PENDING status
        ddb().Table(os.environ["ORDERS_TABLE"]).put_item(Item={
            "orderId":    order_id,
            "customerId": body.get("customerId", ""),
            "items":      body.get("items", []),
            "amount":     body.get("amount", 0),
            "status":     "PENDING",
            "createdAt":  datetime.datetime.utcnow().isoformat(),
        })

        # Start Step Functions execution
        resp = sfn().start_execution(
            stateMachineArn=os.environ["STATE_MACHINE_ARN"],
            name=f"order-{order_id}",
            input=json.dumps({**body, "orderId": order_id}),
        )

        return {
            "statusCode": 202,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({
                "orderId":      order_id,
                "executionArn": resp["executionArn"],
                "status":       "PROCESSING",
            }),
        }

    if method == "GET" and "/orders/" in path and "/status" in path:
        order_id = params.get("orderId", "")

        # Check DynamoDB for current status
        resp = ddb().Table(os.environ["ORDERS_TABLE"]).get_item(
            Key={"orderId": order_id}
        )
        item = resp.get("Item")
        if not item:
            return {"statusCode": 404, "body": json.dumps({"error": "order not found"})}

        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({
                "orderId": order_id,
                "status":  item.get("status"),
                "fulfilledAt": item.get("fulfilledAt"),
            }),
        }

    return {"statusCode": 404, "body": json.dumps({"error": "not found"})}
```

---

## Step 2 — Step Functions State Machine (workflow.json)

```json
{
  "Comment": "Order fulfillment workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type":     "Task",
      "Resource": "${ValidateOrderFn}",
      "Next":     "CheckInventory",
      "Retry": [{"ErrorEquals": ["States.ALL"], "MaxAttempts": 1}],
      "Catch": [{"ErrorEquals": ["States.ALL"], "Next": "OrderFailed"}]
    },

    "CheckInventory": {
      "Type":     "Task",
      "Resource": "${CheckInventoryFn}",
      "Next":     "InventoryDecision",
      "Catch": [{"ErrorEquals": ["States.ALL"], "Next": "OrderFailed"}]
    },

    "InventoryDecision": {
      "Type": "Choice",
      "Choices": [{
        "Variable":     "$.inventoryStatus",
        "StringEquals": "OUT_OF_STOCK",
        "Next":         "NotifyOutOfStock"
      }],
      "Default": "ProcessPaymentAndInventory"
    },

    "NotifyOutOfStock": {
      "Type":     "Task",
      "Resource": "${NotifyOutOfStockFn}",
      "End":      true
    },

    "ProcessPaymentAndInventory": {
      "Type": "Parallel",
      "Next": "FulfillOrder",
      "Catch": [{"ErrorEquals": ["States.ALL"], "Next": "OrderFailed"}],
      "Branches": [
        {
          "StartAt": "ChargePayment",
          "States": {
            "ChargePayment": {
              "Type":     "Task",
              "Resource": "${ChargePaymentFn}",
              "End":      true
            }
          }
        },
        {
          "StartAt": "ReserveInventory",
          "States": {
            "ReserveInventory": {
              "Type":     "Task",
              "Resource": "${ReserveInventoryFn}",
              "End":      true
            }
          }
        }
      ]
    },

    "FulfillOrder": {
      "Type":     "Task",
      "Resource": "${FulfillOrderFn}",
      "Next":     "SendConfirmation",
      "Catch": [{"ErrorEquals": ["States.ALL"], "Next": "OrderFailed"}]
    },

    "SendConfirmation": {
      "Type":     "Task",
      "Resource": "${SendConfirmationFn}",
      "End":      true
    },

    "OrderFailed": {
      "Type":  "Fail",
      "Error": "OrderProcessingFailed",
      "Cause": "An error occurred during order processing"
    }
  }
}
```

---

## Step 3 — Deploy and Test (Manual CLI)

```bash
# Seed inventory
aws dynamodb create-table --table-name Inventory \
  --attribute-definitions AttributeName=sku,AttributeType=S \
  --key-schema AttributeName=sku,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

aws dynamodb create-table --table-name Orders \
  --attribute-definitions AttributeName=orderId,AttributeType=S \
  --key-schema AttributeName=orderId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

for SKU in WIDGET-1 GADGET-2; do
  aws dynamodb put-item --table-name Inventory \
    --item "{\"sku\": {\"S\": \"$SKU\"}, \"stock\": {\"N\": \"50\"}}"
done

# Package each Lambda
for FN in validate_order check_inventory charge_payment reserve_inventory \
           fulfill_order send_confirmation notify_out_of_stock api_handler; do
  mkdir -p pkg_$FN
  pip3 install boto3 -t pkg_$FN/ -q
  cp lambdas/${FN}.py pkg_$FN/
  cd pkg_$FN && zip -r ../${FN}.zip . -q && cd ..

  aws lambda create-function \
    --function-name $FN \
    --runtime python3.12 \
    --handler ${FN}.lambda_handler \
    --role arn:aws:iam::000000000000:role/lambda-role \
    --zip-file fileb://${FN}.zip \
    --environment Variables="{
      \"AWS_ENDPOINT\":      \"http://host.docker.internal:4566\",
      \"INVENTORY_TABLE\":   \"Inventory\",
      \"ORDERS_TABLE\":      \"Orders\"
    }" --timeout 30
done

# Build the state machine definition with real Lambda ARNs
STATE_MACHINE_DEF=$(cat workflow.json | \
  sed "s|\${ValidateOrderFn}|$(aws lambda get-function --function-name validate_order --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${CheckInventoryFn}|$(aws lambda get-function --function-name check_inventory --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${NotifyOutOfStockFn}|$(aws lambda get-function --function-name notify_out_of_stock --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${ChargePaymentFn}|$(aws lambda get-function --function-name charge_payment --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${ReserveInventoryFn}|$(aws lambda get-function --function-name reserve_inventory --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${FulfillOrderFn}|$(aws lambda get-function --function-name fulfill_order --query 'Configuration.FunctionArn' --output text)|g" | \
  sed "s|\${SendConfirmationFn}|$(aws lambda get-function --function-name send_confirmation --query 'Configuration.FunctionArn' --output text)|g")

STATE_MACHINE_ARN=$(aws stepfunctions create-state-machine \
  --name order-workflow \
  --definition "$STATE_MACHINE_DEF" \
  --role-arn arn:aws:iam::000000000000:role/step-functions-role \
  --query 'stateMachineArn' --output text)

# Update api_handler with STATE_MACHINE_ARN
aws lambda update-function-configuration \
  --function-name api_handler \
  --environment Variables="{
    \"AWS_ENDPOINT\":       \"http://host.docker.internal:4566\",
    \"INVENTORY_TABLE\":    \"Inventory\",
    \"ORDERS_TABLE\":       \"Orders\",
    \"STATE_MACHINE_ARN\":  \"$STATE_MACHINE_ARN\"
  }"

# API Gateway
API_ID=$(aws apigatewayv2 create-api --name order-workflow-api \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins='["*"]',AllowMethods='["GET","POST"]' \
  --query 'ApiId' --output text)

LAMBDA_ARN=$(aws lambda get-function --function-name api_handler \
  --query 'Configuration.FunctionArn' --output text)

INT_ID=$(aws apigatewayv2 create-integration --api-id $API_ID \
  --integration-type AWS_PROXY --integration-uri $LAMBDA_ARN \
  --payload-format-version 2.0 --query 'IntegrationId' --output text)

aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /orders" --target "integrations/$INT_ID"
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "GET /orders/{orderId}/status" --target "integrations/$INT_ID"
aws apigatewayv2 create-stage --api-id $API_ID \
  --stage-name '$default' --auto-deploy
aws lambda add-permission --function-name api_handler \
  --statement-id apigw --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"

echo "API: http://localhost:4566/restapis/$API_ID/\$default/_user_request_"
```

---

## Step 4 — Test the Full Pipeline

```bash
BASE="http://localhost:4566/restapis/$API_ID/\$default/_user_request_"

# Place an order
RESP=$(curl -s -X POST "$BASE/orders" \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "cust-99",
    "amount": 79.98,
    "items": [
      {"sku": "WIDGET-1", "qty": 2},
      {"sku": "GADGET-2", "qty": 1}
    ]
  }')
echo $RESP | python3 -m json.tool

ORDER_ID=$(echo $RESP | python3 -c "import sys,json; print(json.load(sys.stdin)['orderId'])")
EXEC_ARN=$(echo $RESP | python3 -c "import sys,json; print(json.load(sys.stdin)['executionArn'])")

# Check execution status in Step Functions
sleep 2
aws stepfunctions describe-execution --execution-arn $EXEC_ARN \
  --query '{status: status, output: output}' | python3 -m json.tool

# Check order status via API
curl -s "$BASE/orders/$ORDER_ID/status" | python3 -m json.tool
# {"orderId": "...", "status": "FULFILLED", "fulfilledAt": "..."}

# Verify inventory was decremented
aws dynamodb get-item --table-name Inventory \
  --key '{"sku": {"S": "WIDGET-1"}}' | python3 -m json.tool
# stock: 48

# Test out-of-stock path
curl -s -X POST "$BASE/orders" \
  -H "Content-Type: application/json" \
  -d '{"customerId":"cust-1","amount":10,"items":[{"sku":"WIDGET-1","qty":9999}]}' \
  | python3 -m json.tool
```

---

## Extension Challenges

Now that you've completed the roadmap, push yourself further:

1. **Add a human approval step** — use Step Functions `WaitForTaskToken` to pause the workflow until a human approves a high-value order.
2. **Add CloudWatch Alarms** — alert when the DLQ has messages or Lambda errors spike.
3. **ECS worker instead of Lambda** — replace one Lambda worker with an ECS task triggered via SQS.
4. **Terraform** — translate the CloudFormation template to Terraform (HCL) and compare.
5. **EventBridge + Step Functions** — instead of calling Step Functions from Lambda, publish an EventBridge event and let a rule start the execution.
6. **Full Next.js frontend** — build a React UI hosted on S3 that shows orders and their Step Functions execution status in real time using polling.

---

## What You Learned

- Designing a multi-step workflow with Step Functions state machines
- Parallel execution of independent steps
- Choice states for conditional branching
- Using Step Functions to eliminate direct Lambda-to-Lambda coupling
- Defining the entire infrastructure as a CloudFormation template
- Deploying and deleting infrastructure as a single atomic operation

**Congratulations — you've completed the full AWS roadmap with Floci!**

# EventBridge

## What Is EventBridge?

EventBridge is AWS's serverless event bus. Unlike SNS (push to subscribers) or SQS (pull from a queue), EventBridge:

- Receives **structured events** from AWS services, your own apps, and SaaS providers
- Applies **rules** with pattern matching to filter and route events
- Forwards matching events to **targets** (Lambda, SQS, SNS, Step Functions, etc.)
- Supports **scheduled rules** (cron jobs without a server)

**When to use EventBridge instead of SNS:**
- You need rich event pattern matching (filter by multiple fields, numeric ranges, prefixes)
- You want to connect events from different AWS services (e.g., S3 events routing to Lambda)
- You need scheduled invocations (cron)
- You're building an event-driven microservices architecture

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Event bus | The channel events flow through. `default` is the built-in bus for AWS service events; create custom buses for your app. |
| Rule | A pattern + set of targets. When an event matches the pattern, EventBridge invokes all targets. |
| Event pattern | A JSON filter that specifies which events a rule matches |
| Target | Where a matching event is sent (Lambda, SQS, SNS, etc.) |
| Scheduled rule | A rule triggered on a cron or rate expression instead of an event pattern |
| Event | A JSON object with `source`, `detail-type`, and `detail` fields |

---

## Event Structure

Every event follows this schema:
```json
{
  "version":     "0",
  "id":          "abc-123",
  "source":      "myapp.orders",
  "account":     "123456789",
  "time":        "2024-06-15T10:30:00Z",
  "region":      "us-east-1",
  "detail-type": "OrderPlaced",
  "detail": {
    "orderId":    "ord-001",
    "customerId": "cust-42",
    "amount":     149.99
  }
}
```

---

## CLI Walkthrough

### Create a Custom Event Bus

```bash
aws events create-event-bus --name myapp-bus
```

### Create a Rule (Event Pattern)

Match any `OrderPlaced` event from `myapp.orders`:
```bash
RULE_ARN=$(aws events put-rule \
  --name on-order-placed \
  --event-bus-name myapp-bus \
  --event-pattern '{
    "source":      ["myapp.orders"],
    "detail-type": ["OrderPlaced"]
  }' \
  --state ENABLED \
  --query 'RuleArn' --output text)
```

Match only high-value orders:
```bash
aws events put-rule \
  --name on-high-value-order \
  --event-bus-name myapp-bus \
  --event-pattern '{
    "source":      ["myapp.orders"],
    "detail-type": ["OrderPlaced"],
    "detail": {
      "amount": [{"numeric": [">=", 100]}]
    }
  }' \
  --state ENABLED
```

### Add a Lambda Target

```bash
LAMBDA_ARN=$(aws lambda get-function \
  --function-name order-processor \
  --query 'Configuration.FunctionArn' --output text)

aws events put-targets \
  --rule on-order-placed \
  --event-bus-name myapp-bus \
  --targets "[{
    \"Id\":  \"order-processor-target\",
    \"Arn\": \"$LAMBDA_ARN\"
  }]"

aws lambda add-permission \
  --function-name order-processor \
  --statement-id eventbridge-invoke \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn $RULE_ARN
```

### Add an SQS Target

```bash
QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name my-queue --query 'QueueUrl' --output text) \
  --attribute-names QueueArn \
  --query 'Attributes.QueueArn' --output text)

aws events put-targets \
  --rule on-order-placed \
  --event-bus-name myapp-bus \
  --targets "[{\"Id\": \"sqs-target\", \"Arn\": \"$QUEUE_ARN\"}]"
```

### Publish an Event

```bash
aws events put-events \
  --entries '[{
    "EventBusName": "myapp-bus",
    "Source":       "myapp.orders",
    "DetailType":   "OrderPlaced",
    "Detail":       "{\"orderId\": \"ord-001\", \"amount\": 149.99, \"customerId\": \"cust-42\"}"
  }]'
```

### Scheduled Rule (Cron)

Run a Lambda every day at 8 AM UTC:
```bash
aws events put-rule \
  --name daily-report \
  --schedule-expression "cron(0 8 * * ? *)" \
  --state ENABLED

# Or rate expression: every 5 minutes
aws events put-rule \
  --name every-5-min \
  --schedule-expression "rate(5 minutes)" \
  --state ENABLED
```

---

## Python (boto3) Walkthrough

### Publishing Events

```python
import boto3
import json

events = boto3.client(
    "events",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

def publish_order_event(order: dict, event_type: str = "OrderPlaced"):
    events.put_events(Entries=[{
        "EventBusName": "myapp-bus",
        "Source":       "myapp.orders",
        "DetailType":   event_type,
        "Detail":       json.dumps(order),
    }])

publish_order_event({
    "orderId":    "ord-001",
    "customerId": "cust-42",
    "amount":     149.99,
    "items":      [{"sku": "WIDGET-1", "qty": 2}],
})
```

### Lambda Handler for EventBridge Events

```python
import json

def lambda_handler(event, context):
    # EventBridge delivers the event directly (no Records wrapper)
    source      = event["source"]
    detail_type = event["detail-type"]
    detail      = event["detail"]

    print(f"Received [{detail_type}] from [{source}]")

    if detail_type == "OrderPlaced":
        handle_order(detail)
    elif detail_type == "OrderCancelled":
        handle_cancellation(detail)


def handle_order(order: dict):
    print(f"Processing order {order['orderId']} for ${order['amount']}")
```

---

## Event Patterns — Cheatsheet

```json
// Match by exact value
{"detail": {"status": ["PLACED"]}}

// Match multiple values (OR)
{"detail": {"status": ["PLACED", "CONFIRMED"]}}

// Numeric range
{"detail": {"amount": [{"numeric": [">=", 50, "<", 500]}]}}

// Prefix match
{"detail": {"orderId": [{"prefix": "ord-2024"}]}}

// Field exists
{"detail": {"couponCode": [{"exists": true}]}}

// Anything but this value
{"detail": {"status": [{"anything-but": "CANCELLED"}]}}
```

---

## List Rules and Targets

```bash
aws events list-rules --event-bus-name myapp-bus

aws events list-targets-by-rule \
  --rule on-order-placed \
  --event-bus-name myapp-bus
```

---

## Cleanup

```bash
aws events remove-targets --rule on-order-placed \
  --event-bus-name myapp-bus --ids order-processor-target

aws events delete-rule --name on-order-placed \
  --event-bus-name myapp-bus

aws events delete-event-bus --name myapp-bus
```

---

## Key Things to Remember

- Use `default` event bus for AWS service events; create custom buses for your own app events.
- EventBridge events are delivered **at-least-once** — make Lambda handlers idempotent.
- The `detail` field is a freeform JSON object — design it consistently across your events.
- Scheduled rules use CloudWatch Events internally — `rate(N unit)` or `cron(...)` syntax.
- EventBridge is more powerful than SNS for complex routing but adds more setup.

---

Next: [project-04-order-pipeline.md](project-04-order-pipeline.md)

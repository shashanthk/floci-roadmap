# SNS — Simple Notification Service

## What Is SNS?

SNS is AWS's managed pub/sub service. A **publisher** sends a message to a **topic**. SNS immediately fans it out to all **subscribers** — which can be SQS queues, Lambda functions, email addresses, HTTP endpoints, or SMS.

**SQS vs SNS at a glance:**

| | SQS | SNS |
|--|-----|-----|
| Pattern | Queue (pull) | Pub/Sub (push) |
| Consumers | One consumer per message | Many consumers get the same message |
| Delivery | At-least-once, polled | Immediate push |
| Persistence | Messages sit in queue until consumed | No storage — if subscriber is down, message is lost (unless subscriber is SQS) |

**Best of both worlds:** SNS → SQS fan-out. Publish once to SNS; each subscriber SQS queue independently buffers and processes the message.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Topic | The named channel publishers send to |
| Subscription | A connection between a topic and a subscriber endpoint |
| Publisher | Any code that calls `sns.publish()` |
| Subscriber | An endpoint that receives messages (SQS, Lambda, Email, HTTP, SMS) |
| Message filtering | Subscription-level filter that only delivers messages matching certain attributes |

---

## CLI Walkthrough

### Create a Topic

```bash
# Standard topic
TOPIC_ARN=$(aws sns create-topic \
  --name order-events \
  --query 'TopicArn' --output text)
echo $TOPIC_ARN

# FIFO topic
aws sns create-topic \
  --name order-events.fifo \
  --attributes FifoTopic=true,ContentBasedDeduplication=true
```

### Subscribe an SQS Queue to the Topic

```bash
# Create SQS queue
QUEUE_URL=$(aws sqs create-queue \
  --queue-name order-email-queue \
  --query 'QueueUrl' --output text)

QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url $QUEUE_URL \
  --attribute-names QueueArn \
  --query 'Attributes.QueueArn' --output text)

# Subscribe queue to topic
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol sqs \
  --notification-endpoint $QUEUE_ARN

# Allow SNS to write to the SQS queue
aws sqs set-queue-attributes \
  --queue-url $QUEUE_URL \
  --attributes "{
    \"Policy\": \"{\\\"Version\\\":\\\"2012-10-17\\\",\\\"Statement\\\":[{\\\"Effect\\\":\\\"Allow\\\",\\\"Principal\\\":{\\\"Service\\\":\\\"sns.amazonaws.com\\\"},\\\"Action\\\":\\\"sqs:SendMessage\\\",\\\"Resource\\\":\\\"$QUEUE_ARN\\\"}]}\"
  }"
```

### Subscribe a Lambda to the Topic

```bash
LAMBDA_ARN=$(aws lambda get-function \
  --function-name my-handler \
  --query 'Configuration.FunctionArn' --output text)

aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol lambda \
  --notification-endpoint $LAMBDA_ARN

aws lambda add-permission \
  --function-name my-handler \
  --statement-id sns-invoke \
  --action lambda:InvokeFunction \
  --principal sns.amazonaws.com \
  --source-arn $TOPIC_ARN
```

### Subscribe an Email

```bash
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol email \
  --notification-endpoint you@example.com
# In real AWS, the subscriber receives a confirmation email.
# Floci auto-confirms subscriptions.
```

### List Subscriptions

```bash
aws sns list-subscriptions-by-topic --topic-arn $TOPIC_ARN
```

### Publish a Message

```bash
# Simple message
aws sns publish \
  --topic-arn $TOPIC_ARN \
  --message '{"orderId": "ord-001", "amount": 99.99}'

# With a subject
aws sns publish \
  --topic-arn $TOPIC_ARN \
  --subject "Order Placed" \
  --message '{"orderId": "ord-001"}'

# With message attributes (used for filtering)
aws sns publish \
  --topic-arn $TOPIC_ARN \
  --message '{"orderId": "ord-002"}' \
  --message-attributes '{
    "eventType": {"DataType": "String", "StringValue": "OrderPlaced"},
    "region":    {"DataType": "String", "StringValue": "us-east"}
  }'
```

---

## Message Filtering

Subscribers can filter messages so they only receive relevant ones.

**Scenario:** Topic has two queues subscribed: `inventory-queue` (wants all events) and `high-value-queue` (only wants orders over $100).

```bash
# Get the subscription ARN for high-value-queue
SUB_ARN=$(aws sns list-subscriptions-by-topic \
  --topic-arn $TOPIC_ARN \
  --query "Subscriptions[?Endpoint=='$HIGH_VALUE_QUEUE_ARN'].SubscriptionArn" \
  --output text)

# Apply a filter policy
aws sns set-subscription-attributes \
  --subscription-arn $SUB_ARN \
  --attribute-name FilterPolicy \
  --attribute-value '{"amount": [{"numeric": [">=", 100]}]}'
```

Now only messages with `amount >= 100` in their attributes reach that queue.

---

## Python (boto3) Walkthrough

### Publisher

```python
import boto3
import json

sns = boto3.client(
    "sns",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

TOPIC_ARN = "arn:aws:sns:us-east-1:000000000000:order-events"

def publish_order_event(order: dict, event_type: str = "OrderPlaced"):
    sns.publish(
        TopicArn=TOPIC_ARN,
        Message=json.dumps(order),
        MessageAttributes={
            "eventType": {"DataType": "String",  "StringValue": event_type},
            "amount":    {"DataType": "Number",  "StringValue": str(order.get("amount", 0))},
        },
    )
    print(f"Published {event_type} for order {order['orderId']}")

publish_order_event({"orderId": "ord-001", "amount": 149.99, "customerId": "cust-1"})
```

### Lambda Consumer (SNS Trigger)

When SNS delivers to a Lambda, the event wraps each notification in a Record:

```python
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        # SNS wraps the payload
        sns_message  = record["Sns"]
        subject      = sns_message.get("Subject", "")
        message_body = json.loads(sns_message["Message"])
        attributes   = sns_message.get("MessageAttributes", {})
        event_type   = attributes.get("eventType", {}).get("Value", "")

        print(f"Received event: {event_type}")
        print(f"Order: {message_body}")

        # Your business logic
        if event_type == "OrderPlaced":
            handle_order_placed(message_body)


def handle_order_placed(order: dict):
    print(f"Sending confirmation email for order {order['orderId']}")
```

### Lambda Consumer (via SQS subscription)

When the chain is SNS → SQS → Lambda, the Lambda receives SQS records, and the SNS message is embedded in the SQS message body:

```python
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        # SQS wrapper
        sqs_body = json.loads(record["body"])
        # SNS wrapper inside SQS
        order = json.loads(sqs_body["Message"])
        print(f"Processing order: {order['orderId']}")
```

---

## Fan-Out Pattern Setup (SNS → Multiple SQS)

```bash
# One topic, three queues
TOPIC_ARN=$(aws sns create-topic --name order-events --query 'TopicArn' --output text)

for Q in inventory-queue email-queue analytics-queue; do
  QURL=$(aws sqs create-queue --queue-name $Q --query 'QueueUrl' --output text)
  QARN=$(aws sqs get-queue-attributes --queue-url $QURL \
    --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)

  # Subscribe
  aws sns subscribe \
    --topic-arn $TOPIC_ARN --protocol sqs --notification-endpoint $QARN

  # Allow SNS to write to queue
  aws sqs set-queue-attributes --queue-url $QURL --attributes \
    "{\"Policy\":\"{\\\"Version\\\":\\\"2012-10-17\\\",\\\"Statement\\\":[{\\\"Effect\\\":\\\"Allow\\\",\\\"Principal\\\":{\\\"Service\\\":\\\"sns.amazonaws.com\\\"},\\\"Action\\\":\\\"sqs:SendMessage\\\",\\\"Resource\\\":\\\"$QARN\\\"}]}\"}"

  echo "Subscribed $Q to $TOPIC_ARN"
done
```

One `sns.publish()` call now delivers to all three queues.

---

## Key Things to Remember

- SNS does not persist messages — if all subscribers are down, messages are lost. Always use SNS → SQS for durable fan-out.
- Message attributes are key for filtering — don't embed routing logic in the message body.
- Each SQS subscription needs an SQS policy allowing SNS to write to it.
- Floci auto-confirms email subscriptions (real AWS sends a confirmation link).

---

Next: [09-eventbridge.md](09-eventbridge.md)

# SQS — Simple Queue Service

## What Is SQS?

SQS is AWS's managed message queue. Producers write messages to a queue; consumers poll the queue and process them at their own pace. SQS guarantees **at-least-once delivery** (a message may be delivered more than once — design consumers to be idempotent).

**SQS solves:**
- Buffering traffic spikes (queue absorbs bursts)
- Decoupling producers from consumers
- Reliable background job processing

---

## Two Queue Types

| Type | Order | Deduplication | Use When |
|------|-------|--------------|----------|
| Standard | Best-effort (not guaranteed) | No (duplicates possible) | Maximum throughput |
| FIFO (.fifo) | Strict | Yes (exactly-once) | Order matters, no duplicates |

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Message | JSON or text payload, up to 256 KB |
| Visibility Timeout | After a consumer receives a message, it's hidden from others for this period (default 30s). If not deleted, it reappears. |
| Retention Period | How long messages stay in the queue (default 4 days, max 14 days) |
| Dead Letter Queue (DLQ) | A separate queue that receives messages that fail too many times |
| Long Polling | Wait up to 20s for a message instead of returning immediately if the queue is empty |
| Batch | Read/delete up to 10 messages at once |

---

## CLI Walkthrough

### Create a Queue

```bash
# Standard queue
aws sqs create-queue --queue-name my-jobs

# FIFO queue (name must end in .fifo)
aws sqs create-queue \
  --queue-name my-jobs.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true

# Standard queue with custom settings
aws sqs create-queue \
  --queue-name my-jobs \
  --attributes '{
    "VisibilityTimeout": "60",
    "MessageRetentionPeriod": "86400",
    "ReceiveMessageWaitTimeSeconds": "20"
  }'
```

Get the queue URL (needed for all operations):
```bash
QUEUE_URL=$(aws sqs get-queue-url \
  --queue-name my-jobs \
  --query 'QueueUrl' --output text)
echo $QUEUE_URL
```

### Send Messages

```bash
# Simple message
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{"job": "resize-image", "fileKey": "uploads/photo.jpg"}'

# With delay (message hidden for 30s before visible)
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{"job": "send-email"}' \
  --delay-seconds 30

# With message attributes (metadata)
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{"order": "ord-001"}' \
  --message-attributes '{
    "EventType": {"DataType": "String", "StringValue": "OrderPlaced"},
    "Priority":  {"DataType": "Number", "StringValue": "1"}
  }'

# Batch send (up to 10 messages)
aws sqs send-message-batch \
  --queue-url $QUEUE_URL \
  --entries '[
    {"Id": "1", "MessageBody": "{\"job\": \"task-1\"}"},
    {"Id": "2", "MessageBody": "{\"job\": \"task-2\"}"},
    {"Id": "3", "MessageBody": "{\"job\": \"task-3\"}"}
  ]'
```

### Receive Messages

```bash
# Receive up to 10 messages, wait up to 20s
aws sqs receive-message \
  --queue-url $QUEUE_URL \
  --max-number-of-messages 10 \
  --wait-time-seconds 20 \
  --visibility-timeout 60
```

Note the `ReceiptHandle` in the response — you need it to delete the message.

### Delete a Message (after processing)

```bash
aws sqs delete-message \
  --queue-url $QUEUE_URL \
  --receipt-handle "<ReceiptHandle from receive>"
```

### Queue Attributes (size, etc.)

```bash
aws sqs get-queue-attributes \
  --queue-url $QUEUE_URL \
  --attribute-names All
# Shows ApproximateNumberOfMessages, etc.
```

### Purge a Queue (delete all messages)

```bash
aws sqs purge-queue --queue-url $QUEUE_URL
```

### Delete a Queue

```bash
aws sqs delete-queue --queue-url $QUEUE_URL
```

---

## Dead Letter Queue (DLQ)

If a message fails processing N times, move it to a DLQ for investigation.

```bash
# Create the DLQ
DLQ_URL=$(aws sqs create-queue --queue-name my-jobs-dlq \
  --query 'QueueUrl' --output text)

DLQ_ARN=$(aws sqs get-queue-attributes \
  --queue-url $DLQ_URL \
  --attribute-names QueueArn \
  --query 'Attributes.QueueArn' --output text)

# Attach DLQ to main queue (maxReceiveCount = max retries before DLQ)
aws sqs set-queue-attributes \
  --queue-url $QUEUE_URL \
  --attributes "{
    \"RedrivePolicy\": \"{\\\"deadLetterTargetArn\\\": \\\"$DLQ_ARN\\\", \\\"maxReceiveCount\\\": \\\"3\\\"}\"
  }"
```

---

## Python (boto3) Walkthrough

### Producer

```python
import boto3
import json
import os

sqs = boto3.client(
    "sqs",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

QUEUE_URL = sqs.get_queue_url(QueueName="my-jobs")["QueueUrl"]

def enqueue(job: dict):
    sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(job),
    )

enqueue({"type": "resize", "key": "uploads/photo.jpg", "width": 200})
```

### Consumer (polling loop)

```python
import time

def process_message(body: dict):
    print(f"Processing: {body}")
    # your business logic here

def run_worker():
    while True:
        resp = sqs.receive_message(
            QueueUrl=QUEUE_URL,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20,       # long polling
            VisibilityTimeout=60,
        )
        messages = resp.get("Messages", [])
        if not messages:
            print("Queue empty, waiting...")
            continue

        for msg in messages:
            try:
                body = json.loads(msg["Body"])
                process_message(body)
                # Delete ONLY after successful processing
                sqs.delete_message(
                    QueueUrl=QUEUE_URL,
                    ReceiptHandle=msg["ReceiptHandle"],
                )
            except Exception as e:
                print(f"Error processing message: {e}")
                # Don't delete — message will become visible again after timeout

run_worker()
```

### Lambda Consumer (SQS Trigger)

When SQS triggers a Lambda, the event contains a batch of messages:

```python
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        body = json.loads(record["body"])
        process_message(body)
        # Lambda + SQS integration auto-deletes successfully processed messages
        # Messages that raise exceptions are returned to the queue

    return {"batchItemFailures": []}  # return failed message IDs for partial batch failure


def process_message(msg):
    print(f"Job type: {msg['type']}, key: {msg['key']}")
```

To set up an SQS trigger for a Lambda:
```bash
aws lambda create-event-source-mapping \
  --function-name my-worker \
  --event-source-arn "arn:aws:sqs:us-east-1:000000000000:my-jobs" \
  --batch-size 10 \
  --starting-position LATEST
```

---

## Key Things to Remember

- Always delete the message after successful processing — otherwise it reappears after the visibility timeout.
- Use long polling (`WaitTimeSeconds=20`) to reduce empty-receive API calls.
- Design consumers to be idempotent — standard queues can deliver the same message twice.
- Set a DLQ on every important queue so failed messages aren't lost forever.
- FIFO queues require a `MessageGroupId` on each send.

---

Next: [08-sns-basics.md](08-sns-basics.md)

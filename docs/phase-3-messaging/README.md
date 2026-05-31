# Phase 3 — Messaging & Events

**Goal:** Decouple application components using asynchronous messaging. Learn the difference between queues (SQS), pub/sub topics (SNS), and event routing (EventBridge), then build an end-to-end order processing pipeline.

**Duration:** ~1.5 weeks

---

## Services Covered

| Service | Pattern | Real-World Use Case |
|---------|---------|-------------------|
| SQS | Queue (point-to-point, at-least-once delivery) | Job queues, background workers, decoupling microservices |
| SNS | Pub/Sub (fan-out to many subscribers) | Notifications, broadcasting events to multiple consumers |
| EventBridge | Event bus (rich routing rules, schema registry) | Application events, scheduled jobs, cross-service integration |

---

## Why Async Messaging?

Without messaging, services call each other directly (synchronously):
```
OrderService → InventoryService → EmailService → AnalyticsService
```
If one is slow or down, the whole chain fails or backs up. With messaging:
```
OrderService → SQS queue
                  └→ InventoryService (reads at its own pace)
                  └→ EmailService     (reads at its own pace)
                  └→ AnalyticsService (reads at its own pace)
```

Each service is independent. Failure in one doesn't affect others. The queue absorbs traffic spikes.

---

## Files in This Phase

| File | Description |
|------|-------------|
| [07-sqs-basics.md](07-sqs-basics.md) | SQS queues — standard vs FIFO, polling, visibility timeout, DLQ |
| [08-sns-basics.md](08-sns-basics.md) | SNS topics — publish, subscriptions, fan-out to SQS |
| [09-eventbridge.md](09-eventbridge.md) | EventBridge — event buses, rules, patterns, scheduled rules |
| [project-04-order-pipeline.md](project-04-order-pipeline.md) | **Project:** Order processing pipeline — SNS fan-out → SQS → Lambda workers |

---

## Architecture of Project 4

```
POST /orders (Lambda)
   │
   ├─ saves order to DynamoDB (status: PENDING)
   └─ publishes to SNS topic "OrderPlaced"
          │
          ├── SQS: inventory-queue    → InventoryWorker Lambda
          │                               (deducts stock, updates DynamoDB)
          ├── SQS: email-queue        → EmailWorker Lambda
          │                               (prints confirmation email to logs)
          └── SQS: analytics-queue    → AnalyticsWorker Lambda
                                          (increments stats counter in DynamoDB)
```

---

## Learning Order

1. `07-sqs-basics.md` — understand queues before pub/sub
2. `08-sns-basics.md` — understand topics and fan-out
3. `09-eventbridge.md` — optional but powerful for event routing
4. `project-04-order-pipeline.md` — puts it all together

---

Continue to [Phase 4 →](../phase-4-containers/README.md) after completing the project.

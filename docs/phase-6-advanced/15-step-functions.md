# Step Functions

## What Is Step Functions?

Step Functions is AWS's serverless workflow orchestrator. You define a **state machine** — a graph of states and transitions — in Amazon States Language (ASL). Step Functions executes it, handles retries, catches errors, and records the full execution history.

**Why not just chain Lambda functions?**

| Lambda-to-Lambda | Step Functions |
|-----------------|---------------|
| Tightly coupled | Loosely coupled |
| No visibility | Visual execution history |
| Custom retry code | Built-in retry + backoff |
| One Lambda pays for another's wait | Pay only for state transitions |
| Hard to add branching | Native Choice states |

---

## Core Concepts

| Term | Meaning |
|------|---------|
| State Machine | The workflow definition — a graph of states |
| State | A single step in the workflow |
| Execution | One run of a state machine |
| Task State | Invokes a Lambda (or other service) |
| Choice State | Branches based on conditions |
| Parallel State | Runs multiple branches concurrently |
| Wait State | Pauses for a fixed time or until a timestamp |
| Pass State | Pass input to output (useful for testing) |
| Succeed / Fail State | Terminal states |
| ASL | Amazon States Language — the JSON format for defining state machines |

---

## State Types

### Task — Call a Lambda

```json
"ProcessOrder": {
  "Type":     "Task",
  "Resource": "arn:aws:lambda:us-east-1:000000000000:function:process-order",
  "Next":     "NotifyCustomer",
  "Retry": [{
    "ErrorEquals":        ["Lambda.ServiceException", "Lambda.AWSLambdaException"],
    "IntervalSeconds":    2,
    "MaxAttempts":        3,
    "BackoffRate":        2
  }],
  "Catch": [{
    "ErrorEquals": ["OrderError"],
    "Next":        "HandleOrderError"
  }]
}
```

### Choice — Branch on Conditions

```json
"CheckStock": {
  "Type":    "Choice",
  "Choices": [
    {
      "Variable":    "$.inventoryStatus",
      "StringEquals": "IN_STOCK",
      "Next":        "ChargePayment"
    },
    {
      "Variable":    "$.inventoryStatus",
      "StringEquals": "OUT_OF_STOCK",
      "Next":        "NotifyOutOfStock"
    }
  ],
  "Default": "HandleUnknownStatus"
}
```

### Parallel — Run Branches Concurrently

```json
"ProcessConcurrently": {
  "Type": "Parallel",
  "Next": "FulfillOrder",
  "Branches": [
    {
      "StartAt": "ChargePayment",
      "States": {
        "ChargePayment": {
          "Type":     "Task",
          "Resource": "arn:aws:lambda:...:function:charge-payment",
          "End":      true
        }
      }
    },
    {
      "StartAt": "ReserveInventory",
      "States": {
        "ReserveInventory": {
          "Type":     "Task",
          "Resource": "arn:aws:lambda:...:function:reserve-inventory",
          "End":      true
        }
      }
    }
  ]
}
```

The output of Parallel is an array of each branch's output.

### Wait

```json
"WaitForApproval": {
  "Type":    "Wait",
  "Seconds": 300,
  "Next":    "CheckApproval"
}
```

Or wait until a specific timestamp from the input:
```json
"WaitUntilScheduled": {
  "Type":            "Wait",
  "TimestampPath":   "$.scheduledAt",
  "Next":            "ExecuteJob"
}
```

---

## CLI Walkthrough

### Create a State Machine

```bash
# Define the state machine
cat > order-workflow.json << 'EOF'
{
  "Comment": "Simple order workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type":     "Task",
      "Resource": "arn:aws:lambda:us-east-1:000000000000:function:validate-order",
      "Next":     "FulfillOrder",
      "Catch": [{
        "ErrorEquals": ["States.ALL"],
        "Next":        "OrderFailed"
      }]
    },
    "FulfillOrder": {
      "Type":     "Task",
      "Resource": "arn:aws:lambda:us-east-1:000000000000:function:fulfill-order",
      "End":      true
    },
    "OrderFailed": {
      "Type":  "Fail",
      "Error": "OrderValidationFailed",
      "Cause": "Order could not be validated"
    }
  }
}
EOF

STATE_MACHINE_ARN=$(aws stepfunctions create-state-machine \
  --name order-workflow \
  --definition file://order-workflow.json \
  --role-arn arn:aws:iam::000000000000:role/step-functions-role \
  --query 'stateMachineArn' --output text)

echo $STATE_MACHINE_ARN
```

### Start an Execution

```bash
EXEC_ARN=$(aws stepfunctions start-execution \
  --state-machine-arn $STATE_MACHINE_ARN \
  --input '{
    "orderId":    "ord-001",
    "customerId": "cust-42",
    "amount":     149.99,
    "items":      [{"sku": "WIDGET-1", "qty": 2}]
  }' \
  --query 'executionArn' --output text)

echo $EXEC_ARN
```

### Check Execution Status

```bash
aws stepfunctions describe-execution \
  --execution-arn $EXEC_ARN \
  --query '{status: status, output: output}'
```

### View Execution History

```bash
aws stepfunctions get-execution-history \
  --execution-arn $EXEC_ARN
```

### List Executions

```bash
aws stepfunctions list-executions \
  --state-machine-arn $STATE_MACHINE_ARN \
  --status-filter RUNNING

aws stepfunctions list-executions \
  --state-machine-arn $STATE_MACHINE_ARN \
  --status-filter SUCCEEDED
```

### Update a State Machine

```bash
aws stepfunctions update-state-machine \
  --state-machine-arn $STATE_MACHINE_ARN \
  --definition file://order-workflow-v2.json
```

---

## Lambda Handler for Step Functions

Task state input is passed directly as the `event` parameter:

```python
def lambda_handler(event, context):
    # event = the current state's input (what was passed at StartExecution,
    #         modified by previous states)
    order_id  = event["orderId"]
    amount    = event["amount"]

    # Validate
    if amount <= 0:
        raise ValueError(f"Invalid amount: {amount}")  # caught by Catch → error state

    # Add a field — Step Functions merges/passes this as the next state's input
    return {
        **event,
        "validationStatus": "PASSED",
        "validatedAt": __import__("datetime").datetime.utcnow().isoformat(),
    }
```

**Key rule:** Whatever you return from a Task Lambda becomes the input to the next state.

---

## Input/Output Processing

Control what each state passes along using `InputPath`, `OutputPath`, `ResultPath`, and `Parameters`:

```json
"ProcessItem": {
  "Type":       "Task",
  "Resource":   "arn:aws:lambda:...:function:process-item",
  "InputPath":  "$.orderDetails",        // only pass orderDetails to Lambda
  "ResultPath": "$.processingResult",    // merge Lambda output back at this path
  "OutputPath": "$",                     // pass the whole state to next state
  "End": true
}
```

---

## Express vs Standard Workflows

| | Standard | Express |
|--|----------|---------|
| Duration | Up to 1 year | Up to 5 minutes |
| Execution semantics | At-least-once | At-least-once |
| Pricing | Per state transition | Per execution duration |
| History | Full history in console | CloudWatch Logs only |
| Use For | Long-running, auditable workflows | High-volume, short-duration workflows |

```bash
# Express workflow
aws stepfunctions create-state-machine \
  --name my-express-workflow \
  --type EXPRESS \
  --definition file://workflow.json \
  --role-arn ...
```

---

## Key Things to Remember

- Lambda return value becomes the next state's input — design your data shape carefully.
- Use `ResultPath` to add Lambda output to the existing input rather than replacing it.
- Always add `Catch` on Task states for production workflows — uncaught errors fail the execution.
- `Retry` should always come before `Catch` in a Task state.
- Step Functions charges per state transition in Standard mode — don't over-use Pass/Wait states.

---

Next: [16-cloudformation-iac.md](16-cloudformation-iac.md)

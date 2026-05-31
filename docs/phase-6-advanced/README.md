# Phase 6 — Advanced & IaC

**Goal:** Orchestrate multi-step workflows with Step Functions and define your entire infrastructure as code using CloudFormation. These are the skills that separate a practitioner from an architect.

**Duration:** ~1.5 weeks

---

## Services Covered

| Service | What It Does | Real-World Use Case |
|---------|-------------|-------------------|
| Step Functions | Visual workflow orchestrator — chains Lambda functions, handles retries, branching, parallel execution | Order fulfillment, data pipelines, approval workflows |
| CloudFormation | Define AWS infrastructure as JSON/YAML — deploy, update, and destroy it as a stack | Reproducible environments, CI/CD pipelines, versioned infrastructure |

---

## Why These Matter

**Step Functions** solves a real problem: you have 5 Lambda functions that should run in sequence, but chaining them via Lambda-calling-Lambda creates tight coupling, no visibility, and fragile retry logic. Step Functions gives you:
- Visual state machine designer
- Automatic retries with exponential backoff
- Error handling and fallback states
- Parallel branches
- Wait states (pause for hours/days)
- Full execution history

**CloudFormation** solves the "works on my machine" problem for infrastructure:
- Your entire stack is a single YAML/JSON file you can git-commit
- `aws cloudformation deploy` creates or updates the stack idempotently
- Delete the stack → all resources are cleaned up automatically

---

## Files in This Phase

| File | Description |
|------|-------------|
| [15-step-functions.md](15-step-functions.md) | Step Functions — state machines, state types, error handling, parallel |
| [16-cloudformation-iac.md](16-cloudformation-iac.md) | CloudFormation — templates, stacks, parameters, outputs |
| [project-07-order-workflow.md](project-07-order-workflow.md) | **Project:** Multi-step order fulfillment workflow with Step Functions, deployed via CloudFormation |

---

## Architecture of Project 7

```
POST /orders → Step Functions StartExecution
                │
                ├─ State 1: ValidateOrder (Lambda)
                │      ├─ Success → State 2
                │      └─ Failure → FailState (FAIL)
                │
                ├─ State 2: CheckInventory (Lambda)
                │      ├─ In Stock → State 3
                │      └─ Out of Stock → NotifyOutOfStock (Lambda) → SUCCEED
                │
                ├─ State 3: Parallel Processing
                │      ├─ Branch 1: ChargePayment (Lambda)
                │      └─ Branch 2: ReserveInventory (Lambda)
                │
                ├─ State 4: FulfillOrder (Lambda)
                │      └─ Updates DynamoDB status to FULFILLED
                │
                └─ State 5: SendConfirmation (Lambda)
                       └─ Logs email confirmation
```

---

## Learning Order

1. `15-step-functions.md` — understand state machine concepts first.
2. `16-cloudformation-iac.md` — learn how to write templates.
3. `project-07-order-workflow.md` — deploy the full workflow via CloudFormation.

---

You have completed the roadmap! Review all phases and challenge yourself with [extension ideas](#) in the project file.

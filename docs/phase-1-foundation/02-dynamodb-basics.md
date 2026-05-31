# DynamoDB — NoSQL Key-Value & Document Store

## What Is DynamoDB?

DynamoDB is AWS's managed NoSQL database. It stores data as **items** (think rows) inside **tables**. Each item is a collection of **attributes** (think columns, but schema-flexible). It is:

- **Serverless** — no server to manage or scale
- **Single-digit millisecond** read/write latency
- Great for key-based lookups, leaderboards, session data, carts, counters

**When NOT to use DynamoDB:** Complex joins, multi-table transactions, ad-hoc queries over all data — use RDS/PostgreSQL for those (covered in Phase 2).

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Table | Container for items |
| Item | A single record (up to 400 KB) |
| Attribute | A key-value field on an item |
| Partition Key (PK) | Required. Determines which partition stores the item. Must be unique if there is no sort key. |
| Sort Key (SK) | Optional. Combined with PK to form a composite primary key. Enables range queries. |
| GSI | Global Secondary Index — query by a non-primary attribute |
| LSI | Local Secondary Index — alternate sort key on the same partition |

---

## CLI Walkthrough

### Create a Table

Simple table with only a partition key:
```bash
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=userId,AttributeType=S \
  --key-schema AttributeName=userId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

Table with a composite key (partition + sort):
```bash
aws dynamodb create-table \
  --table-name Orders \
  --attribute-definitions \
      AttributeName=customerId,AttributeType=S \
      AttributeName=orderId,AttributeType=S \
  --key-schema \
      AttributeName=customerId,KeyType=HASH \
      AttributeName=orderId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
```

List tables:
```bash
aws dynamodb list-tables
```

Describe a table (schema, indexes, status):
```bash
aws dynamodb describe-table --table-name Users
```

### Put an Item

```bash
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "userId":  {"S": "user-001"},
    "name":    {"S": "Alice"},
    "email":   {"S": "alice@example.com"},
    "age":     {"N": "30"},
    "active":  {"BOOL": true},
    "tags":    {"SS": ["admin", "beta"]}
  }'
```

DynamoDB attribute type codes:

| Code | Type |
|------|------|
| S | String |
| N | Number (stored as string) |
| BOOL | Boolean |
| NULL | Null |
| B | Binary (Base64) |
| SS | String Set |
| NS | Number Set |
| L | List |
| M | Map (nested object) |

### Get an Item

```bash
aws dynamodb get-item \
  --table-name Users \
  --key '{"userId": {"S": "user-001"}}'
```

Only fetch specific attributes:
```bash
aws dynamodb get-item \
  --table-name Users \
  --key '{"userId": {"S": "user-001"}}' \
  --projection-expression "name, email"
```

### Update an Item

```bash
aws dynamodb update-item \
  --table-name Users \
  --key '{"userId": {"S": "user-001"}}' \
  --update-expression "SET age = :a, #st = :s" \
  --expression-attribute-names '{"#st": "status"}' \
  --expression-attribute-values '{":a": {"N": "31"}, ":s": {"S": "verified"}}'
```

Atomic counter increment:
```bash
aws dynamodb update-item \
  --table-name Users \
  --key '{"userId": {"S": "user-001"}}' \
  --update-expression "ADD visitCount :one" \
  --expression-attribute-values '{":one": {"N": "1"}}' \
  --return-values UPDATED_NEW
```

### Delete an Item

```bash
aws dynamodb delete-item \
  --table-name Users \
  --key '{"userId": {"S": "user-001"}}'
```

### Query (uses primary key)

Get all orders for a customer, sorted by orderId:
```bash
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "customerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "cust-001"}}'
```

Query with a sort key range:
```bash
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "customerId = :cid AND orderId BETWEEN :start AND :end" \
  --expression-attribute-values '{
    ":cid":   {"S": "cust-001"},
    ":start": {"S": "2024-01"},
    ":end":   {"S": "2024-06"}
  }'
```

### Scan (reads every item — use sparingly)

```bash
aws dynamodb scan \
  --table-name Users \
  --filter-expression "age > :min" \
  --expression-attribute-values '{":min": {"N": "25"}}'
```

> Scan reads the entire table. On large tables in real AWS it's expensive and slow. Always prefer Query when possible.

---

## Python (boto3) Walkthrough

```python
import boto3
from boto3.dynamodb.conditions import Key, Attr

dynamodb = boto3.resource(
    "dynamodb",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

# Create table
table = dynamodb.create_table(
    TableName="Products",
    KeySchema=[
        {"AttributeName": "productId", "KeyType": "HASH"},
        {"AttributeName": "category",  "KeyType": "RANGE"},
    ],
    AttributeDefinitions=[
        {"AttributeName": "productId", "AttributeType": "S"},
        {"AttributeName": "category",  "AttributeType": "S"},
    ],
    BillingMode="PAY_PER_REQUEST",
)
table.meta.client.get_waiter("table_exists").wait(TableName="Products")

# Reference an existing table
table = dynamodb.Table("Products")

# Put item (Python dicts — no type annotation needed with resource API)
table.put_item(Item={
    "productId": "prod-001",
    "category":  "electronics",
    "name":      "Wireless Mouse",
    "price":     29.99,
    "stock":     150,
    "tags":      ["wireless", "usb-c"],
})

# Get item
resp = table.get_item(Key={"productId": "prod-001", "category": "electronics"})
item = resp["Item"]
print(item["name"])  # Wireless Mouse

# Update
table.update_item(
    Key={"productId": "prod-001", "category": "electronics"},
    UpdateExpression="SET price = :p, stock = stock - :sold",
    ExpressionAttributeValues={":p": 24.99, ":sold": 5},
)

# Query — all products in category 'electronics'
resp = table.query(
    KeyConditionExpression=Key("category").eq("electronics")
    # Note: this requires category to be the HASH key or a GSI
)

# Scan with filter
resp = table.scan(
    FilterExpression=Attr("price").lt(30) & Attr("stock").gt(0)
)
for item in resp["Items"]:
    print(item["name"], item["price"])

# Batch write (efficient for bulk inserts)
with table.batch_writer() as batch:
    for i in range(100):
        batch.put_item(Item={
            "productId": f"prod-{i:03d}",
            "category":  "test",
            "name":      f"Product {i}",
            "price":     float(i),
        })

# Delete item
table.delete_item(Key={"productId": "prod-001", "category": "electronics"})

# Delete table
table.delete()
```

---

## Designing a Good Table Schema

DynamoDB rewards **access-pattern-driven design**. Think about your queries first, then design keys.

**Example: Blog platform**

Access patterns:
1. Get all posts by a user
2. Get a specific post by user + post ID
3. Get all posts (admin scan — acceptable)

Table design:
```
Table: Posts
PK: userId     (HASH)
SK: postId     (RANGE)  ← formatted as YYYY-MM-DD#uuid for date sorting

Item example:
{
  "userId": "user-001",
  "postId": "2024-06-15#abc123",
  "title":  "My First Post",
  "body":   "...",
  "views":  0
}
```

Query 1 (all posts by user):
```bash
aws dynamodb query \
  --table-name Posts \
  --key-condition-expression "userId = :uid" \
  --expression-attribute-values '{":uid": {"S": "user-001"}}'
```

Query 2 (specific post):
```bash
aws dynamodb get-item \
  --table-name Posts \
  --key '{"userId": {"S": "user-001"}, "postId": {"S": "2024-06-15#abc123"}}'
```

---

## Key Things to Remember

- DynamoDB is fast for key-based access but slow/expensive for ad-hoc queries.
- Always use `PAY_PER_REQUEST` billing mode in Floci (and dev) — no capacity planning needed.
- Avoid Scan on large tables; use Query or GSIs.
- The `ADD` operation in update expressions is perfect for atomic counters.
- `#attribute_name` syntax in expressions avoids clashes with reserved words.

---

Next: [03-lambda-intro.md](03-lambda-intro.md)

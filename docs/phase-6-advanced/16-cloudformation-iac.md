# CloudFormation — Infrastructure as Code

## What Is CloudFormation?

CloudFormation lets you define your AWS infrastructure in a YAML or JSON **template** file. You deploy the template as a **stack**. CloudFormation creates, updates, and deletes all the resources described in the template, in the right order, handling dependencies automatically.

**Why IaC?**
- Reproducible — deploy the same stack to dev, staging, and prod
- Version controlled — infrastructure changes go through git
- Self-documenting — the template is the source of truth
- Safe rollback — CloudFormation rolls back on failure

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Template | The YAML/JSON file describing resources |
| Stack | A deployed instance of a template (a named collection of AWS resources) |
| Resource | An AWS resource declared in the template (`AWS::S3::Bucket`, `AWS::Lambda::Function`, etc.) |
| Parameter | An input variable declared at deploy time (e.g., environment name, DB password) |
| Output | A value exported from the stack (e.g., API URL, bucket name) |
| Ref | Intrinsic function to reference another resource's ID |
| Sub | String interpolation using `${LogicalId}` syntax |
| GetAtt | Get a specific attribute of a resource |
| Change Set | A preview of what CloudFormation will change before applying |

---

## Template Structure

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "My application stack"

Parameters:
  Environment:
    Type:          String
    Default:       dev
    AllowedValues: [dev, staging, prod]
    Description:   Deployment environment

  TableName:
    Type:    String
    Default: MyTable

Conditions:
  IsProd: !Equals [!Ref Environment, prod]

Resources:
  # ← All your AWS resources go here

Outputs:
  ApiUrl:
    Value:       !Sub "https://${MyApi}.execute-api.${AWS::Region}.amazonaws.com"
    Description: The API Gateway URL
    Export:
      Name: !Sub "${AWS::StackName}-ApiUrl"
```

---

## Resource Examples

### S3 Bucket

```yaml
MyBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: !Sub "${AWS::StackName}-assets"
    VersioningConfiguration:
      Status: Enabled
    Tags:
      - Key: Stack
        Value: !Ref AWS::StackName
```

### DynamoDB Table

```yaml
OrdersTable:
  Type: AWS::DynamoDB::Table
  Properties:
    TableName: !Sub "${AWS::StackName}-orders"
    BillingMode: PAY_PER_REQUEST
    AttributeDefinitions:
      - AttributeName: orderId
        AttributeType: S
      - AttributeName: customerId
        AttributeType: S
    KeySchema:
      - AttributeName: orderId
        KeyType: HASH
    GlobalSecondaryIndexes:
      - IndexName: byCustomer
        KeySchema:
          - AttributeName: customerId
            KeyType: HASH
        Projection:
          ProjectionType: ALL
```

### IAM Role for Lambda

```yaml
LambdaExecutionRole:
  Type: AWS::IAM::Role
  Properties:
    RoleName: !Sub "${AWS::StackName}-lambda-role"
    AssumeRolePolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
    ManagedPolicyArns:
      - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
    Policies:
      - PolicyName: DynamoDBAccess
        PolicyDocument:
          Version: "2012-10-17"
          Statement:
            - Effect: Allow
              Action:
                - dynamodb:PutItem
                - dynamodb:GetItem
                - dynamodb:UpdateItem
                - dynamodb:DeleteItem
                - dynamodb:Query
              Resource: !GetAtt OrdersTable.Arn
```

### Lambda Function

```yaml
OrderHandler:
  Type: AWS::Lambda::Function
  Properties:
    FunctionName: !Sub "${AWS::StackName}-order-handler"
    Runtime:     python3.12
    Handler:     handler.lambda_handler
    Role:        !GetAtt LambdaExecutionRole.Arn
    Code:
      ZipFile: |
        import json
        def lambda_handler(event, context):
            return {"statusCode": 200, "body": json.dumps({"hello": "world"})}
    Environment:
      Variables:
        TABLE_NAME: !Ref OrdersTable
        ENVIRONMENT: !Ref Environment
    Timeout: 30
    MemorySize: 256
```

For real code (not inline), use an S3 bucket:
```yaml
    Code:
      S3Bucket: !Ref DeploymentBucket
      S3Key: lambda/handler.zip
```

### SQS Queue with DLQ

```yaml
OrderDLQ:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: !Sub "${AWS::StackName}-orders-dlq"
    MessageRetentionPeriod: 1209600  # 14 days

OrderQueue:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: !Sub "${AWS::StackName}-orders"
    VisibilityTimeout: 60
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt OrderDLQ.Arn
      maxReceiveCount:     3
```

### SNS Topic with SQS Subscription

```yaml
OrderTopic:
  Type: AWS::SNS::Topic
  Properties:
    TopicName: !Sub "${AWS::StackName}-order-events"

OrderQueueSubscription:
  Type: AWS::SNS::Subscription
  Properties:
    TopicArn: !Ref OrderTopic
    Protocol: sqs
    Endpoint: !GetAtt OrderQueue.Arn

OrderQueuePolicy:
  Type: AWS::SQS::QueuePolicy
  Properties:
    Queues:
      - !Ref OrderQueue
    PolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: sns.amazonaws.com
          Action: sqs:SendMessage
          Resource: !GetAtt OrderQueue.Arn
          Condition:
            ArnEquals:
              aws:SourceArn: !Ref OrderTopic
```

---

## CLI Walkthrough

### Validate a Template

```bash
aws cloudformation validate-template --template-body file://template.yaml
```

### Deploy a Stack

```bash
aws cloudformation deploy \
  --stack-name my-app-dev \
  --template-file template.yaml \
  --parameter-overrides \
    Environment=dev \
    TableName=my-table \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM
```

`--capabilities CAPABILITY_IAM` is required whenever the template creates IAM resources.

### Preview Changes (Change Set)

```bash
aws cloudformation create-change-set \
  --stack-name my-app-dev \
  --change-set-name my-change \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM

aws cloudformation describe-change-set \
  --stack-name my-app-dev \
  --change-set-name my-change

aws cloudformation execute-change-set \
  --stack-name my-app-dev \
  --change-set-name my-change
```

### Describe Stack Resources

```bash
aws cloudformation describe-stack-resources \
  --stack-name my-app-dev

aws cloudformation describe-stacks \
  --stack-name my-app-dev \
  --query 'Stacks[0].Outputs'
```

### Delete a Stack (deletes ALL resources)

```bash
aws cloudformation delete-stack --stack-name my-app-dev

aws cloudformation wait stack-delete-complete \
  --stack-name my-app-dev
```

---

## Full Working Example

A minimal stack with an S3 bucket, DynamoDB table, Lambda function, and API Gateway:

```yaml
# template.yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Hello World API stack"

Parameters:
  Env:
    Type:    String
    Default: dev

Resources:
  DataTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - {AttributeName: id, AttributeType: S}
      KeySchema:
        - {AttributeName: id, KeyType: HASH}

  HandlerRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - {Effect: Allow, Principal: {Service: lambda.amazonaws.com}, Action: sts:AssumeRole}
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: DDB
          PolicyDocument:
            Statement:
              - Effect: Allow
                Action: [dynamodb:PutItem, dynamodb:GetItem, dynamodb:Scan]
                Resource: !GetAtt DataTable.Arn

  HandlerFn:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.12
      Handler: index.handler
      Role:    !GetAtt HandlerRole.Arn
      Environment:
        Variables:
          TABLE: !Ref DataTable
      Code:
        ZipFile: |
          import json, os, boto3
          ddb = boto3.resource("dynamodb", endpoint_url="http://host.docker.internal:4566",
                               aws_access_key_id="test", aws_secret_access_key="test")
          def handler(event, context):
              table = ddb.Table(os.environ["TABLE"])
              items = table.scan()["Items"]
              return {"statusCode": 200, "body": json.dumps(items)}

Outputs:
  TableName:
    Value: !Ref DataTable
  FunctionName:
    Value: !Ref HandlerFn
```

Deploy:
```bash
aws cloudformation deploy \
  --stack-name hello-world \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM

aws cloudformation describe-stacks \
  --stack-name hello-world \
  --query 'Stacks[0].Outputs'
```

---

## Key Things to Remember

- Use `!Ref` for the logical ID of a resource (returns its primary identifier — bucket name, table name, etc.).
- Use `!GetAtt` for other attributes: `!GetAtt MyTable.Arn`, `!GetAtt MyLambda.Arn`.
- Use `!Sub` for string interpolation: `!Sub "arn:aws:s3:::${BucketName}/*"`.
- Always run `validate-template` before deploying.
- Use Change Sets in production — preview before you commit.
- Delete a stack to clean up all resources at once — no need to remember what you created.

---

Next: [project-07-order-workflow.md](project-07-order-workflow.md)

# Project 6 — Authenticated & Encrypted Notes API

## What You Will Build

A notes API where:
- Users sign up and log in via Cognito
- API Gateway protects all `/notes` routes with a Cognito JWT authorizer
- Note content is encrypted with KMS before storing in DynamoDB
- Only the note's author can read or delete their notes

**Services used:** API Gateway · Lambda · Cognito · KMS · DynamoDB

```
POST /auth/signup    → register user in Cognito
POST /auth/login     → authenticate → AccessToken (JWT)

POST /notes          (Bearer: <AccessToken>)
  → API Gateway validates JWT
  → Lambda extracts userId from claims
  → KMS encrypts note content
  → DynamoDB stores: {userId, noteId, encryptedContent, encryptedDataKey}

GET /notes           (Bearer: <AccessToken>)
  → API Gateway validates JWT
  → Lambda queries DynamoDB for user's notes
  → KMS decrypts each note's content
  → returns plaintext notes

DELETE /notes/{id}   (Bearer: <AccessToken>)
  → verifies note belongs to the caller
  → DynamoDB delete
```

---

## Step 1 — Infrastructure Setup

```bash
# DynamoDB table
aws dynamodb create-table \
  --table-name Notes \
  --attribute-definitions \
    AttributeName=userId,AttributeType=S \
    AttributeName=noteId,AttributeType=S \
  --key-schema \
    AttributeName=userId,KeyType=HASH \
    AttributeName=noteId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# KMS key
KEY_ID=$(aws kms create-key \
  --description "Notes app encryption key" \
  --key-usage ENCRYPT_DECRYPT \
  --key-spec SYMMETRIC_DEFAULT \
  --query 'KeyMetadata.KeyId' --output text)
aws kms create-alias --alias-name alias/notes-key --target-key-id $KEY_ID
echo "KMS Key ID: $KEY_ID"

# Cognito user pool
POOL_ID=$(aws cognito-idp create-user-pool \
  --pool-name notes-app-users \
  --policies '{"PasswordPolicy":{"MinimumLength":8,"RequireUppercase":false,"RequireLowercase":false,"RequireNumbers":false,"RequireSymbols":false}}' \
  --auto-verified-attributes email \
  --username-attributes email \
  --query 'UserPool.Id' --output text)

CLIENT_ID=$(aws cognito-idp create-user-pool-client \
  --user-pool-id $POOL_ID \
  --client-name notes-client \
  --no-generate-secret \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH \
  --query 'UserPoolClient.ClientId' --output text)

echo "Pool: $POOL_ID | Client: $CLIENT_ID"
```

---

## Step 2 — Lambda Handler

```python
# handler.py
import json, os, uuid, base64, boto3

ENDPOINT = os.environ.get("AWS_ENDPOINT", "http://localhost:4566")
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")
REGION   = "us-east-1"
KMS_KEY  = os.environ["KMS_KEY_ID"]

_ddb = _kms = _cognito = None

def ddb():
    global _ddb
    if _ddb is None:
        _ddb = boto3.resource("dynamodb", region_name=REGION, endpoint_url=ENDPOINT, **CREDS)
    return _ddb

def kms():
    global _kms
    if _kms is None:
        _kms = boto3.client("kms", region_name=REGION, endpoint_url=ENDPOINT, **CREDS)
    return _kms

def cognito():
    global _cognito
    if _cognito is None:
        _cognito = boto3.client("cognito-idp", region_name=REGION, endpoint_url=ENDPOINT, **CREDS)
    return _cognito


def encrypt_content(plaintext: str) -> dict:
    resp            = kms().encrypt(KeyId=KMS_KEY, Plaintext=plaintext.encode())
    ciphertext_b64  = base64.b64encode(resp["CiphertextBlob"]).decode()
    return ciphertext_b64

def decrypt_content(ciphertext_b64: str) -> str:
    ciphertext = base64.b64decode(ciphertext_b64)
    resp       = kms().decrypt(CiphertextBlob=ciphertext)
    return resp["Plaintext"].decode()


def ok(data, status=200):
    return {"statusCode": status, "headers": {"Content-Type": "application/json"},
            "body": json.dumps(data)}

def err(msg, status=400):
    return {"statusCode": status, "body": json.dumps({"error": msg})}


def get_user_id(event) -> str:
    """Extract userId from Cognito JWT claims injected by API Gateway."""
    claims = event.get("requestContext", {}).get("authorizer", {}).get("jwt", {}).get("claims", {})
    return claims.get("sub") or claims.get("cognito:username", "anonymous")


def lambda_handler(event, context):
    http   = event["requestContext"]["http"]
    method = http["method"]
    path   = http["path"]
    body   = json.loads(event.get("body") or "{}")
    params = event.get("pathParameters") or {}

    # ── Auth routes (no JWT required) ──────────────────────────────────────
    if method == "POST" and path == "/auth/signup":
        email    = body.get("email", "")
        password = body.get("password", "")
        name     = body.get("name", "")

        if not email or not password:
            return err("email and password required")

        cognito().sign_up(
            ClientId=os.environ["COGNITO_CLIENT_ID"],
            Username=email,
            Password=password,
            UserAttributes=[
                {"Name": "email", "Value": email},
                {"Name": "name",  "Value": name},
            ],
        )
        cognito().admin_confirm_sign_up(
            UserPoolId=os.environ["COGNITO_POOL_ID"], Username=email
        )
        return ok({"message": "Account created. You can now log in."}, 201)

    if method == "POST" and path == "/auth/login":
        resp = cognito().initiate_auth(
            ClientId=os.environ["COGNITO_CLIENT_ID"],
            AuthFlow="USER_PASSWORD_AUTH",
            AuthParameters={
                "USERNAME": body.get("email", ""),
                "PASSWORD": body.get("password", ""),
            },
        )
        auth = resp["AuthenticationResult"]
        return ok({
            "accessToken":  auth["AccessToken"],
            "idToken":      auth["IdToken"],
            "expiresIn":    auth["ExpiresIn"],
        })

    # ── Protected routes ────────────────────────────────────────────────────
    user_id = get_user_id(event)

    if method == "GET" and path == "/notes":
        table = ddb().Table("Notes")
        resp  = table.query(
            KeyConditionExpression=boto3.dynamodb.conditions.Key("userId").eq(user_id)
        )
        notes = []
        for item in resp["Items"]:
            try:
                plaintext = decrypt_content(item["encryptedContent"])
                notes.append({
                    "noteId":    item["noteId"],
                    "content":   plaintext,
                    "createdAt": item.get("createdAt", ""),
                })
            except Exception:
                # Skip notes that can't be decrypted
                pass
        return ok(notes)

    if method == "POST" and path == "/notes":
        content = (body.get("content") or "").strip()
        if not content:
            return err("content is required")

        note_id   = str(uuid.uuid4())
        encrypted = encrypt_content(content)

        ddb().Table("Notes").put_item(Item={
            "userId":           user_id,
            "noteId":           note_id,
            "encryptedContent": encrypted,
            "createdAt":        __import__("datetime").datetime.utcnow().isoformat(),
        })
        return ok({"noteId": note_id, "message": "Note saved and encrypted"}, 201)

    if method == "DELETE" and path.startswith("/notes/"):
        note_id = params.get("noteId", "")
        table   = ddb().Table("Notes")

        # Ensure the note belongs to the caller
        resp = table.get_item(Key={"userId": user_id, "noteId": note_id})
        if "Item" not in resp:
            return err("note not found", 404)

        table.delete_item(Key={"userId": user_id, "noteId": note_id})
        return {"statusCode": 204, "body": ""}

    return err("not found", 404)
```

---

## Step 3 — Deploy

```bash
pip3 install boto3 -t ./pkg/
cp handler.py ./pkg/
cd pkg && zip -r ../notes.zip . && cd ..

aws lambda create-function \
  --function-name notes-api \
  --runtime python3.12 \
  --handler handler.lambda_handler \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --zip-file fileb://notes.zip \
  --environment Variables="{
    \"AWS_ENDPOINT\":         \"http://host.docker.internal:4566\",
    \"KMS_KEY_ID\":           \"alias/notes-key\",
    \"COGNITO_POOL_ID\":      \"$POOL_ID\",
    \"COGNITO_CLIENT_ID\":    \"$CLIENT_ID\"
  }" \
  --timeout 30

# API Gateway
API_ID=$(aws apigatewayv2 create-api \
  --name notes-api \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins='["*"]',AllowMethods='["GET","POST","DELETE"]',AllowHeaders='["Content-Type","Authorization"]' \
  --query 'ApiId' --output text)

LAMBDA_ARN=$(aws lambda get-function \
  --function-name notes-api --query 'Configuration.FunctionArn' --output text)

INT_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN --payload-format-version 2.0 \
  --query 'IntegrationId' --output text)

# Public routes
for ROUTE in "POST /auth/signup" "POST /auth/login"; do
  aws apigatewayv2 create-route --api-id $API_ID \
    --route-key "$ROUTE" --target "integrations/$INT_ID"
done

# Protected routes — attach Cognito authorizer
AUTHORIZER_ID=$(aws apigatewayv2 create-authorizer \
  --api-id $API_ID \
  --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --name cognito-auth \
  --jwt-configuration Audience=$CLIENT_ID,Issuer=https://cognito-idp.us-east-1.amazonaws.com/$POOL_ID \
  --query 'AuthorizerId' --output text)

for ROUTE in "GET /notes" "POST /notes" "DELETE /notes/{noteId}"; do
  ROUTE_ID=$(aws apigatewayv2 create-route \
    --api-id $API_ID --route-key "$ROUTE" \
    --target "integrations/$INT_ID" \
    --authorization-type JWT --authorizer-id $AUTHORIZER_ID \
    --query 'RouteId' --output text)
done

aws apigatewayv2 create-stage \
  --api-id $API_ID --stage-name '$default' --auto-deploy

aws lambda add-permission \
  --function-name notes-api --statement-id apigw \
  --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:000000000000:$API_ID/*/*"

echo "Base URL: http://localhost:4566/restapis/$API_ID/\$default/_user_request_"
```

---

## Step 4 — Test

```bash
BASE="http://localhost:4566/restapis/$API_ID/\$default/_user_request_"

# 1. Sign up
curl -s -X POST "$BASE/auth/signup" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"Password123","name":"Alice"}' \
  | python3 -m json.tool

# 2. Log in
TOKENS=$(curl -s -X POST "$BASE/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"Password123"}')
TOKEN=$(echo $TOKENS | python3 -c "import sys,json; print(json.load(sys.stdin)['accessToken'])")

# 3. Try accessing /notes without token — should get 401
curl -s "$BASE/notes"

# 4. Create a note
curl -s -X POST "$BASE/notes" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"content":"This is my secret note. KMS encrypts it before storing."}' \
  | python3 -m json.tool

# 5. List notes (KMS decrypts on the fly)
curl -s "$BASE/notes" \
  -H "Authorization: Bearer $TOKEN" \
  | python3 -m json.tool

# 6. Check what's stored in DynamoDB — should be unreadable ciphertext
aws dynamodb scan --table-name Notes \
  --query 'Items[*].{noteId:noteId.S, encrypted:encryptedContent.S}' \
  | python3 -m json.tool

# 7. Delete a note
NOTE_ID=$(curl -s "$BASE/notes" -H "Authorization: Bearer $TOKEN" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)[0]['noteId'])")

curl -s -X DELETE "$BASE/notes/$NOTE_ID" \
  -H "Authorization: Bearer $TOKEN"
# 204 No Content
```

---

## What You Learned

- Setting up Cognito user pools and app clients
- Authenticating users and handling JWT tokens
- Protecting API Gateway routes with a Cognito JWT authorizer
- Extracting the authenticated user's ID from JWT claims in Lambda
- Encrypting/decrypting data with KMS before storing in DynamoDB
- Per-user data isolation (only the owner can read/delete their notes)

---

Continue to [Phase 6 →](../phase-6-advanced/README.md)

# Cognito — User Authentication

## What Is Cognito?

Cognito is AWS's managed user authentication service. It handles:

- **User sign-up and sign-in** (username/password, email, phone)
- **JWT token issuance** — on successful login it returns `AccessToken`, `IdToken`, and `RefreshToken`
- **API Gateway integration** — automatically validate JWTs before invoking your Lambda
- **OAuth2 / OIDC** — social logins (Google, Facebook) and enterprise federation (SAML, LDAP)

**Cognito has two components:**

| Component | What It Does |
|-----------|-------------|
| User Pool | Stores user accounts, handles authentication, issues JWTs |
| Identity Pool | Maps authenticated users to temporary AWS credentials (for direct AWS SDK calls from the browser — less common) |

For most REST API use cases, you only need a **User Pool**.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| User Pool | The user directory — stores usernames, passwords, attributes |
| App Client | A client allowed to interact with the pool (your web app, mobile app) |
| AccessToken | JWT proving the user is authenticated; used for API authorization |
| IdToken | JWT with user attributes (email, name, etc.) |
| RefreshToken | Long-lived token to get new Access/Id tokens without re-login |
| Authorizer | API Gateway checks this JWT on every request before calling Lambda |
| Attribute | User data field: `email`, `name`, `phone_number`, `custom:role` |

---

## CLI Walkthrough

### Create a User Pool

```bash
POOL_ID=$(aws cognito-idp create-user-pool \
  --pool-name my-app-users \
  --policies '{
    "PasswordPolicy": {
      "MinimumLength": 8,
      "RequireUppercase": false,
      "RequireLowercase": false,
      "RequireNumbers": false,
      "RequireSymbols": false
    }
  }' \
  --auto-verified-attributes email \
  --username-attributes email \
  --query 'UserPool.Id' --output text)

echo "Pool ID: $POOL_ID"
```

### Create an App Client

```bash
CLIENT_ID=$(aws cognito-idp create-user-pool-client \
  --user-pool-id $POOL_ID \
  --client-name my-app-client \
  --no-generate-secret \
  --explicit-auth-flows \
    ALLOW_USER_PASSWORD_AUTH \
    ALLOW_REFRESH_TOKEN_AUTH \
  --query 'UserPoolClient.ClientId' --output text)

echo "Client ID: $CLIENT_ID"
```

### Sign Up a User

```bash
aws cognito-idp sign-up \
  --client-id $CLIENT_ID \
  --username alice@example.com \
  --password Password123 \
  --user-attributes \
    Name=email,Value=alice@example.com \
    Name=name,Value=Alice
```

### Confirm the User (skip email verification in Floci)

```bash
aws cognito-idp admin-confirm-sign-up \
  --user-pool-id $POOL_ID \
  --username alice@example.com
```

### Sign In (Get Tokens)

```bash
TOKENS=$(aws cognito-idp initiate-auth \
  --client-id $CLIENT_ID \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME=alice@example.com,PASSWORD=Password123)

ACCESS_TOKEN=$(echo $TOKENS | python3 -c \
  "import sys,json; print(json.load(sys.stdin)['AuthenticationResult']['AccessToken'])")
ID_TOKEN=$(echo $TOKENS | python3 -c \
  "import sys,json; print(json.load(sys.stdin)['AuthenticationResult']['IdToken'])")
REFRESH_TOKEN=$(echo $TOKENS | python3 -c \
  "import sys,json; print(json.load(sys.stdin)['AuthenticationResult']['RefreshToken'])")

echo "AccessToken: ${ACCESS_TOKEN:0:50}..."
```

### Get User Info

```bash
aws cognito-idp get-user --access-token $ACCESS_TOKEN
```

### Refresh Tokens

```bash
aws cognito-idp initiate-auth \
  --client-id $CLIENT_ID \
  --auth-flow REFRESH_TOKEN_AUTH \
  --auth-parameters REFRESH_TOKEN=$REFRESH_TOKEN
```

### Admin Operations

```bash
# Create user as admin
aws cognito-idp admin-create-user \
  --user-pool-id $POOL_ID \
  --username bob@example.com \
  --temporary-password Temp123! \
  --user-attributes Name=email,Value=bob@example.com Name=email_verified,Value=true

# Set permanent password
aws cognito-idp admin-set-user-password \
  --user-pool-id $POOL_ID \
  --username bob@example.com \
  --password Password123 \
  --permanent

# Disable a user
aws cognito-idp admin-disable-user \
  --user-pool-id $POOL_ID \
  --username bob@example.com

# Delete a user
aws cognito-idp admin-delete-user \
  --user-pool-id $POOL_ID \
  --username bob@example.com

# List users
aws cognito-idp list-users --user-pool-id $POOL_ID
```

---

## API Gateway Cognito Authorizer

Attach Cognito to API Gateway so every request must include a valid JWT:

```bash
# Create the authorizer
AUTHORIZER_ID=$(aws apigatewayv2 create-authorizer \
  --api-id $API_ID \
  --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --name cognito-authorizer \
  --jwt-configuration \
    Audience=$CLIENT_ID,\
    Issuer=https://cognito-idp.us-east-1.amazonaws.com/$POOL_ID \
  --query 'AuthorizerId' --output text)

# Attach authorizer to a route
aws apigatewayv2 update-route \
  --api-id $API_ID \
  --route-id $ROUTE_ID \
  --authorization-type JWT \
  --authorizer-id $AUTHORIZER_ID
```

Now API Gateway validates the JWT before calling Lambda. Invalid/expired tokens get a 401 automatically.

---

## Python — Cognito in Lambda

```python
import boto3
import json
import os
from functools import wraps

cognito = boto3.client(
    "cognito-idp",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

POOL_ID   = os.environ["COGNITO_POOL_ID"]
CLIENT_ID = os.environ["COGNITO_CLIENT_ID"]


def signup(email: str, password: str, name: str) -> dict:
    cognito.sign_up(
        ClientId=CLIENT_ID,
        Username=email,
        Password=password,
        UserAttributes=[
            {"Name": "email", "Value": email},
            {"Name": "name",  "Value": name},
        ],
    )
    cognito.admin_confirm_sign_up(UserPoolId=POOL_ID, Username=email)
    return {"message": "User created", "email": email}


def login(email: str, password: str) -> dict:
    resp = cognito.initiate_auth(
        ClientId=CLIENT_ID,
        AuthFlow="USER_PASSWORD_AUTH",
        AuthParameters={"USERNAME": email, "PASSWORD": password},
    )
    auth = resp["AuthenticationResult"]
    return {
        "accessToken":  auth["AccessToken"],
        "idToken":      auth["IdToken"],
        "refreshToken": auth["RefreshToken"],
        "expiresIn":    auth["ExpiresIn"],
    }


def get_user_from_token(access_token: str) -> dict:
    resp = cognito.get_user(AccessToken=access_token)
    attrs = {a["Name"]: a["Value"] for a in resp["UserAttributes"]}
    return {"username": resp["Username"], **attrs}


def lambda_handler(event, context):
    http   = event["requestContext"]["http"]
    method = http["method"]
    path   = http["path"]
    body   = json.loads(event.get("body") or "{}")

    if method == "POST" and path == "/auth/signup":
        result = signup(body["email"], body["password"], body.get("name", ""))
        return {"statusCode": 201, "body": json.dumps(result)}

    if method == "POST" and path == "/auth/login":
        result = login(body["email"], body["password"])
        return {"statusCode": 200, "body": json.dumps(result)}

    # Protected route — API Gateway already validated the JWT
    if method == "GET" and path == "/me":
        # API Gateway puts the user's claims in requestContext
        claims = event["requestContext"]["authorizer"]["jwt"]["claims"]
        return {"statusCode": 200, "body": json.dumps({
            "email":    claims.get("email"),
            "username": claims.get("cognito:username"),
        })}

    return {"statusCode": 404, "body": json.dumps({"error": "not found"})}
```

---

## Key Things to Remember

- Floci auto-confirms users and doesn't send real verification emails — use `admin-confirm-sign-up`.
- Store only the `AccessToken` in the client (not `RefreshToken`) in localStorage — prefer HttpOnly cookies for security.
- JWT tokens expire (default 1 hour) — always handle 401s in your frontend and refresh.
- The Cognito JWT issuer URL format is `https://cognito-idp.<region>.amazonaws.com/<pool-id>`.
- In real AWS, verify JWTs using the pool's public JWKS endpoint, not by calling Cognito on every request.

---

Next: [14-kms-encryption.md](14-kms-encryption.md)

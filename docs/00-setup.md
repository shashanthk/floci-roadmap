# Setup Guide

Everything you need to install and configure before starting the roadmap.

---

## 1. Install Docker

Floci uses real Docker containers for services like Lambda, RDS, and ElastiCache, so Docker must be running before you start Floci.

**Mac:**
```bash
# Install Docker Desktop from https://www.docker.com/products/docker-desktop
# Or via Homebrew:
brew install --cask docker
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # log out and back in after this
```

**Windows:** Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop).

Verify Docker is running:
```bash
docker ps
```

---

## 2. Install Floci

```bash
curl -fsSL https://floci.io/install.sh | sh
```

Verify:
```bash
floci --version
```

### Start Floci

```bash
floci start
```

You should see output like:
```
Floci AWS emulator started in 24ms
Listening on http://localhost:4566
Services ready: s3, dynamodb, lambda, sqs, sns, ...
```

### Stop Floci

```bash
floci stop
```

### Persistent vs In-Memory Storage

By default Floci uses in-memory storage (data is lost on stop). For persistence across restarts:
```bash
floci start --storage=persistent
```

---

## 3. Install AWS CLI v2

**Mac:**
```bash
brew install awscli
```

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

**Windows:** Download the [AWS CLI MSI installer](https://awscli.amazonaws.com/AWSCLIV2.msi).

Verify:
```bash
aws --version
```

---

## 4. Configure AWS CLI for Floci

Floci does not require real AWS credentials — it only checks that they are non-empty.

```bash
aws configure
# AWS Access Key ID:     test
# AWS Secret Access Key: test
# Default region name:   us-east-1
# Default output format: json
```

Set the endpoint URL so every CLI call is routed to Floci instead of real AWS:

```bash
export AWS_ENDPOINT_URL=http://localhost:4566
```

Add this line to your `~/.bashrc` or `~/.zshrc` so it persists across terminal sessions:
```bash
echo 'export AWS_ENDPOINT_URL=http://localhost:4566' >> ~/.zshrc
source ~/.zshrc
```

Test the connection:
```bash
aws s3 ls
# Should return empty list (no error means it's working)
```

---

## 5. Install Python 3 and Boto3 (for Python projects)

Most projects in this roadmap use Python.

```bash
# Check if Python 3.10+ is installed
python3 --version

# Install pip and boto3
pip3 install boto3
```

### boto3 in scripts — always point at Floci

Every Python script that uses boto3 must specify the endpoint:

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)
```

A helper you can reuse across scripts:

```python
# aws_helper.py
import boto3

ENDPOINT = "http://localhost:4566"
REGION   = "us-east-1"
CREDS    = dict(aws_access_key_id="test", aws_secret_access_key="test")

def client(service):
    return boto3.client(service, region_name=REGION, endpoint_url=ENDPOINT, **CREDS)

def resource(service):
    return boto3.resource(service, region_name=REGION, endpoint_url=ENDPOINT, **CREDS)
```

---

## 6. Install Node.js (for Node/Next.js projects)

```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc
nvm install 20
nvm use 20

node --version   # v20.x.x
npm --version
```

AWS SDK for JavaScript v3:
```bash
npm install @aws-sdk/client-s3 @aws-sdk/client-dynamodb
```

---

## 7. Useful Aliases

Add these to your shell profile for convenience:

```bash
# Quick Floci AWS CLI shortcut (endpoint already set via env var)
alias aws-local='aws'

# Tail Lambda logs
alias lambda-logs='aws logs tail /aws/lambda'
```

---

## Quick Smoke Test

Run this after setup to confirm everything is wired correctly:

```bash
# 1. Floci is running
curl -s http://localhost:4566/_floci/health | python3 -m json.tool

# 2. Create an S3 bucket
aws s3 mb s3://my-test-bucket

# 3. List buckets
aws s3 ls
# Output: my-test-bucket

# 4. Put an object
echo "hello floci" | aws s3 cp - s3://my-test-bucket/hello.txt

# 5. Read it back
aws s3 cp s3://my-test-bucket/hello.txt -
# Output: hello floci

# 6. Clean up
aws s3 rb s3://my-test-bucket --force
```

If all six steps pass, you are ready to start [Phase 1](phase-1-foundation/README.md).

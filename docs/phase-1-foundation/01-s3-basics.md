# S3 — Simple Storage Service

## What Is S3?

S3 is AWS's object storage service. You store files (called **objects**) inside containers called **buckets**. Each object has a key (its path), a body (the data), and metadata. S3 is used for:

- Hosting static websites (HTML, CSS, JS)
- Storing user-uploaded files (images, videos, documents)
- Data lakes and analytics
- Backup and archival
- Lambda deployment packages

**Key concepts:**

| Term | Meaning |
|------|---------|
| Bucket | A named container. Globally unique in real AWS (Floci is local, so names only need to be unique per instance). |
| Object | A file stored in a bucket. Identified by its key (path-like string). |
| Key | The name of an object, e.g., `images/avatar.png`. |
| Prefix | A key prefix used to simulate folders, e.g., `images/`. |
| ACL | Access control list — who can read/write the bucket/object. |
| Versioning | Keep multiple versions of the same object. |

---

## CLI Walkthrough

Make sure Floci is running and `AWS_ENDPOINT_URL=http://localhost:4566` is set.

### Create a Bucket

```bash
aws s3 mb s3://my-app-bucket
```

List buckets:
```bash
aws s3 ls
```

### Upload Files

```bash
# Upload a single file
aws s3 cp ./index.html s3://my-app-bucket/index.html

# Upload a whole folder recursively
aws s3 cp ./public/ s3://my-app-bucket/ --recursive

# Upload with a content type header
aws s3 cp ./style.css s3://my-app-bucket/style.css \
  --content-type "text/css"
```

### List Objects

```bash
# List all objects
aws s3 ls s3://my-app-bucket/

# List objects under a prefix
aws s3 ls s3://my-app-bucket/images/

# List with human-readable sizes
aws s3 ls s3://my-app-bucket/ --human-readable --summarize
```

### Download Files

```bash
aws s3 cp s3://my-app-bucket/index.html ./downloaded.html
```

### Delete Objects

```bash
aws s3 rm s3://my-app-bucket/index.html

# Delete all objects with a prefix
aws s3 rm s3://my-app-bucket/images/ --recursive

# Delete the bucket and all contents
aws s3 rb s3://my-app-bucket --force
```

### Sync a Local Folder to S3

`sync` only uploads changed files (like rsync):
```bash
aws s3 sync ./public/ s3://my-app-bucket/ --delete
# --delete removes objects in S3 that no longer exist locally
```

---

## Static Website Hosting

S3 can serve a folder of HTML/CSS/JS files as a website.

```bash
# 1. Create a bucket
aws s3 mb s3://my-static-site

# 2. Enable static website hosting
aws s3 website s3://my-static-site \
  --index-document index.html \
  --error-document error.html

# 3. Make the bucket publicly readable
aws s3api put-bucket-acl \
  --bucket my-static-site \
  --acl public-read

# 4. Upload your site
aws s3 cp ./index.html s3://my-static-site/ \
  --acl public-read

# 5. Access the site (Floci exposes it at a predictable URL)
curl http://localhost:4566/my-static-site/index.html
```

---

## Python (boto3) Walkthrough

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="us-east-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
)

# Create bucket
s3.create_bucket(Bucket="my-app-bucket")

# Upload a file from disk
s3.upload_file("local.txt", "my-app-bucket", "remote/local.txt")

# Upload from a string in memory
import io
s3.upload_fileobj(io.BytesIO(b"hello world"), "my-app-bucket", "hello.txt")

# List objects
response = s3.list_objects_v2(Bucket="my-app-bucket")
for obj in response.get("Contents", []):
    print(obj["Key"], obj["Size"])

# Download to a file
s3.download_file("my-app-bucket", "hello.txt", "downloaded.txt")

# Read directly into memory
obj = s3.get_object(Bucket="my-app-bucket", Key="hello.txt")
data = obj["Body"].read().decode()
print(data)  # hello world

# Generate a pre-signed URL (expires in 1 hour)
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-app-bucket", "Key": "hello.txt"},
    ExpiresIn=3600,
)
print(url)

# Delete an object
s3.delete_object(Bucket="my-app-bucket", Key="hello.txt")

# Delete a bucket (must be empty first)
s3.delete_bucket(Bucket="my-app-bucket")
```

---

## S3 Event Notifications

S3 can trigger a Lambda function when objects are uploaded, deleted, etc.

```bash
# Create a notification configuration (see project-01 for a full example)
aws s3api put-bucket-notification-configuration \
  --bucket my-app-bucket \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:us-east-1:000000000000:function:my-handler",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'
```

---

## Versioning

```bash
# Enable versioning on a bucket
aws s3api put-bucket-versioning \
  --bucket my-app-bucket \
  --versioning-configuration Status=Enabled

# List all versions of an object
aws s3api list-object-versions \
  --bucket my-app-bucket \
  --prefix hello.txt

# Restore a specific version
aws s3api get-object \
  --bucket my-app-bucket \
  --key hello.txt \
  --version-id <version-id> \
  restored.txt
```

---

## Key Things to Remember

- Bucket names must be lowercase letters, numbers, and hyphens only.
- S3 keys use `/` as a delimiter to simulate folders but S3 is actually flat.
- `sync` is your best friend for deploying static sites.
- Always set `--content-type` when uploading CSS, JS, or JSON to avoid browser issues.
- In real AWS, public buckets have security implications — understand ACLs and bucket policies before making anything public.

---

Next: [02-dynamodb-basics.md](02-dynamodb-basics.md)

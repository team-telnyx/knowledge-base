---
title: Telnyx Object Encryption (SSE-C)
summary: Telnyx supports Server-Side Encryption with Customer-provided keys (SSE-C)
  for S3-compatible storage, allowing users to encrypt objects with their own AES256
  keys during upload via the PutObject API.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/object-encryption
updated_at: 2026-12-15T16:40:19Z
---

# Telnyx Object Encryption (SSE-C)

Telnyx supports Server-Side Encryption with Customer-provided keys (SSE-C) for S3-compatible storage, allowing users to encrypt objects with their own AES256 keys during upload via the PutObject API.

## Overview
Telnyx supports **SSE-C** ([Server-Side Encryption with Customer-provided keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html)), enabling encryption of objects using a user-supplied AES256 key at the time of upload.

## Regional Support
- Supported regions: US, APAC, and CA (specifically `ap-southeast-1` and `ca-central-1`).
- **Important**: On EU buckets, SSE-C headers are silently ignored. Objects are stored **unencrypted** and can be retrieved without the key.

## Usage Example
The following example demonstrates how to use `PutObject` with SSE-C encryption via the AWS CLI:

```bash
user@host ~ % aws s3api put-object \
  --body /path/to/file.png \
  --bucket mybestbucket \
  --key objenc \
  --sse-customer-algorithm AES256 \
  --sse-customer-key XXX
```

**Remember to replace `--sse-customer-key` with your actual encryption key.**

### Expected Response
```json
{
    "ETag": "\"18830c2cf6204ca111864bf967c40959\"",
    "SSECustomerAlgorithm": "AES256",
    "SSECustomerKeyMD5": "YYY"
}
```

For further details on SSE-C usage and implementation, refer to the [AWS S3 SSE-C documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html).

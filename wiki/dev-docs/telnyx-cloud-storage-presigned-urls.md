---
title: Telnyx Cloud Storage Presigned URLs
summary: Generates ephemeral presigned URLs for anonymous uploads and downloads to
  Telnyx Cloud Storage buckets, using the Telnyx API rather than AWS tools to protect
  your API key.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/presigned-urls
updated_at: 2026-12-15T16:40:35Z
---

# Telnyx Cloud Storage Presigned URLs

Generates ephemeral presigned URLs for anonymous uploads and downloads to Telnyx Cloud Storage buckets, using the Telnyx API rather than AWS tools to protect your API key.

## Supported Regions

Presigned URLs are currently supported for buckets located in the US, APAC, and CA (specifically `ap-southeast-1` and `ca-central-1`).

## Security Considerations

Do not generate presigned URLs with AWS SDKs, the AWS CLI, or other S3 presigning tools. Telnyx authenticates S3 requests using your Telnyx API key as the AWS Access Key ID. Standard AWS presigning can place that value in the URL (in `X-Amz-Credential`), exposing your **Telnyx API key** to anyone who receives or logs the link.

Use the [Telnyx Create Presigned Object URL API](https://developers.telnyx.com/api-reference/presigned-object-urls/create-presigned-object-url) instead. Never share an AWS-generated presigned URL for Telnyx Storage. If you have already shared one containing your key, rotate the exposed API key.

## Verification and TTL Limits

Creating a long-lived presigned URL is a privileged action. Non-verified accounts are limited to presigned URLs with a TTL no greater than 5 minutes.

To verify your account, [request and obtain Level 2 verification](https://portal.telnyx.com/#/account/my-account/verifications) status.

## Examples

Considering `8f0nh1jk8qvF` as an example of a presigned URL token, you can perform the following actions:

### Downloading an object using a presigned URL

```
curl -o my-object.bin https://us-central-1.telnyxcloudstorage.com/my-bucket/my-object.bin\?X-AMZ-Security-Token\=8f0nh1jk8qvf
```

### Uploading an object using a presigned URL

```
curl -X PUT -T a-new-object.bin https://us-central-1.telnyxcloudstorage.com/my-bucket/a-new-object.bin\?X-AMZ-Security-Token\=8f0nh1jk8qvf
```

Where `a-new-object.bin` is the file you want to upload to `my-bucket`. If the object already exists, it will be overwritten.

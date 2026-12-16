---
title: Telnyx Cloud Storage Authentication
summary: API requests to Telnyx Cloud Storage are authenticated using API Keys passed
  through an AWS Signature Version 4 authorization header. The Telnyx API key is substituted
  into the access-key-id field of the header, while other components (date, region,
  service, secret key) are ignored but retained for S3 compatibility.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/authentication
updated_at: 2026-12-15T16:39:49Z
---

# Telnyx Cloud Storage Authentication

API requests to Telnyx Cloud Storage are authenticated using API Keys passed through an AWS Signature Version 4 authorization header. The Telnyx API key is substituted into the access-key-id field of the header, while other components (date, region, service, secret key) are ignored but retained for S3 compatibility.

## API Key Authentication

API requests are authenticated with [API Keys](https://portal.telnyx.com/#/api-keys). Telnyx Storage requires passing an AWS Signature Version 4 authorization header in the API request. The Telnyx API key is substituted into the authorization header as the `access-key-id`. When a request is made, Telnyx parses the API key from the header, validates it, and then authorizes the request.

The remaining components of the authorization header (`date`, `aws-region`, `aws-service`, `secret-key`) are irrelevant to Telnyx and are ignored. They remain in the authorization header only to maintain S3 compatibility. As long as you pass an AWS Signature Version 4 authorization header with the Telnyx API key substituted into the `access-key-id` field, the request can be authenticated.

## Authorization Header Example

Below is an example authorization header. Replace `{{your_telnyx_api_key_here}}` with your actual Telnyx API Key and remove any new lines added after pasting.

```bash
Authorization: AWS4-HMAC-SHA256
Credential={{your_telnyx_api_key_here}}/20221129/us-east-1/s3/aws4_request,
SignedHeaders=host;range;x-amz-date,
Signature=d82d11938fe5edf39a778ec710ac79899bae1d9a46ae36607be30fb55f655a3c
```

## AWS CLI and Third-Party S3 Applications

When using Telnyx Storage with a third-party application or the AWS CLI, follow these credential mapping guidelines:

- **Access Key** → substitute in the Telnyx API token
- **Secret Access Key** → use a non-empty placeholder value if your client requires one. Do not duplicate your Telnyx API key in this field.

These credentials are for authenticated S3 operations only. Do not move the Telnyx API key to Secret Access Key or omit it from Access Key ID, as the current Telnyx Storage authentication implementation validates the Access Key ID, not the secret. See [Presigned URLs](https://developers.telnyx.com/docs/cloud-storage/presigned-urls) for safe temporary object sharing.

## Security Considerations

Do not generate presigned URLs with AWS SDKs, the AWS CLI, or third-party S3 presigning tools. AWS-generated presigned URLs can expose the Telnyx API key stored in the Access Key ID field. To share temporary access to objects, use the [Telnyx presigned URL API](https://developers.telnyx.com/docs/cloud-storage/presigned-urls). Rotate your key if it has appeared in a shared URL.

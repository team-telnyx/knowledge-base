---
title: Telnyx Cloud Storage Quick Start Guide
summary: An introduction to five methods for using Telnyx Cloud Storage, including
  regional endpoints, AWS CLI/SDK configuration, Edge Function bindings, and key considerations
  for features like presigned URLs.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/quick-start
updated_at: 2026-12-15T16:40:43Z
---

# Telnyx Cloud Storage Quick Start Guide

An introduction to five methods for using Telnyx Cloud Storage, including regional endpoints, AWS CLI/SDK configuration, Edge Function bindings, and key considerations for features like presigned URLs.

### Getting Started

There are five primary ways to use Telnyx Cloud Storage:

1. Cloud Storage Binding - via a Telnyx Edge Function
2. AWS SDK (S3-compatible)
3. AWS CLI (v2 recommended)
4. S3-compatible third-party tools
5. Telnyx Mission Control Portal

### Available Regions

| Region           | Endpoint                        |
|------------------|---------------------------------|
| us-central-1     | us-central-1.telnyxcloudstorage.com |
| us-east-1        | us-east-1.telnyxcloudstorage.com    |
| us-west-1        | us-west-1.telnyxcloudstorage.com    |
| eu-central-1     | eu-central-1.telnyxcloudstorage.com |
| ap-southeast-1   | ap-southeast-1.telnyxcloudstorage.com |
| ca-central-1     | ca-central-1.telnyxcloudstorage.com |

Specify the region via the `--endpoint-url` flag in AWS CLI or equivalent SDK settings. See [API Endpoints & Organization](https://developers.telnyx.com/docs/cloud-storage/api-endpoints) for regional behavior. Note: Presigned URLs, public buckets, and SSL certificates are supported only in US, APAC, and CA regions (not EU). See [Compatibility Matrix](https://developers.telnyx.com/docs/cloud-storage/supported).

### Using the AWS CLI

Install [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

#### Configuration

```
aws configure --profile mytelnyxprofile
AWS Access Key ID [None]: YOUR_API_KEY
AWS Secret Access Key [None]: placeholder-not-a-real-key
Default region name [None]:
Default output format [None]: json
```

Validate:
```
aws configure list-profiles
```
Outputs `mytelnyxprofile`.

#### Operations

Create bucket:
```
aws s3api create-bucket --bucket <name> --profile mytelnyxprofile --endpoint-url https://us-east-1.telnyxcloudstorage.com
```
List buckets:
```
aws s3api list-buckets --profile mytelnyxprofile --endpoint-url https://us-east-1.telnyxcloudstorage.com
```
Upload object:
```
aws s3api put-object --key <key> --body <file> --bucket <name> --profile mytelnyxprofile --endpoint-url https://us-east-1.telnyxcloudstorage.com
```
List objects:
```
aws s3api list-objects-v2 --bucket <name> --profile mytelnyxprofile --endpoint-url https://us-east-1.telnyxcloudstorage.com
```

### AWS SDK Usage

Telnyx Cloud Storage is S3-compatible. Ready-to-run examples are available for [Node](https://developers.telnyx.com/docs/cloud-storage/sdk/node), [Python](https://developers.telnyx.com/docs/cloud-storage/sdk/python), [Java](https://developers.telnyx.com/docs/cloud-storage/sdk/java), [Go](https://developers.telnyx.com/docs/cloud-storage/sdk/golang), [Ruby](https://developers.telnyx.com/docs/cloud-storage/sdk/ruby), [PHP](https://developers.telnyx.com/docs/cloud-storage/sdk/php), [.NET](https://developers.telnyx.com/docs/cloud-storage/sdk/dotnet), and [Elixir](https://developers.telnyx.com/docs/cloud-storage/sdk/elixir).

### Edge Functions Binding

Bind an existing bucket to a [Telnyx Edge Function](https://developers.telnyx.com/docs/edge-compute/overview) to use a pre-authenticated `env` binding via `env.MY_BUCKET`. Avoid generating presigned URLs via AWS SDKs/CLI; use [Telnyx presigned URL API](https://developers.telnyx.com/docs/cloud-storage/presigned-urls) instead.

### Third-Party Tools

Use S3-compatible tools as described in [Telnyx Support Guides](https://support.telnyx.com/en/collections/3840515-telnyx-storage).

### References

- [API Endpoints & Organizations](https://developers.telnyx.com/docs/cloud-storage/api-endpoints)
- [Supported Methods](https://developers.telnyx.com/docs/cloud-storage/supported)
- [Presigned URLs Warning](https://developers.telnyx.com/docs/cloud-storage/presigned-urls)
- [Billing Info](https://developers.telnyx.com/docs/cloud-storage/billing)
- [Bucket Policies & ACLs](https://developers.telnyx.com/docs/cloud-storage/public-buckets)
- [AWS S3 CLI Commands](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/index.html)

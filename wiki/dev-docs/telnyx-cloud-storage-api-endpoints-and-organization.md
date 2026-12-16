---
title: Telnyx Cloud Storage API Endpoints and Organization
summary: 'Telnyx Cloud Storage provides two suites of APIs: an S3-compatible set for
  seamless migration from AWS S3 and a JSON companion API hosted on api.telnyx.com
  for additional functionalities like usage querying, presigned URLs, SSL management,
  and AWS data migration.'
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/api-endpoints
updated_at: 2026-12-15T16:38:39Z
---

# Telnyx Cloud Storage API Endpoints and Organization

Telnyx Cloud Storage provides two suites of APIs: an S3-compatible set for seamless migration from AWS S3 and a JSON companion API hosted on api.telnyx.com for additional functionalities like usage querying, presigned URLs, SSL management, and AWS data migration.

## API Suites Overview

Telnyx Cloud Storage offers two suites of Storage APIs:

- **S3 Compatible APIs** — compatible with AWS S3, enabling minimal changes to existing integrations for migration to Telnyx.
- **JSON Companion API** — an extension to the S3 API supporting additional functionalities.

## S3 Compatible APIs

The S3-compatible API suite uses regional endpoint URLs. The supported endpoints and regions are:

| Region | Endpoint URL | Location |
|--------|--------------|----------|
| us-central-1 | us-central-1.telnyxcloudstorage.com | United States |
| us-east-1 | us-east-1.telnyxcloudstorage.com | United States |
| us-west-1 | us-west-1.telnyxcloudstorage.com | United States |
| eu-central-1 | eu-central-1.telnyxcloudstorage.com | Europe |
| ap-southeast-1 | ap-southeast-1.telnyxcloudstorage.com | Australia |
| ca-central-1 | ca-central-1.telnyxcloudstorage.com | Canada |

`ListBuckets` and `GetBucketLocation` are global operations: any regional endpoint returns every bucket in your account regardless of the region it is homed in. All other API methods must be directed at the regional endpoint where the bucket is homed; otherwise, an error will be returned. It is advisable to query the bucket location first before forming the correct regional endpoint for subsequent operations.

For the full list of supported S3 APIs, see the Supported S3 APIs documentation.

## JSON Companion API

The JSON Companion API extends the S3 API and accommodates the following functionalities:

- [Querying usage](https://developers.telnyx.com/docs/cloud-storage/billing)
- [Create presigned URL](https://developers.telnyx.com/docs/cloud-storage/presigned-urls)
- [Manage SSL](https://developers.telnyx.com/docs/cloud-storage/ssl-certificates)
- [Migrating data from AWS S3](https://developers.telnyx.com/docs/cloud-storage/migrating-from-aws)

The API endpoint to use is `api.telnyx.com`.

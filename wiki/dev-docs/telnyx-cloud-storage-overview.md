---
title: Telnyx Cloud Storage Overview
summary: Telnyx Cloud Storage provides S3-compatible object storage for files, media,
  backups, and static assets, accessible via AWS S3 APIs or Telnyx Edge Functions.
  Supports regional buckets, presigned URLs, public/private access controls, and usage-based
  pricing with a monthly free tier.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/overview
updated_at: 2026-12-15T16:40:27Z
---

# Telnyx Cloud Storage Overview

Telnyx Cloud Storage provides S3-compatible object storage for files, media, backups, and static assets, accessible via AWS S3 APIs or Telnyx Edge Functions. Supports regional buckets, presigned URLs, public/private access controls, and usage-based pricing with a monthly free tier.

## Key Features

- **S3-Compatible Storage**: Use with AWS SDKs, AWS CLI, or third-party S3 clients for authenticated operations. Generate presigned URLs via the Telnyx API.
- **Regional Buckets**: Store data in `us-central-1`, `us-east-1`, `us-west-1`, `eu-central-1`, `ap-southeast-1`, or `ca-central-1`.
- **Edge Compute Integration**: Bind a bucket to a Telnyx Edge Function to read/write objects without embedding S3 keys.
- **Access Control**: Manage access with presigned URLs, public buckets, object lock, retention policies, SSE-C encryption, and lifecycle rules.
- **Pricing**: Pay for storage and requests with a monthly free tier allowance.

## Accessing Cloud Storage

- **From Edge Functions**: Direct, pre-authenticated access to bound buckets without S3 credentials.
- **External Clients**: Use AWS S3 tooling (SDKs, CLI, third-party tools) for authenticated operations.
- **Programming Languages**: Copy-paste examples for Node, Python, Java, Go, Ruby, PHP, .NET, and Elixir.

## Regions and Endpoints

Regional endpoints handle requests based on the bucket’s location. Refer to the [compatibility matrix](https://developers.telnyx.com/docs/cloud-storage/supported) for operation support by region.

## Before Going to Production

Review Telnyx-specific differences from AWS S3:
- [Compatibility matrix](https://developers.telnyx.com/docs/cloud-storage/supported)
- [Authentication](https://developers.telnyx.com/docs/cloud-storage/authentication)
- [Presigned URLs](https://developers.telnyx.com/docs/cloud-storage/presigned-urls)
- [Billing](https://developers.telnyx.com/docs/cloud-storage/billing)

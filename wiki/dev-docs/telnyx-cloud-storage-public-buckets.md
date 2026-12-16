---
title: Telnyx Cloud Storage Public Buckets
summary: Making a Telnyx Cloud Storage bucket public enables unauthenticated read
  access and requires Level 2 verification plus a programmatic bucket policy or ACL
  update.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/public-buckets
updated_at: 2026-12-15T16:40:26Z
---

# Telnyx Cloud Storage Public Buckets

Making a Telnyx Cloud Storage bucket public enables unauthenticated read access and requires Level 2 verification plus a programmatic bucket policy or ACL update.

## Overview

Public buckets in Telnyx Cloud Storage allow unauthenticated read access to objects stored within them. This capability is currently supported for buckets located in the US, APAC, and CA regions (ap-southeast-1, ca-central-1).

## Prerequisites

Because making a bucket public is a privileged action, you must first complete the following:

1. **Request and obtain Level 2 verification** through the Telnyx Portal at [verifications](https://portal.telnyx.com/#/account/my-account/verifications).

   Without Level 2 verification status, attempts to apply a public bucket policy or ACL will be rejected.

## Making a Bucket Public

Once verified, you can make a bucket public using one of the following methods:

### Using the CLI, API, or SDK

Apply a public-access policy or bucket ACL to the target bucket programmatically:

- **Bucket Policy**: Use the [Put Bucket Policy endpoint](https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-policy/index#put-bucket-policy) via the CLI, API, or SDK.
- **Bucket ACL**: Use the [Put Bucket ACL endpoint](https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-acl/index#put-bucket-acl) to grant public read access.

Both approaches require Level 2 verification to succeed.

## Regional Availability

Public buckets are supported in the following regions:

- US
- APAC
- CA (ca-central-1, ap-southeast-1)

For the most up-to-date information on supported regions and detailed API usage, refer to the [official Telnyx documentation](https://developers.telnyx.com/docs/cloud-storage/public-buckets).

---
title: Telnyx Cloud Storage Limits and Quotas
summary: Reference for the general API rate limits and specific storage quotas enforced
  by Telnyx Cloud Storage, including buckets-per-account, object and multi-part upload
  sizes, and per-bucket object counts.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/limits
updated_at: 2026-12-15T16:40:10Z
---

# Telnyx Cloud Storage Limits and Quotas

Reference for the general API rate limits and specific storage quotas enforced by Telnyx Cloud Storage, including buckets-per-account, object and multi-part upload sizes, and per-bucket object counts.

## General API Limits

Telnyx enforces the following general request-rate limits on Cloud Storage. These limits are subject to change, and higher throughput may be available by [contacting support](https://support.telnyx.com).

| Limit | Value |
|-------|-------|
| Requests per second per account | 500 |
| Requests per second per bucket | 200 |
| Concurrent PUT or COPY requests per object | 10 |

## Specific Storage Limits

The following per-object and per-account storage quotas apply:

- Maximum buckets per account: 100
- Maximum size of a single object upload via PUT: 5 GB
- Maximum size of a single part in a multi-part upload: 5 GB
- Minimum size of a single part in a multi-part upload: 5 MiB (except for the final part)
- Maximum number of parts in a multi-part upload: 10,000
- Maximum size of a completed multi-part upload: 5 TiB
- Maximum objects per bucket: 50 million

For the most exhaustive and up-to-date details, refer to the [official documentation](https://developers.telnyx.com/docs/cloud-storage/limits).

---
title: AWS S3 Compatibility
summary: Telnyx Cloud Storage provides AWS S3 compatibility, but only a subset of
  S3 APIs and parameters are supported. Unsupported API methods return an XML `NotImplemented`
  error response.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/aws-s3-compatibility
updated_at: 2026-12-15T16:39:45Z
---

# AWS S3 Compatibility

Telnyx Cloud Storage provides AWS S3 compatibility, but only a subset of S3 APIs and parameters are supported. Unsupported API methods return an XML `NotImplemented` error response.

## Unsupported S3 APIs

For methods not documented in the [S3 API support reference](https://developers.telnyx.com/docs/cloud-storage/supported), invoking them returns an S3-compatible, XML-formatted `NotImplemented` error response.

---
title: Telnyx Bucket Event Notifications
summary: Bucket event notifications deliver an HTTP webhook to a destination you control
  after a successful object upload in Telnyx Cloud Storage. Configure them via the
  S3-compatible bucket notification API (PutBucketNotificationConfiguration) using
  PUT and GET requests on the /{bucket}?notification endpoint.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/notifications
updated_at: 2026-12-15T16:40:20Z
---

# Telnyx Bucket Event Notifications

Bucket event notifications deliver an HTTP webhook to a destination you control after a successful object upload in Telnyx Cloud Storage. Configure them via the S3-compatible bucket notification API (PutBucketNotificationConfiguration) using PUT and GET requests on the /{bucket}?notification endpoint.

## Overview

Bucket event notifications send an HTTP webhook to a destination you control after a successful object upload. They are configured through the S3-compatible bucket notification API and are currently verified in the US region.\n\n## Supported Events

| Event | Trigger |\n| --- | --- |\n| `s3:ObjectCreated:Put` | Successful single-object PUT |\n| `s3:ObjectCreated:CompleteMultipartUpload` | Successful multipart completion |\n| `s3:ObjectCreated:*` | Both of the above |\n\nObject deletion events are not supported. Notifications target an HTTP or HTTPS webhook URL, not SNS or SQS.\n\n## Configure a Webhook

Send `PUT /{bucket}?notification` to your Telnyx Cloud Storage endpoint with S3 authentication. This is the S3-compatible `PutBucketNotificationConfiguration` operation.\n\n```xml\n<NotificationConfiguration>\n  <CloudFunctionConfiguration>\n    <Id>upload-webhook</Id>\n    <CloudFunction>https://example.com/storage-webhook</CloudFunction>\n    <Event>s3:ObjectCreated:Put</Event>\n    <Event>s3:ObjectCreated:CompleteMultipartUpload</Event>\n  </CloudFunctionConfiguration>\n</NotificationConfiguration>\n```\n\n`GET /{bucket}?notification` retrieves the configuration. XML is the default; PUT also accepts `Content-Type: application/json` and GET supports `Accept: application/json`. A supplied configuration `Id` is preserved; if omitted, the service generates one.\n\nTo disable notifications, PUT an empty `<NotificationConfiguration/>`.\n\n## Delivery
\nAfter a successful upload matching the configuration, Cloud Storage asynchronously sends an HTTP `POST` with an S3-style JSON `Records` payload. Records include event name, timestamp, region, bucket name, object key, and available object metadata. The `eventSource` is `telnyx:s3`.\n\nThe upload does not wait for webhook delivery. HTTP 5xx responses are retried (up to five attempts, with backoff); HTTP 4xx responses are not. Make webhook handlers idempotent, and do not assume a successful upload guarantees webhook delivery.\n\n## Limitations
\n- Only object-created events are supported; there are no key prefix/suffix filters.\n- Webhook deliveries are not signed, and no delivery-status or dead-letter-queue API is provided.\n- Loopback, private, link-local, and unspecified destination IPs are blocked.\n\nSee the [S3 compatibility matrix](https://developers.telnyx.com/docs/cloud-storage/supported).

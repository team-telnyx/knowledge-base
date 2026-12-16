---
title: Multipart Upload for Large Objects to Telnyx Cloud Storage
summary: Guide for uploading large files to Telnyx Cloud Storage using multipart upload
  via AWS CLI or the AWS API/SDK, covering initiation, chunked upload, and finalization
  steps.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/multipart-upload
updated_at: 2026-12-15T16:40:16Z
---

# Multipart Upload for Large Objects to Telnyx Cloud Storage

Guide for uploading large files to Telnyx Cloud Storage using multipart upload via AWS CLI or the AWS API/SDK, covering initiation, chunked upload, and finalization steps.

## Overview
Large objects should be uploaded to your bucket via multipart upload to improve reliability and throughput.

## Using AWS CLI

Assuming you have the [AWS CLI set up](https://developers.telnyx.com/docs/cloud-storage/quick-start#use-the-aws-cli):

```
aws s3 cp ~/Projects/s3-test/testdata/10Gfile s3://target-bucket/10Gfile --profile mytelnyxprofile --endpoint-url https://us-west-1.telnyxcloudstorage.com
```

Parameters:
* `~/Projects/s3-test/testdata/10Gfile` — local file path of the raw bytes
* `s3://target-bucket/10Gfile` — destination bucket name and object key
* `--profile` — AWS profile configured with Telnyx credentials
* `--endpoint-url` — Telnyx Cloud Storage endpoint

Throughput varies by environment, from 20 MiB/s (home network) to 100+ MiB/s (data center).

## Using AWS API/SDK

The general procedure is:

1. Initiate the upload session with [CreateMultipartUpload](https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/create-multipart-upload/index#create-multipart-upload).
2. Stream each chunk with [UploadPart](https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/upload-part/index#upload-part).
3. Finalize the transfer by calling [CompleteMultipartUpload](https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/complete-multipart-upload/index#complete-multipart-upload).

See the [Multipart Operations API reference](https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations) for detailed request/response schemas and additional operations.

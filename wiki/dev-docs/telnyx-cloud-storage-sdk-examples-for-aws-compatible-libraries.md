---
title: Telnyx Cloud Storage SDK Examples for AWS-Compatible Libraries
summary: Reference implementations for using AWS SDKs across eight languages to interact
  with Telnyx Cloud Storage, covering bucket creation, object upload, listing, downloading,
  and presigned URLs.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/dotnet
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/elixir
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/golang
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/java
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/node
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/php
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/python
- url: https://developers.telnyx.com/docs/cloud-storage/sdk/ruby
updated_at: 2026-12-15T16:40:44Z
---

# Telnyx Cloud Storage SDK Examples for AWS-Compatible Libraries

Reference implementations for using AWS SDKs across eight languages to interact with Telnyx Cloud Storage, covering bucket creation, object upload, listing, downloading, and presigned URLs.

## Overview

Telnyx Cloud Storage can be accessed using AWS-compatible SDKs by configuring the client to point to the Telnyx endpoint. Each SDK requires setting credentials with the Telnyx API key and a placeholder secret key, since Telnyx does not use a separate secret. The endpoint follows the format `https://<region>.telnyxcloudstorage.com`.

Presigned URLs are generated through Telnyx’s REST API at `https://api.telnyx.com/v2/storage/buckets/<bucket>/<object>/presigned_url` with a `ttl` parameter and bearer token authorization, rather than via the S3 client directly.

## .NET (C#)

Set `UseChunkEncoding = false` on upload requests. Configure `AmazonS3Client` with `ServiceURL`, `ForcePathStyle`, and `SignatureVersion = "4"`. Use `BasicAWSCredentials(apiKey, "placeholder-not-a-real-key")`. Upload objects with `PutObjectAsync`, list with `ListObjectsAsync`, and create buckets with `PutBucketAsync`.

## Elixir

Add `{:aws, "~> 1.0.0"}` and `{:hackney, "~> 1.18"}` to `mix.exs`. Use `AWS.Client.create/4` with the API key and a blank secret. Generate endpoints dynamically with `AWS.Client.put_endpoint/2`. Use `AWS.S3.create_bucket`, `put_object`, `list_objects`, and `get_object`. For presigned URLs, add `{:req, "~> 0.5"}` and `{:jason, "~> 1.4"}`, then POST to the presigned URL endpoint.

## Go

Use `aws-sdk-go-v2`. Configure credentials with `aws.CredentialsProviderFunc` returning the Telnyx API key and placeholder secret. Set `config.WithS3UseARNRegion(true)`, `DisableExpressAuth`, and `DisableMultiRegionAccessPoints`. Use `s3.NewFromConfig` and standard S3 operations (`CreateBucket`, `PutObject`, `ListObjectsV2`, `GetObject`). Presigned URLs are created via HTTP POST to the REST endpoint, and downloaded via `http.Get`.

## Java (v2)

Add the `software.amazon.awssdk:s3` dependency (version 2.x). To avoid checksum errors on SDK 2.30+, set `requestChecksumCalculation` and `responseChecksumValidation` to `WHEN_REQUIRED` in the `S3Client.builder()`. Use `AwsBasicCredentials.create(apiKey, "placeholder-not-a-real-key")`. For presigned URLs, include `okhttp` and `gson` dependencies and POST to the REST endpoint.

## Node.js (v3)

Use `@aws-sdk/client-s3`. Create `S3Client` with `endpoint`, `region`, `credentials` (`accessKeyId`, `secretAccessKey`), `forcePathStyle: true`, and all checksum options set to `WHEN_REQUIRED`. If using older SDK versions, enforce `WHEN_REQUIRED` settings; newer versions (recent v3) work by default. Use `axios` for presigned URL requests.

## PHP

Use `Aws\S3\S3Client` with `endpoint`, `region`, `version`, and `credentials` keys. Enable `use_path_style_endpoint`. Use `createBucket`, `putObject`, `listObjects`, and `getObject`. Presigned URLs are created via `curl` POST requests with JSON-encoded `ttl`.

## Python (boto3)

Use `botocore.config.Config` with `request_checksum_calculation` and `response_checksum_validation` set to `when_required` if encountering checksum errors. Recent boto3 versions (1.36+) work with defaults. Create `boto3.client("s3", endpoint_url=..., config=config)`. Use `requests` for presigned URL operations.

## Ruby

Use `Aws::S3::Resource` with `region`, `endpoint`, `access_key_id`, and `secret_access_key`. Supports full lifecycle operations including object deletion and bucket cleanup. Presigned URLs are generated via `Net::HTTP.post` and used for both upload and download operations.

## Common Patterns

- **Credentials**: All SDKs use `AwsBasicCredentials.create(telnyx_api_key, "placeholder-not-a-real-key")`, where the secret value is ignored by Telnyx.
- **Endpoint**: Configured per SDK as `https://<region>.telnyxcloudstorage.com`.
- **Presigned URLs**: Generated via POST to `https://api.telnyx.com/v2/storage/buckets/<bucket>/<object>/presigned_url` with `{"ttl": <seconds>}` and `Authorization: Bearer <api_key>`. Response contains `data.presigned_url`.

Find detailed examples and source configurations in the [official Telnyx documentation](https://developers.telnyx.com/docs/cloud-storage/sdk).

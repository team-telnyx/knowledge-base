---
title: Telnyx Cloud Storage API Reference
summary: A consolidated reference for Telnyx Cloud Storage bucket and multipart upload
  operations, including authentication requirements and supported parameters for S3-compatible
  requests.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/head-bucket
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/list-bucket
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-acl
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-cors
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-life-cycle-configuration
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-notification-configuration
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-policy
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-tagging
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-versioning
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/abort-multipart-upload
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/complete-multipart-upload
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/create-multipart-upload
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/list-multipart-uploads
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/list-parts
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/multipart-operations/upload-part
updated_at: 2026-12-15T16:40:39Z
---

# Telnyx Cloud Storage API Reference

A consolidated reference for Telnyx Cloud Storage bucket and multipart upload operations, including authentication requirements and supported parameters for S3-compatible requests.

## Overview
Telnyx Cloud Storage provides an S3-compatible API for managing buckets and objects. All requests are directed to the endpoint `[region].telnyxcloudstorage.com` and must be signed using AWS Signature Version 4 with your Telnyx API Key as the credential. The service supports standard S3 operations for bucket configuration, access control, lifecycle management, and multipart uploads.

## Bucket Operations

### List Buckets
Use `GET /` to retrieve a list of all buckets in the account. The response includes the owner information and a list of buckets with their names and creation dates.
*   **Source:** [AWS ListBuckets](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListBuckets.html)

### Head Bucket
Use `HEAD /{bucket-name}` to retrieve metadata about a specific bucket without returning the bucket contents. The response headers include storage usage metrics such as `x-rgw-bytes-used` and `x-rgw-object-count`.
*   **Source:** [AWS HeadBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadBucket.html)

### Access Control (ACL)
Update bucket permissions using `PUT /{bucket-name}?acl`. This operation requires account verification (KYC). Supported `x-amz-acl` header values are:
*   `private`
*   `public-read`
*   **Source:** [AWS PutBucketAcl](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketAcl.html)

### Bucket Policy
Apply a JSON-based policy to a bucket using `PUT /{bucket-name}?policy`. This operation also requires account verification. Policies can allow public read access (`s3:GetObject`) for specific resources.
*   **Source:** [AWS PutBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketPolicy.html)

### CORS Configuration
Configure Cross-Origin Resource Sharing (CORS) rules via `PUT /{bucket-name}?cors`. The request body is a JSON file defining `CORSRules` with allowed origins, methods, and headers. This can be applied via the AWS CLI using `aws s3api put-bucket-cors`.

### Lifecycle Configuration
Define rules for object expiration and multipart upload cleanup using `PUT /{bucket-name}?lifecycle`. The XML body supports elements like `ID`, `Status`, `Prefix`, `Expiration`, and `AbortIncompleteMultipartUpload`. For versioned buckets, use `NoncurrentVersionExpiration` to manage older versions.
*   **Source:** [AWS PutBucketLifecycleConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketLifecycleConfiguration.html)

### Notification Configuration
Configure webhooks for object creation events using `PUT /{bucket-name}?notification`. This feature is available in the US region only. The XML body defines `CloudFunctionConfiguration` with a webhook URL (`CloudFunction`) and supported events (`s3:ObjectCreated:Put`, `s3:ObjectCreated:CompleteMultipartUpload`, `s3:ObjectCreated:*`). SNS and SQS destinations are not supported.

### Tagging
Assign key-value pairs to a bucket using `PUT /{bucket-name}?tagging`. The XML body contains a `TagSet` with `Key` and `Value` elements for each tag.
*   **Source:** [AWS PutBucketTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketTagging.html)

### Versioning
Enable or disable versioning for a bucket using `PUT /{bucket-name}?versioning`. The XML body requires a `VersioningConfiguration` with a `Status` element set to `Enabled` or `Suspended`.
*   **Source:** [AWS PutBucketVersioning](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketVersioning.html)

## Multipart Upload Operations

### Create Multipart Upload
Initiate a multipart upload session using `POST /{bucket-name}/{key}?uploads`. Supported headers include `x-amz-acl` (`private`, `public-read`) and `x-amz-storage-class` (`STANDARD`). The response returns an `UploadId` required for subsequent operations.
*   **Source:** [AWS CreateMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateMultipartUpload.html)

### Upload Part
Upload individual parts using `PUT /{bucket-name}/{key}?partNumber={n}&uploadId={id}`. The part content is sent in the request body. Each part must be at least 5 MB (except the last part).
*   **Source:** [AWS UploadPart](https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html)

### List Parts
Retrieve details of uploaded parts for a specific upload using `GET /{bucket-name}/{key}?uploadId={id}`. Supported parameters include `max-parts` and `part-number-marker`. The response lists parts with their `PartNumber`, `ETag`, and `Size`.
*   **Source:** [AWS ListParts](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListParts.html)

### Complete Multipart Upload
Finalize the upload by sending `POST /{bucket-name}/{key}?uploadId={id}`. The XML body contains a list of `Part` elements with their `PartNumber` and `ETag`. On success, the object is created in the bucket.
*   **Source:** [AWS CompleteMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html)

### Abort Multipart Upload
Cancel an in-progress multipart upload using `DELETE /{bucket-name}/{key}?uploadId={id}`. This removes all uploaded parts for the specified upload ID.
*   **Source:** [AWS AbortMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_AbortMultipartUpload.html)

### List Multipart Uploads
List all in-progress multipart uploads in a bucket using `GET /{bucket-name}?uploads`. Supported parameters include `prefix`, `delimiter`, `key-marker`, `max-uploads`, and `upload-id-marker`. The response provides details for each active upload, including the `UploadId` and initiation time.
*   **Source:** [AWS ListMultipartUploads](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListMultipartUploads.html)

## Authentication & Limits
All API requests must be signed with AWS Signature Version 4. The credential format is `YOUR_TELNYX_API_KEY/YYYYMMDD/region/execute-api/aws4_request`. Note that certain operations like updating ACLs and policies require verified (KYC) accounts. Refer to the [Telnyx Portal](https://portal.telnyx.com/#/app/account/verifications) for verification.

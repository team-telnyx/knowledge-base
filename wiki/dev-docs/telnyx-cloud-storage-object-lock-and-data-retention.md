---
title: Telnyx Cloud Storage Object Lock and Data Retention
summary: Telnyx Cloud Storage supports S3-compatible object lock and retention policies
  for buckets in the US, APAC, and CA (ap-southeast-1, ca-central-1) regions. Object
  lock must be enabled at bucket creation time and automatically enables versioning,
  allowing you to protect objects with retention rules that prevent deletion until
  a specified date.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/lock-and-retention
updated_at: 2026-12-15T16:40:17Z
---

# Telnyx Cloud Storage Object Lock and Data Retention

Telnyx Cloud Storage supports S3-compatible object lock and retention policies for buckets in the US, APAC, and CA (ap-southeast-1, ca-central-1) regions. Object lock must be enabled at bucket creation time and automatically enables versioning, allowing you to protect objects with retention rules that prevent deletion until a specified date.

## Regional Availability

Object lock and retention is currently supported for buckets located in the US, APAC, and CA regions (specifically `ap-southeast-1` and `ca-central-1`).

## Enabling Object Lock at Bucket Creation

Object lock **MUST** be enabled when the bucket is created. It cannot be enabled on an existing bucket.

Use the `aws s3api create-bucket` command with the `--object-lock-enabled-for-bucket` flag:

```bash
aws s3api create-bucket --bucket test-lock-v4 --object-lock-enabled-for-bucket --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

### Verifying Object Lock Configuration

Confirm that object lock is enabled on the bucket:

```bash
aws s3api get-object-lock-configuration --bucket test-lock-v4 --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

Expected response:

```json
{
    "ObjectLockConfiguration": {
        "ObjectLockEnabled": "Enabled"
    }
}
```

### Automatic Versioning

Enabling object lock automatically enables bucket versioning. You can verify this:

```bash
aws s3api get-bucket-versioning --bucket test-lock-v4 --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

Expected response:

```json
{
    "Status": "Enabled",
    "MFADelete": "Disabled"
}
```

## Uploading an Object

Upload an object to the locked bucket using the standard `put-object` API:

```bash
aws s3api put-object --key my-object --body ~/Downloads/random-bytes --bucket test-lock-v4 --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

Expected response:

```json
{
    "ETag": "\"21074fc6c4a7aaee18b61bb235a9d372\"",
    "VersionId": "Z.gwUKVtPQx9bqbfD4VTxv3SraZdUlF"
}
```

## Setting Object Retention Policy

Apply a retention policy to an uploaded object. Telnyx supports the S3-compatible `GOVERNANCE` mode, which prevents deletion by non-privileged users while allowing deletion by users with bypass permissions.

```bash
aws s3api put-object-retention --bucket test-lock-v4 --key my-object --retention '{ "Mode": "GOVERNANCE", "RetainUntilDate": "2024-11-20T00:00:00" }' --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

### Verifying Retention Settings

Confirm the retention policy is correctly applied:

```bash
aws s3api get-object-retention --bucket test-lock-v4 --key my-object --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

Expected response:

```json
{
    "Retention": {
        "Mode": "GOVERNANCE",
        "RetainUntilDate": "2024-11-20T00:00:00+00:00"
    }
}
```

## Attempting Deletion of a Locked Object

Deleting an object protected by an active retention policy results in an access denied error:

```bash
aws s3api delete-object --bucket test-lock-v4 --key my-object --version-id "Z.gwUKVtPQx9bqbfD4VTxv3SraZdUlF" --profile "*.telnyxcloudstorage.com" --endpoint-url https://us-central-1.telnyxcloudstorage.com
```

Expected error:

```
An error occurred (AccessDenied) when calling the DeleteObject operation: forbidden by object lock
```

## References

- [Telnyx Cloud Storage Documentation](https://developers.telnyx.com/docs/cloud-storage/lock-and-retention)
- For additional API details, consult the [S3 API Reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Operations.html).

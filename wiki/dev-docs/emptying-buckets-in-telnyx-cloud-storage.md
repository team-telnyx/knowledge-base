---
title: Emptying Buckets in Telnyx Cloud Storage
summary: When a bucket contains more than 1000 objects, emptying it synchronously
  becomes cumbersome. The recommended approach is to use lifecycle rules that asynchronously
  delete objects and their versions from the target bucket.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/emptying-bucket
updated_at: 2026-12-15T16:40:05Z
---

# Emptying Buckets in Telnyx Cloud Storage

When a bucket contains more than 1000 objects, emptying it synchronously becomes cumbersome. The recommended approach is to use lifecycle rules that asynchronously delete objects and their versions from the target bucket.

## Why Lifecycle Rules

For buckets with more than 1000 objects, synchronous deletion is inefficient. Lifecycle rules provide an asynchronous mechanism to clear the bucket automatically.

## Sample Lifecycle Rule

Create a file named `lifecycle.json` with the following content:

```json
{
    "Rules": [
        {
            "ID": "delete_all_versions_and_delete_markers",
            "Status": "Enabled",
            "Filter": {
                "Prefix": ""
            },
            "NoncurrentVersionExpiration": {
                "NoncurrentDays": 1
            },
            "AbortIncompleteMultipartUpload": {
                "DaysAfterInitiation": 1
            },
            "Expiration": {
                "Days": 1
            }
        }
    ]
}
```

## Applying the Rule

Apply the lifecycle configuration to your bucket using the AWS CLI:

```bash
aws s3api put-bucket-lifecycle-configuration --bucket mybucketname --lifecycle-configuration file://lifecycle.json --profile mytelnyxprofile --endpoint-url https://us-west-1.telnyxcloudstorage.com
```

## Verifying the Configuration

Confirm the lifecycle rule has been applied:

```bash
aws s3api get-bucket-lifecycle-configuration --bucket mybucketname --profile mytelnyxprofile --endpoint-url https://us-west-1.telnyxcloudstorage.com
```

## Checking Bucket Status

After 24 hours, check the bucket to confirm it is being cleared.

## Reference

For additional details, refer to the [source documentation](https://developers.telnyx.com/docs/cloud-storage/emptying-bucket).

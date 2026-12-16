---
title: Telnyx Cloud Storage Bucket Operations API Reference
summary: Reference for S3-compatible bucket operations in Telnyx Cloud Storage, covering
  bucket creation and deletion, access control lists, CORS, lifecycle policies, bucket
  policies, tagging, location, versioning, and event notifications.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/create-bucket
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/delete-bucket
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/delete-bucket-cors
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/delete-bucket-lifecycle
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/delete-bucket-policy
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/delete-bucket-tagging
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-acl
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-cors
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-lifecycle-configuration
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-location
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-notification-configuration
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-policy
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-policy-status
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-tagging
- url: https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/get-bucket-versioning
updated_at: 2026-12-15T16:39:34Z
---

# Telnyx Cloud Storage Bucket Operations API Reference

Reference for S3-compatible bucket operations in Telnyx Cloud Storage, covering bucket creation and deletion, access control lists, CORS, lifecycle policies, bucket policies, tagging, location, versioning, and event notifications.

## Creating and Deleting Buckets

### CreateBucket

Creates a new bucket via `PUT /{bucket_name}` on the regional endpoint `[region].telnyxcloudstorage.com`.

**Supported headers:** `x-amz-acl` (`private`, `public-read`)

**Supported XML element:** `LocationConstraint`

**Request example:**
```
PUT /mybucket HTTP/1.1
Host: [region].telnyxcloudstorage.com
Accept: text/xml
x-amz-acl: private
Content-Type: application/xml
X-Amz-Date: 20230927T152207Z
Authorization: AWS4-HMAC-SHA256 Credential=YOUR_TELNYX_API_KEY/20230927/test/execute-api/aws4_request, SignedHeaders=accept;content-length;content-type;host;x-amz-acl;x-amz-content-sha256;x-amz-date, Signature=...
X-Amz-Content-Sha256: ...
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<CreateBucketConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <LocationConstraint>us-east-1</LocationConstraint>
</CreateBucketConfiguration>
```

The bucket's location is inherited from the regional endpoint to which the request is sent. If `LocationConstraint` is specified, its value must match the endpoint region; otherwise an `InvalidLocationConstraint` error is returned.

**Bucket naming rules:** Names must be unique, 3–63 characters, lowercase letters/numbers/hyphens only, must start with a letter or number, and cannot be formatted as an IP address. Violations return `InvalidBucketName`. See [AWS CreateBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateBucket.html) for full details.

### DeleteBucket

Removes a bucket via `DELETE /{bucket_name}`. The bucket must be empty.

**Request example:**
```bash
curl --location --request DELETE 'https://[region].telnyxcloudstorage.com/[bucket_name]' \
--header 'X-Amz-Date: 20230927T175031Z' \
--header 'Authorization: AWS4-HMAC-SHA256 Credential=YOUR_TELNYX_API_KEY/20230927/test/execute-api/aws4_request, SignedHeaders=host;x-amz-date, Signature=...'
```

## Bucket Access Control (ACL)

### GetBucketAcl

`GET /{bucket}?acl` returns the access control policy for a bucket.

**Response example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Owner>
        <ID>27784a49-1f14-4209-a58d-27fe905efe58</ID>
        <DisplayName>27784a49-...</DisplayName>
    </Owner>
    <AccessControlList>
        <Grant>
            <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
                <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI>
            </Grantee>
            <Permission>READ</Permission>
        </Grant>
        <Grant>
            <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
                <ID>27784a49-...</ID>
                <DisplayName>27784a49-...</DisplayName>
            </Grantee>
            <Permission>FULL_CONTROL</Permission>
        </Grant>
    </AccessControlList>
</AccessControlPolicy>
```
See [AWS GetBucketAcl](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketAcl.html).

## Bucket CORS Configuration

### DeleteBucketCors

Removes the CORS configuration: `DELETE /{bucket}?cors`

```bash
aws s3api delete-bucket-cors --bucket my-bucket --endpoint-url https://us-east-1.telnyxcloudstorage.com
```

### GetBucketCors

`GET /{bucket}?cors` returns `CORSRules` with `AllowedHeaders`, `AllowedMethods`, and `AllowedOrigins`.

```json
{
    "CORSRules": [
        {
            "AllowedHeaders": ["*"],
            "AllowedMethods": ["PUT", "DELETE", "POST"],
            "AllowedOrigins": ["http://www.example.com"]
        }
    ]
}
```

## Bucket Lifecycle Configuration

### DeleteBucketLifecycle

`DELETE /{bucket}?lifecycle` — removes the lifecycle configuration.

**Request example:**
```
DELETE /versionedbucket?lifecycle=null HTTP/1.1
Host: [region].telnyxcloudstorage.com
Accept: text/xml
X-Amz-Date: 20230927T173847Z
Authorization: AWS4-HMAC-SHA256 ...
```

### GetBucketLifecycleConfiguration

`GET /{bucket}?lifecycle` returns `LifecycleConfiguration` rules with `ID`, `Filter`, `Status`, and expiration settings.

**Response example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Rule>
        <ID>DeleteAfterBecomingNonCurrent</ID>
        <Filter><Prefix>logs/</Prefix></Filter>
        <Status>Enabled</Status>
        <NoncurrentVersionExpiration><NoncurrentDays>100</NoncurrentDays></NoncurrentVersionExpiration>
    </Rule>
</LifecycleConfiguration>
```
See [AWS GetBucketLifecycleConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketLifecycleConfiguration.html).

## Bucket Policy

### DeleteBucketPolicy

`DELETE /{bucket}?policy` — removes the bucket's access policy.

```bash
aws s3api delete-bucket-policy --bucket pubreadbuc
```

### GetBucketPolicy

`GET /{bucket}?policy` returns the bucket's policy document as a JSON string.

```json
{
    "Policy": "{ \"Version\": \"2012-10-17\", \"Statement\": [ ... ] }"
}
```
See [AWS GetBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketPolicy.html).

### GetBucketPolicyStatus

`GET /{bucket}?policyStatus` returns whether the bucket is publicly accessible.

```json
{
    "PolicyStatus": {
        "IsPublic": true
    }
}
```
See [AWS GetBucketPolicyStatus](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketPolicyStatus.html).

## Bucket Tagging

### DeleteBucketTagging

`DELETE /{bucket}?tagging` — removes all tags from a bucket.

**Request example:**
```
DELETE /versionedbucket?tagging=null HTTP/1.1
Host: [region].telnyxcloudstorage.com
```

### GetBucketTagging

`GET /{bucket}?tagging` returns `Tagging` with a `TagSet` of key-value pairs.

**Response example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Tagging xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <TagSet>
        <Tag><Key>dimention_1</Key><Value>value_1</Value></Tag>
        <Tag><Key>dimention_2</Key><Value>value_2</Value></Tag>
    </TagSet>
</Tagging>
```
See [AWS GetBucketTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketTagging.html).

## Bucket Location and Versioning

### GetBucketLocation

`GET /{bucket}?location` returns the bucket's region.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">us-east-1</LocationConstraint>
```

### GetBucketVersioning

`GET /{bucket}?versioning` returns the bucket's versioning configuration.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Status>Enabled</Status>
    <MfaDelete>Disabled</MfaDelete>
</VersioningConfiguration>
```
See [AWS GetBucketVersioning](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketVersioning.html).

## Bucket Notifications

### GetBucketNotificationConfiguration

Returns the current notification configuration for a bucket. **Available in the US region only.**

`GET /{bucket}?notification` with header `Host: us-central-1.telnyxcloudstorage.com`.

The response defaults to XML; send `Accept: application/json` for JSON.

**Response example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<NotificationConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <CloudFunctionConfiguration>
    <Id>upload-webhook</Id>
    <CloudFunction>https://example.com/storage-webhook</CloudFunction>
    <Event>s3:ObjectCreated:Put</Event>
  </CloudFunctionConfiguration>
</NotificationConfiguration>
```

A bucket without a notification configuration returns an empty `NotificationConfiguration`. For event types, configuration examples, and delivery behavior, see [Bucket Event Notifications](https://developers.telnyx.com/docs/cloud-storage/notifications).

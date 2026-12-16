---
title: Telnyx Cloud Storage API Regional Compatibility
summary: A reference of which Telnyx Cloud Storage API operations are supported across
  the US, EU, APAC, and CA regions, organised by four recurring support patterns.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/supported
updated_at: 2026-12-15T16:41:11Z
---

# Telnyx Cloud Storage API Regional Compatibility

A reference of which Telnyx Cloud Storage API operations are supported across the US, EU, APAC, and CA regions, organised by four recurring support patterns.

## Region Support Overview

Telnyx Cloud Storage supports four regions: **US**, **EU**, **APAC**, and **CA**. API operations mostly fall into one of four support patterns, summarised below. The exhaustive per-operation breakdown is available in the [source documentation](https://developers.telnyx.com/docs/cloud-storage/supported).

## Universally Supported (All Regions)

Available in every region (US, EU, APAC, CA):

- **Bucket**: CreateBucket, DeleteBucket, HeadBucket, ListBuckets
- **BucketLocation**: GetBucketLocation
- **Object**: DeleteObject, DeleteObjects, GetObject, HeadObject, ListObjects, ListObjectsV2, PutObject

## US, APAC, and CA Only (Not EU)

Supported in US, APAC, and CA, but not in the EU:

- **BucketAcl**: Get, Put
- **BucketCors**: Delete, Get, Put
- **BucketLifecycle**: Delete
- **BucketLifecycleConfiguration**: Get, Put
- **BucketNotification**: (see US-only below)
- **BucketPolicy**: Delete, Get, Put
- **BucketPolicyStatus**: Get
- **BucketTagging**: Delete, Get, Put
- **BucketVersioning**: Get, Put
- **ObjectAcl**: Get, Put
- **ObjectLockConfiguration**: Get
- **ObjectRetention**: Get, Put
- **ObjectTagging**: Delete, Get, Put
- **Object**: ListObjectVersions
- **Multipart**: AbortMultipartUpload, CompleteMultipartUpload, CreateMultipartUpload, ListMultipartUploads, ListParts, UploadPart

## US Only (Not EU, APAC, or CA)

Supported solely in the US:

- **BucketNotification**: Get, Put
- **BucketNotificationConfiguration**: Get, Put

## Not Supported in Any Region

Unavailable in all regions:

- **BucketAccelerateConfiguration**: Get, Put
- **BucketAnalyticsConfiguration**: Delete, Get, Put
- **BucketAnalyticsConfigurations**: List
- **BucketEncryption**: Delete, Get, Put
- **BucketIntelligentTieringConfiguration**: Delete, Get, Put
- **BucketIntelligentTieringConfigurations**: List
- **BucketInventoryConfiguration**: Delete, Get, Put
- **BucketInventoryConfigurations**: List
- **BucketLifecycle**: Get, Put
- **BucketLogging**: Get, Put
- **BucketMetricsConfiguration**: Delete, Get, Put
- **BucketMetricsConfigurations**: List
- **BucketOwnershipControls**: Delete, Get, Put
- **BucketReplication**: Delete, Get, Put
- **BucketRequestPayment**: Get, Put
- **BucketWebsite**: Delete, Get, Put
- **PublicAccessBlock**: Delete, Get, Put
- **Object**: CopyObject, RestoreObject, WriteGetObjectResponse
- **ObjectAttributes**: Get
- **ObjectContent**: SelectObjectContent
- **ObjectLegalHold**: Get, Put
- **ObjectLockConfiguration**: Put
- **ObjectTorrent**: Get
- **Multipart**: UploadPartCopy

## Notes

- EU region support is the most restricted; most bucket configuration and object metadata APIs that work in US/APAC/CA are unavailable in the EU.
- US-only APIs are limited to bucket notification operations.
- Reference the [source documentation](https://developers.telnyx.com/docs/cloud-storage/supported) for the complete, exhaustive compatibility matrix.

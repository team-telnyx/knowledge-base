---
title: Migrating Data from AWS S3 to Telnyx Storage
summary: The Telnyx migration API transfers AWS S3 data to Telnyx Storage buckets
  without AWS egress charges by using co-located migration engines and AWS Direct
  Connect within the same region.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/migrating-from-aws
updated_at: 2026-12-15T16:40:23Z
---

# Migrating Data from AWS S3 to Telnyx Storage

The Telnyx migration API transfers AWS S3 data to Telnyx Storage buckets without AWS egress charges by using co-located migration engines and AWS Direct Connect within the same region.

## Migration API Overview

The [migration API](https://developers.telnyx.com/docs/api-reference/data-migration/create-a-migration) moves all data from a source AWS S3 bucket to a destination Telnyx Storage bucket without the user incurring data egress charges from AWS. This is supported for buckets located in the US, APAC, and CA (ap-southeast-1, ca-central-1).

## Feature

The owner of the AWS account does not get charged by AWS for data transfer to Telnyx when this API is employed.

## Cost Minimization

There are three components in the data pipeline:

1. User’s AWS S3 bucket in AWS Region X.
2. Telnyx’s migration engine in the same AWS Region X.
3. Telnyx’s direct connects with AWS used to transfer the data.

Costs are minimized through the following AWS billing practices:

- Intra-region data transfer between S3 and EC2, within the same account or across different accounts, is free.
- Data Transfer Out (DTO) over AWS Direct Connect within the same geopolitical region is heavily discounted compared to DTO over the internet.

Depending on the region of the source AWS S3 bucket, the API selects co-located migration engines to leverage these billing advantages.

![Intra-region-Data-Transfer-1](/assets/images/cloudstorage-migration-api-1.png "Cloudstorage Migration API 1")

![Intra-region-Data-Transfer-2](/assets/images/cloudstorage-migration-api-2.png "Cloudstorage Migration API 2")

![Intra-region-Data-Transfer-3](/assets/images/cloudstorage-migration-api-3.png "Cloudstorage Migration API 3")

![Intra-region-Data-Transfer-4](/assets/images/cloudstorage-migration-api-4.png "Cloudstorage Migration API 4")

![Intra-region-Data-Transfer-5](/assets/images/cloudstorage-migration-api-5.png "Cloudstorage Migration API 5")

![Intra-region-Data-Transfer-6](/assets/images/cloudstorage-migration-api-6.png "Cloudstorage Migration API 6")

*Sources: [AWS S3 Pricing](https://aws.amazon.com/s3/pricing/), [AWS S3 FAQ](https://aws.amazon.com/s3/faqs/), [AWS Direct Connect](https://aws.amazon.com/directconnect/pricing/)*

## AWS S3 vs Telnyx Storage Costs

The API is currently offered free of charge. In the future, minimum storage duration may be required to offset costs Telnyx incurs with AWS for DTO over Direct Connect.

## API Concepts and Procedure

### Coverage

To check supported AWS S3 regions:

```bash
curl --location 'https://api.telnyx.com/v2/storage/migration_source_coverage' \
--header 'Authorization: Bearer XXX'
```

Response:

```json
{
    "data": [
        {
            "provider": "aws",
            "source_region": "us-west-1"
        },
        {
            "provider": "aws",
            "source_region": "us-east-1"
        },
        {
            "provider": "aws",
            "source_region": "us-east-2"
        }
    ]
}
```

### Migration Sources

Only standard class buckets are supported. Restore Glacier data before migration. To define the source bucket:

```bash
curl --location 'https://api.telnyx.com/v2/storage/migration_sources' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer XXX' \
--data '{ "provider": "aws", "provider_auth": { "access_key": "XXX", "secret_access_key": "XXX" }, "bucket_name": "source-west-bucket-demo" }'
```

This supports errors such as:

- `Bucket does not exist` (code 15005)
- `Access denied` (code 15025)
- `Bucket region invalid` (code 15003)

### Creating a Migration

Create a migration with:

```bash
curl --location 'https://api.telnyx.com/v2/storage/migrations' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer XXX' \
--data '{ "source_id": "1c73c8d9-d65a-4f61-ab41-afa095324c5d", "target_bucket_name": "target-bucket-test-account", "target_region": "us-west-1", "refresh": false }'
```

If the target bucket doesn't exist, it will be created automatically. When `refresh` is `false`, a one-time migration occurs; otherwise, periodic synchronization happens.

### Checking Progress

Poll progress at:

```bash
curl --location 'https://api.telnyx.com/v2/storage/migrations/04532400-7d40-4862-8437-17937d48b405' \
--header 'Authorization: Bearer XXX'
```

![Intra-region-Data-Transfer-7](/assets/images/cloudstorage-migration-api-7.png "Cloudstorage Migration API 7")

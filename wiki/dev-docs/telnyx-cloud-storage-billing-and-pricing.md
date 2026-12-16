---
title: Telnyx Cloud Storage Billing and Pricing
summary: Overview of Telnyx cloud storage billing, covering how storage usage and
  API operations are charged across US, EU, and APAC regions.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/billing
updated_at: 2026-12-15T16:40:01Z
---

# Telnyx Cloud Storage Billing and Pricing

Overview of Telnyx cloud storage billing, covering how storage usage and API operations are charged across US, EU, and APAC regions.

## Billing Overview

Telnyx cloud storage is billed based on two factors:

*   **Bytes stored**: The amount of data stored in your buckets.
*   **API operations invoked**: The number of API requests made.

Both of these contribute to your overall bill each month. Usage details can be retrieved using the companion Bucket Snapshot and API Usage APIs.

## Storage Billing

### Minimum Billable Size

The minimum billable object size is **4 KiB**. Smaller objects are rounded up to this minimum. For example, two 11-byte objects are billed as 4 KiB each, totaling 8 KiB.

Storage consumed by each bucket is billed in multiples of 4 KiB, rounded up. Metadata also counts towards the storage consumed.

### Regional Storage Pricing

#### US Storage

*   **Free Tier**: First 10 GiB per month is free.
*   **Regular Storage**: $0.006 per GiB per month for usage above the free tier.
*   **AI Embedded Storage**: $0.60 per GiB per month.

#### EU Storage

EU storage has **no free tier**.

*   **Regular Storage**: $0.025 per GiB per month.
*   **AI Embedded Storage**: $0.60 per GiB per month.

#### APAC Storage (`ap-southeast-1`)

APAC storage has **no free tier**.

*   **Regular Storage**: $0.025 per GiB per month.
*   **AI Embedded Storage**: $0.60 per GiB per month.

### Billing Process

Bytes stored across all buckets in an account are **recorded hourly**. Usage is calculated and debited from your balance based on these hourly snapshots.

**Example**:

1.  Account balance is $10.
2.  At time `t`, 11 GiB is uploaded.
3.  At the next whole clock hour:
    *   Storage snapshot shows 11 GiB.
    *   Usage debited = (11 GiB - 10 GiB Free Tier) x ($0.006 / 30 days / 24 hours).
4.  The calculated amount is deducted from the $10 balance.

**Note**: Free tier is unavailable if your account's available credit is negative.

## API Operations Billing

API operations are classified into two categories and priced accordingly.

### US Storage

*   **Class A (State-change)**: PUT, COPY, POST, LIST requests.
    *   First 1 Million requests/month free.
    *   $0.50 per million thereafter.
*   **Class B (Read)**: GET, SELECT, and all others.
    *   First 10 Million requests/month free.
    *   $0.04 per million thereafter.

### EU Storage

*   **State-change**: PUT, COPY, POST, LIST requests.
    *   $5.00 per million.
*   **Read**: GET, SELECT, and all others.
    *   $0.40 per million.

### APAC Storage

*   **State-change**: PUT, COPY, POST, LIST requests.
    *   $0.50 per million.
*   **Read**: GET, SELECT, and all others.
    *   $0.04 per million.

## Account Suspension and Data Loss

If your account's available credit becomes negative:

1.  You are notified via email about the insufficient balance.
2.  Your data remains retained in the system, but API requests fail with a `UserSuspended` error.
3.  Service resumes once available credit is restored to positive via payment.

If your account remains negative for **30 days**, it will be terminated, resulting in irreversible deletion of all stored data.

## Querying Usage

Telnyx provides two APIs for querying usage:

*   **Bucket Snapshot**: Shows current storage usage for a bucket in bytes.
*   **API Usage**: Provides statistics on API request counts, including categories like `get_bucket_location` and `get_obj`.

For example requests and detailed response structures, refer to the official Telnyx documentation pages linked above.

---
title: Telnyx Cloud Storage Bucket Addressing
summary: 'Telnyx Cloud Storage supports two bucket addressing styles for constructing
  request URLs: path-style and virtual-hosted-style, each with a distinct URL format.'
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/bucket-addressing
updated_at: 2026-12-15T16:40:02Z
---

# Telnyx Cloud Storage Bucket Addressing

Telnyx Cloud Storage supports two bucket addressing styles for constructing request URLs: path-style and virtual-hosted-style, each with a distinct URL format.

## Path-style requests

Path-style addressing places the bucket name (and object name) directly in the URL path after the region hostname:

```
https://[region].telnyxcloudstorage.com/[bucketname]/[objectname]
```

## Virtual-hosted-style requests

Virtual-hosted-style addressing places the bucket name as a subdomain of the region hostname:

```
https://[bucketname].[region].telnyxcloudstorage.com/[objectname]
```

For full API details, see the [official Telnyx Cloud Storage documentation](https://developers.telnyx.com/docs/cloud-storage/bucket-addressing).

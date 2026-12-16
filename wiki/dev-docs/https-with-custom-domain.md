---
title: HTTPS with Custom Domain
summary: Guide to enabling HTTPS with a custom domain on Telnyx Cloud Storage buckets,
  supported for US, APAC, and CA regions. Covers validating bucket availability, applying
  public read policy, configuring DNS, uploading SSL certificates, and testing the
  secure endpoint.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/ssl-certificates
updated_at: 2026-12-15T16:41:00Z
---

# HTTPS with Custom Domain

Guide to enabling HTTPS with a custom domain on Telnyx Cloud Storage buckets, supported for US, APAC, and CA regions. Covers validating bucket availability, applying public read policy, configuring DNS, uploading SSL certificates, and testing the secure endpoint.

HTTPS with Custom Domain is currently supported for buckets located in the US, APAC, and CA (ap-southeast-1, ca-central-1).

## Validate Availability of Bucket

You must ensure the subdomain is available as a bucket name. If so, you may create the bucket. In this example, we created asset.gardening-homes.com.

![SSL Certificate 1](/assets/images/storage-ssl-1.png "SSL Certificate 1")

## Make the Bucket Public

Since the content of this bucket will be publicly accessible, you need to apply a public read policy to it. Follow the instructions here:

[Put Bucket Policy](https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/put-bucket-policy)

![SSL Certificate 2](/assets/images/storage-ssl-2.png "SSL Certificate 2")

## Configure DNS

Through your domain/DNS provider, you need to set up an alias to the bucket with virtual addressing style ([Bucket Addressing](https://developers.telnyx.com/docs/cloud-storage/bucket-addressing))

![SSL Certificate 3](/assets/images/storage-ssl-3.png "SSL Certificate 3")

## Upload Certificate and Matching Key

Select the bucket you created, under SSL/TLS, upload the certificate and matching key.

![SSL Certificate 4](/assets/images/storage-ssl-4.png "SSL Certificate 4")

When uploading a certificate file, please ensure the following:

- The bucket name must match one of the certificate SNIs (Server Name Indication) exactly. If you have a wildcard SNI *.example.com, help.example.com will work, but example.com will not work.
- If you have intermediate certificates, you must include them in the certificate file with the leaf certificate being at the top.
- You may omit the root certificate, as we will verify known root certificates automatically. However, if you’d like to guarantee that your certificate will be accepted, it is better to include it.

## Test

Assuming all of the above is successful and there is an object named demo-image.jpg in the bucket, you may put https://asset.gardening-homes.com/demo-image.jpg in your browser and expect the following:

- The image shows up in your browser, and
- Your browser will show "Connection is secure" and "Certificate is valid"

![SSL Certificate 5](/assets/images/storage-ssl-5.png "SSL Certificate 5")

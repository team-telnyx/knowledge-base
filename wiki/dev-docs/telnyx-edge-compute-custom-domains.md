---
title: Telnyx Edge Compute Custom Domains
summary: Use your own domain with an Edge Compute function by declaring it in telnyx.toml,
  verifying DNS ownership via a TXT record, and uploading a TLS certificate. The default
  *.telnyxcompute.com URL keeps working alongside your custom domain. HTTPS is required
  and you bring your own PEM certificate; ACME auto-provisioning is not supported.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/custom-domains
- url: https://developers.telnyx.com/docs/edge-compute/custom-domains/api-reference
- url: https://developers.telnyx.com/docs/edge-compute/custom-domains/quick-start
updated_at: 2026-12-15T16:44:17Z
---

# Telnyx Edge Compute Custom Domains

Use your own domain with an Edge Compute function by declaring it in telnyx.toml, verifying DNS ownership via a TXT record, and uploading a TLS certificate. The default *.telnyxcompute.com URL keeps working alongside your custom domain. HTTPS is required and you bring your own PEM certificate; ACME auto-provisioning is not supported.

## Prerequisites

- A deployed Edge Compute function
- A domain you own, with access to its DNS configuration
- A TLS certificate (PEM-encoded cert + private key) covering the domain
- CLI v0.5.0 or later, or a valid Telnyx API key for REST calls

## Workflow

1. Declare the domain in `telnyx.toml` using a `domains` block with a `hostname`, then run `telnyx-edge ship`.
2. Register the binding: `telnyx-edge domains add api.acme.com <function_id>`.
3. Add a DNS TXT record named `_telnyx-verification.api.acme.com` with the returned verification token.
4. Verify ownership: `telnyx-edge domains verify api.acme.com`. HTTP routing is deployed on success.
5. Upload your cert: `telnyx-edge domains cert upload api.acme.com --cert /path/to/cert.pem --key /path/to/key.pem`. HTTPS routing is deployed on success.
6. Test with `curl https://api.acme.com`. The default `*.telnyxcompute.com` URL still works.

## Manifest example

```toml
domains
hostname = "api.acme.com"
```

## Manage domains

- List: `telnyx-edge domains list`
- Delete: `telnyx-edge domains delete api.acme.com` (tears down routing and removes the stored cert; default URL unaffected)

## REST API reference

Base path: `/v2/compute/domains`. All endpoints require a valid Telnyx API key in the `Authorization` header.

- Create: `POST /v2/compute/domains` with JSON body containing `domain` and `function_id`. Returns `201 Created` with `verification_token` and `verification_status`. On error: `422` (invalid format, already registered) or `401`.
- List: `GET /v2/compute/domains`. Supports `filter[verification_status]`, `filter[function_id]`, and `filter[domain]`. Returns paginated `data` array.
- Get: `GET /v2/compute/domains/{id}`.
- Verify: `POST /v2/compute/domains/{id}/actions/verify`. Checks TXT record at `_telnyx-verification.<domain>`. Returns `200` on success, `503` on DNS error (retry later).
- Upload cert: `PUT /v2/compute/domains/{id}/cert` with `cert_pem` and `key_pem`. Domain must be `verified`. Returns `200` on success. Errors: `422` (invalid cert, domain not verified) or `503` (ECCP deploy failed, cert stored but routing not updated).
- Delete: `DELETE /v2/compute/domains/{id}`. Removes routing resources and DB row.

## Status values

### Verification status

- `pending_verification`: awaiting DNS TXT record
- `verified`: TXT verified, HTTP routing deployed
- `verification_failed`: TXT not found or mismatch

### Cert status

- `pending`: no cert uploaded
- `deploying`: stored, ECCP deploy in progress
- `active`: HTTPS routing live
- `failed_deploy`: deploy failed, cert stored but routing not updated

## Notes

- TLS certificates are encrypted and stored by Telnyx; you renew your own cert.
- Wildcard domains are not supported; register each domain individually.
- HTTPS is enforced once a cert is uploaded; HTTP is reachable after verification.
- If the bound function is deleted, the domain `function_id` becomes null and the domain stops routing. Delete and recreate the domain to fix.

Telnyx Edge Compute | [Custom domains docs](https://developers.telnyx.com/docs/edge-compute/custom-domains) | [API reference](https://developers.telnyx.com/docs/edge-compute/custom-domains/api-reference) | [Quick start](https://developers.telnyx.com/docs/edge-compute/custom-domains/quick-start)

---
title: Telnyx Branded Calling Documentation Wiki
summary: Comprehensive guide to Telnyx Branded Calling, covering enterprise registration,
  Display Identity Records (DIRs), call reasons, phone number attachment, BPO support,
  infringement claims, pricing, and the complete end-to-end vetting lifecycle. Includes
  all API endpoints, field requirements, status flows, and ordering constraints for
  both direct enterprises and call centers placing branded calls on behalf of clients.
sources:
- url: https://developers.telnyx.com/docs/branded-calling/bc-phone-numbers
- url: https://developers.telnyx.com/docs/branded-calling/bpo
- url: https://developers.telnyx.com/docs/branded-calling/brands
- url: https://developers.telnyx.com/docs/branded-calling/call-reasons
- url: https://developers.telnyx.com/docs/branded-calling/enterprises
- url: https://developers.telnyx.com/docs/branded-calling/infringement-claims
- url: https://developers.telnyx.com/docs/branded-calling/overview
- url: https://developers.telnyx.com/docs/branded-calling/pricing
- url: https://developers.telnyx.com/docs/branded-calling/quickstart
- url: https://developers.telnyx.com/docs/branded-calling/terms-of-service
updated_at: 2026-12-15T16:40:10Z
---

# Telnyx Branded Calling Documentation Wiki

Comprehensive guide to Telnyx Branded Calling, covering enterprise registration, Display Identity Records (DIRs), call reasons, phone number attachment, BPO support, infringement claims, pricing, and the complete end-to-end vetting lifecycle. Includes all API endpoints, field requirements, status flows, and ordering constraints for both direct enterprises and call centers placing branded calls on behalf of clients.

## Overview

Branded Calling displays your verified business identity (name, logo, call reason) on recipients' phones before they answer. Available in the US only, it works by registering your business as an Enterprise, creating a Display Identity Record (DIR), attaching phone numbers, and signing calls with cryptographic SHAKEN PASSporT tokens that terminating carriers verify and render on supported devices.

## Resource Hierarchy

```
Enterprise (one per business, registered once)
├── Display Identity Record (DIR, the display identity: name, logo, call reasons)
│   ├── Phone-number Batch (unit of carrier-network vetting)
│   │   └── Phone Numbers (+15551234567)
│   └── Call Reasons ["Customer Service"]
└── Terms of Service Agreement
```

## Enterprise Registration

An Enterprise is the top-level business entity; required before creating DIRs. Create with `POST /v2/enterprises`. Required fields: `legal_name`, `doing_business_as`, `organization_type` (commercial/government/non_profit), `organization_legal_type` (corporation/llc/partnership/nonprofit/other), `country_code` (US for Branded Calling), `jurisdiction_of_incorporation`, `website`, `fein`, `industry` (fixed enum), `number_of_employees` (bucketed), `organization_contact`, `billing_contact`, `organization_physical_address`, `billing_address`. Optional: `role_type` (default `enterprise`; use `bpo` for call centers) and `customer_reference`.

Before creating a DIR, you must accept the Branded Calling Terms of Service (`POST /v2/terms_of_service/branded_calling/agree`) and activate Branded Calling on the enterprise (`POST /v2/enterprises/{id}/branded_calling`). Without activation, DIR creation returns `400` code=10015. Both steps are free; account must have available credit.

Terms of Service | Enterprises

## Display Identity Records (DIRs)

A DIR defines what recipients see: display name (1-35 chars, no emoji), optional logo (256x256 BMP, HTTPS URL, max 128 chars), and 1-10 call reasons (each 1-64 chars). Required certification booleans (`certify_brand_is_accurate`, `certify_no_shaft_content`, `certify_ip_ownership`) must all be `true`. Optional: `documents` (up to 20), `reselling` boolean, `bpo_authorizations`.

DIR Statuses: `draft` (editable) → `submitted` (editing blocked) → `in_review` → `verified` (active, editable but PATCH flips to `draft`) / `rejected` / `unsuccessful` / `suspended` (infringement claim) / `expired` (annually) / `infringement_claimed` (legacy) / `permanently_rejected` (terminal, only DELETE) / `delete_requested`. Deletion via `DELETE /v2/dir/{dir_id}` returns `202`; requires no attached numbers and no active claims.

## Call Reasons

Call reasons are set at the DIR level (1-10 strings, 1-64 chars each). Telnyx maintains pre-approved reasons; when all are pre-approved, that vetting check passes automatically (use `POST /v2/call_reasons/validate` to check, note: bare JSON array body, not wrapped). Pre-approved reasons speed review but don't auto-approve the DIR. List the catalogue with `GET /v2/call_reasons`.

Call Reasons

## Phone Numbers

Attach numbers to a verified DIR in batches (each `POST /v2/dir/{dir_id}/phone_numbers` creates one batch, the vetting unit). Requires signed Letter of Authorization (LOA) uploaded via [Documents API](https://api-reference/documents/upload-a-document) and referenced as `document_id` with `document_type: letter_of_authorization`.

Constraints:
- 1-15 numbers per request, strict E.164 format (+, 10-15 digits).
- Atomic: any validation failure (invalid format, duplicate, not in inventory, already attached to another DIR, or DIR in terminal status) rejects the entire batch with `400`.
- DIR must not be `suspended`, `expired`, `infringement_claimed`, `permanently_rejected`, or `delete_requested`.
- Enterprise must be registered (happens shortly after first DIR approved; `400` before then).
- Numbers can only attach to one DIR at a time.

Number statuses: `submitted` → `in_review` → `verified` | `unsuccessful` | `suspended` | `expired` | `permanently_rejected` (terminal). A batch is `verified` when all its numbers are verified, activating branded calling for that batch.

List numbers (`GET /v2/dir/{dir_id}/phone_numbers`), batches (`GET /v2/dir/{dir_id}/phone_number_batches`), a batch (`GET .../phone_number_batches/{batch_id}`), LOA rendering (`POST /v2/dir/{dir_id}/loa`), remove numbers (`DELETE`, up to 100, partial-success with `meta.errors` on failures).

## Adding Phone Numbers Flow

1. Upload signed LOA to Documents API, get `document_id`.
2. `POST /v2/dir/{dir_id}/phone_numbers` with `phone_numbers` array and `documents` array containing the LOA.
3. Track batch vetting via `GET /v2/dir/{dir_id}/phone_number_batches`.

Optional: use `POST /v2/dir/{dir_id}/loa` to render a pre-filled LOA PDF (with optional `agent` and `signature` blocks).

Phone Numbers

## BPO (Call Center) Support

A BPO places branded calls on behalf of client businesses. In one Telnyx account, set up: (1) A BPO enterprise (`role_type: bpo`, US-only, describes the call center), (2) A client enterprise per client (`role_type: enterprise`, describes the client), (3) A DIR under each client enterprise (describes the brand seen by recipients).

Key rules:
- A BPO enterprise cannot have a DIR.
- Create BPO enterprise once; link each client's DIR to it.
- The BPO enterprise must be `approved` (`bpo_verification_status`) before linking; link via `bpo_authorizations` on the DIR (`/v2/dir/{dir_id}` PATCH) with signed LOA.
- The client signs both the BPO LOA (`POST /v2/dir/{dir_id}/bpo_loa`) and phone-number LOA (`POST /v2/dir/{dir_id}/loa` with `agent` set to the call center).
- Verify BPO contact email (enterprise-level verify endpoints), enable Branded Calling on BPO enterprise, upload signed BPO LOA to Documents API.

Flow order (per client): create client enterprise + DIR (draft) → get BPO LOA signed & uploaded → link via `bpo_authorizations` → verify client authorizer email (8 hrs since linked vs 15 min if not) → submit references if needed → `POST /v2/dir/{dir_id}/submit` → add phone numbers with signed LOA.

Editing an approved BPO enterprise resets it to `pending` and rejects all its authorizations. Recover by re-verifying email, awaiting re-approval, and re-uploading LOAs with new `loa_document_id`s.

BPO

## Infringement Claims

Third parties can file claims against your DIR's name, logo, or content. While `pending` or `contested`: DIR moves to `suspended`, branded calling pauses, you cannot add numbers (`400`), delete (`409`), or re-submit (`400`). Fix via `PUT /v2/dir/{dir_id}/infringement_update` (atomic update + re-submit while claim open) or contest with `POST /v2/infringement_claims/{claim_id}/contest`.

On resolution:
- `rejected`: DIR auto-restored to `verified`.
- `upheld`: DIR → `permanently_rejected` (terminal; create new DIR).
- `modified`: follow `resolution_notes`, then `PATCH` + `POST /submit`.

Infringement Claims

## Pricing

- Enterprise registration: Free.
- Brand registration (OTC): $50 one-time per DIR.
- Brand registration (MRC): $50/month per DIR.
- Branded Call Display: $0.075 per call that displays the branded identity.

Pricing

## Quickstart Sequence

1. Accept ToS (`POST /v2/terms_of_service/branded_calling/agree`).
2. Create Enterprise (`POST /v2/enterprises`).
3. Activate Branded Calling (`POST /v2/enterprises/{id}/branded_calling`).
4. (Optional) Validate call reasons (`POST /v2/call_reasons/validate`).
5. Create DIR (`POST /v2/enterprises/{id}/dir`, draft status).
6. Verify authorizer email (`POST /v2/dir/{dir_id}/verify_email` + `/confirm`; 15 min default, 8 hrs if BPO linked).
7. Submit references if documents insufficient (`POST /v2/dir/{dir_id}/references`).
8. Submit for vetting (`POST /v2/dir/{dir_id}/submit`); poll `GET /v2/dir/{dir_id}` for `verified`.
9. Attach phone numbers (signed LOA + `POST /v2/dir/{dir_id}/phone_numbers`).
10. Make branded calls from verified numbers.

Quickstart

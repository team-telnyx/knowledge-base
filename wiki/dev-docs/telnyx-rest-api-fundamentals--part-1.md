---
title: Telnyx REST API Fundamentals
summary: Concise reference for integrating with Telnyx REST APIs, covering authentication,
  credentials, data standards, request/response handling, pagination, rate limiting,
  retries, idempotency, webhooks, and the shared error catalog. All V2 REST conventions
  apply to https://api.telnyx.com/v2 with Bearer API-key auth and JSON bodies; product-specific
  protocols (Cloud Storage S3, WebRTC, WebSocket, webhooks) have separate contracts
  documented in their respective guides.
sources:
- url: https://developers.telnyx.com/docs/development/api-fundamentals
- url: https://developers.telnyx.com/docs/development/api-fundamentals/api-errors
- url: https://developers.telnyx.com/docs/development/api-fundamentals/api-versions
- url: https://developers.telnyx.com/docs/development/api-fundamentals/authentication
- url: https://developers.telnyx.com/docs/development/api-fundamentals/create-api-keys
- url: https://developers.telnyx.com/docs/development/api-fundamentals/data-standards/parameters-fields
- url: https://developers.telnyx.com/docs/development/api-fundamentals/first-api-request
- url: https://developers.telnyx.com/docs/development/api-fundamentals/idempotency
- url: https://developers.telnyx.com/docs/development/api-fundamentals/legacy-apis
- url: https://developers.telnyx.com/docs/development/api-fundamentals/pagination-filtering-sorting
- url: https://developers.telnyx.com/docs/development/api-fundamentals/reliability/command-retries
- url: https://developers.telnyx.com/docs/development/api-fundamentals/reliability/rate-limiting
- url: https://developers.telnyx.com/docs/development/api-fundamentals/request-response
- url: https://developers.telnyx.com/docs/development/api-fundamentals/troubleshooting
- url: https://developers.telnyx.com/docs/development/api-fundamentals/webhooks/receiving-webhooks
updated_at: 2026-12-15T16:42:48Z
---

# Telnyx REST API Fundamentals

*Part 1 of 2 — see also: [Part 2](telnyx-rest-api-fundamentals--part-2.md)*

Concise reference for integrating with Telnyx REST APIs, covering authentication, credentials, data standards, request/response handling, pagination, rate limiting, retries, idempotency, webhooks, and the shared error catalog. All V2 REST conventions apply to https://api.telnyx.com/v2 with Bearer API-key auth and JSON bodies; product-specific protocols (Cloud Storage S3, WebRTC, WebSocket, webhooks) have separate contracts documented in their respective guides.

## API surface

- Base URL: `https://api.telnyx.com/v2` (regional variants like `https://api.telnyx.eu/v2` share the same surface; see regional endpoints docs).
- Bearer API-key auth via `Authorization: Bearer <TELNYX_API_KEY>` unless an operation declares otherwise.
- JSON request/response bodies and standard HTTP methods.
- Cloud Storage S3 operations, WebRTC clients, WebSocket APIs, and webhook deliveries use product-specific protocols; follow their docs instead of these REST conventions.

## Start here

1. Create, store, rotate, and revoke server-side credentials.
2. Validate auth with a safe `GET /balance` request.
3. Inspect canonical endpoint contracts and SDK samples.

## Authentication

Send the API key in the header: `Authorization: Bearer <TELNYX_API_KEY>`. Store it server-side in a secret manager or env var; never embed in client code, repos, logs, or chat. SDKs read `TELNYX_API_KEY` from the environment. Product-specific auth: Cloud Storage uses S3/SigV4; WebRTC uses short-lived client tokens; WebSocket APIs use their own auth messages; webhook deliveries use Ed25519 signing where documented.

## API keys

Create keys in [Mission Control Portal](https://portal.telnyx.com/#/app/api-keys) with descriptive labels and optional expiration. Copy the value once—it is displayed only during creation. Use separate keys per environment. Rotate by creating a replacement, deploying it, confirming a read succeeds, then revoking the old key. Revoke immediately on suspected exposure.

## Data standards

- Booleans: `true`/`false`.
- Date-times: UTC ISO 8601 (`YYYY-MM-DDThh:mm:ss.fffZ`); preserve timezones when converting.
- Field names: `snake_case`; preserve schema spelling.
- Country codes: uppercase ISO 3166-1 alpha-2.
- Phone numbers: E.164 with leading `+` (some fields accept SIP URIs/short codes; follow endpoint schema).
- Address objects use fields like `street_address`, `locality`, `administrative_area`, `country_code`, `postal_code`.
- HTTP date headers follow RFC 9110 IMF-fixdate.

## Requests and responses

Constructors: `GET` retrieves; `POST` creates/actions; `PATCH` updates; `DELETE` removes. Use the API reference for the authoritative method, path, auth, query params, media type, schema, and status codes. Send `Accept: application/json`; set `Content-Type: application/json` only when a body is present. Success statuses: `200`, `201`, `202`, `204`. Failures return an `errors` array with `code`, `title`, `detail`, `source.pointer`/`source.parameter`, and optional `meta`.

Status handling: `400`/`422` correct and don't retry unchanged input; `401` restore credential; `403` check access/verification/provisioning; `404` verify version/path/id; `409` reconcile state; `429` respect rate-limit guidance; `5xx` retry if safe.

## Pagination, filtering, and sorting

Collection parameters vary by endpoint; use only those declared by the operation. Page-based pagination uses `page[number]` (1-based) and `page[size]`, with `meta` containing `page_number`, `page_size`, `total_pages`, `total_results`. Scalar and array filters use `filter[name]=value` and `filter[name][]=v1&filter[name][]=v2`. Sorting uses `sort` with an optional leading `-` for descending. Quote URLs with `&` and percent-encode/escape brackets with `--globoff`. Restart pagination when filters or sorting change.

## Rate limiting

Limits are per region and per product; response headers (`x-ratelimit-limit`, `x-ratelimit-remaining`, `x-ratelimit-reset`, `retry-after`) are authoritative when present. Throttled requests return `429` with code `10011`. Stop, honor `Retry-After` or backoff with jitter, retry only safe operations, reduce concurrency, cache reads, and bound attempts. Do not bypass limits by spreading keys across products. Product-specific limits exist for Inference, Messaging, and 10DLC.

## Retries and reliability

A failure is not proof of non-processing. Classify operations: read-only `GET` is usually retryable; idempotent mutations retry only with an idempotency mechanism; non-idempotent actions (calls, messages, purchases) require state reconciliation before retry. Decision by status: `400`/`401`/`403`/`404`/`422`—correct input; `409`—reconcile state; `429`—rate-limit policy; `500`/`502`/`503`/`504`—retry if safe; timeout before response—treat outcome as unknown for mutations. Use exponential backoff with jitter, bound attempts/timeouts, and avoid SDK+app retry multiplication. Log endpoint, method, status, Telnyx error code, request/correlation ID, resource ID, attempt, delay, and idempotency identifier; never log credentials.

## Idempotency

Send an `Idempotency-Key` header on supporting endpoints. Format: `^[A-Za-z0-9_:-]{1,255}$`, e.g. a UUID v4, one per logical operation. Telnyx stores successful `2xx` responses keyed by organization, method, path, query params, and body (byte-for-byte identical). Changes to query or body while the record exists return `422`; concurrent matching requests return `409`. Headers are not part of the match. Invalid headers return `400` code `10015`. Replay retention is 24 hours; do not rely on the key beyond that window.

## Webhooks

1. Preserve raw body and headers.
2. For Ed25519-signed products, verify `telnyx-signature-ed25519` and `telnyx-timestamp` before trusting the event; reject outside the replay window.
3. Record event ID and correlation IDs.
4. Queue the event and return the product's required success status promptly (`200` when unspecified).
5. Process asynchronously and idempotently; do not assume single delivery or order.

Configure a primary URL (and failover URL when supported) over HTTPS with a valid cert. For local testing, use ngrok; never route production payloads to request-inspection services. SDK verification helpers accept the raw payload and headers, verify against `TELNYX_PUBLIC_KEY`, and return parsed events. Use `unsafe`-named helpers only after independent verification or in tests.

Event envelopes commonly nest under `data` with `record_type`, `event_type`, `id`, `occurred_at`, and `payload`; TeXML callbacks can be form-encoded. Use the machine-readable webhook event catalog for exact media types and payloads.

## Error catalog

The [unified machine-readable catalog](/data/api-errors.json) is authoritative; a [catalog source registry](/data/error-catalog-sources.json) tracks versioned tables. Shared General API codes include authentication, validation, and resource failures (e.g. `10009` Authentication failed, `10010` Authorization failed, `10011` Too many requests, `10023` Invalid JSON, `10027` Unprocessable Entity, `10036` Resource is being processed). Product-specific codes cover messaging (`40xxx`), voice Call Control (`90xxx`), Wireless/IoT (`70xxx`/`75xxx`), and others; their remediation lives in each product reference. Use the code returned in an error response to look up its title and detail.

## API versioning and deprecations

The `/v2` prefix identifies the API family; not every product or operation shares one release lifecycle. Source of truth: [API reference](/internal/pages/api-reference-overview), then product guides, then [release notes](https://telnyx.com/release-notes) or migration guides, then the [consolidated OpenAPI spec](https://raw.githubusercontent.com/team-telnx/openapi/master/openapi/spec3.json). Subscribe to release notes by email or [RSS](https://telnyx.com/rss.xml), and to [Telnyx Status](https://status.telnyx.com) for incidents (operational availability, not API lifecycle). When something is deprecated: identify the replacement, compare request/response schemas (not just URLs), update error handlers/webhooks/SDK calls, test the replacement, and complete migration before retirement. New integrations must not use deprecated or legacy endpoints.

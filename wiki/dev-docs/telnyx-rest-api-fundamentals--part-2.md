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

*Part 2 of 2 — see also: [Part 1](telnyx-rest-api-fundamentals--part-1.md)*

Concise reference for integrating with Telnyx REST APIs, covering authentication, credentials, data standards, request/response handling, pagination, rate limiting, retries, idempotency, webhooks, and the shared error catalog. All V2 REST conventions apply to https://api.telnyx.com/v2 with Bearer API-key auth and JSON bodies; product-specific protocols (Cloud Storage S3, WebRTC, WebSocket, webhooks) have separate contracts documented in their respective guides.

## Legacy and product-specific protocols

Retired HTTP APIs (`origination`, `termination`, `messaging`, `reporting`, `account`, `caller-information`, `LRN`, `sms.telnyx.com`) must not be used for new integrations; contact Support before changing existing dependencies. DNS ENUM and XML UDP are outside V2 REST; contact Support before creating or modifying those integrations. For Cloud Storage, WebRTC, WebSocket, and webhooks, do not apply V2 REST auth, JSON envelopes, pagination, or retry behavior unless their docs declare the same contract. Migration is not universal one-to-one; locate the current product in the API reference and validate a replacement in a non-production environment using the [versions and deprecations](/docs/development/api-fundamentals/api-versions) checklist.

## Reference and tools

- [Parameters and field names](/docs/development/api-fundamentals/data-standards/parameters-fields)
- [API versions and deprecations](/docs/development/api-fundamentals/api-versions)
- [General and product-specific error codes](/docs/development/api-fundamentals/api-errors)
- [Server-side SDKs](/docs/development/sdk)
- [Telnyx CLI](/docs/development/cli)
- [Agent-readable API documentation](/docs/development/agent-readable-documentation)
- [Other interfaces and legacy HTTP APIs](/docs/development/api-fundamentals/legacy-apis)
- [Troubleshooting](/docs/development/api-fundamentals/troubleshooting)
- [Webhook fundamentals](/docs/development/api-fundamentals/webhooks/receiving-webhooks)

## First request

Validate a key against `GET /v2/balance`:

```
curl --request GET \
  --url "https://api.telnyx.com/v2/balance" \
  --header "Authorization: Bearer $TELNYX_API_KEY" \
  --header "Accept: application/json"
```

A successful response returns a `data` object with `balance`, `pending`, `credit_limit`, `available_credit`, and `currency` (e.g. `USD`). Treat monetary values as decimal strings. `401` means missing/invalid key; `403` means credential/account can't access balance; `422` means unprocessable; `503` means apply retry guidance.

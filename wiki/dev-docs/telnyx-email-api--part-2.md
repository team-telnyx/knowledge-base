---
title: Telnyx Email API
summary: Comprehensive reference for the Telnyx Email API covering transactional and
  marketing sending, batch operations, domain authentication (DKIM/SPF/DMARC), deliverability
  and warm-up, dedicated IPs, rate limits, error handling, the per-recipient event
  lifecycle, inbound inboxes, the SMTP relay, and migration from other ESPs.
sources:
- url: https://developers.telnyx.com/docs/messaging/email/batch-sending
- url: https://developers.telnyx.com/docs/messaging/email/dedicated-ips
- url: https://developers.telnyx.com/docs/messaging/email/deliverability
- url: https://developers.telnyx.com/docs/messaging/email/deliverability-best-practices
- url: https://developers.telnyx.com/docs/messaging/email/domains
- url: https://developers.telnyx.com/docs/messaging/email/error-codes
- url: https://developers.telnyx.com/docs/messaging/email/event-lifecycle
- url: https://developers.telnyx.com/docs/messaging/email/inboxes
- url: https://developers.telnyx.com/docs/messaging/email/migrate-to-telnyx
- url: https://developers.telnyx.com/docs/messaging/email/overview
- url: https://developers.telnyx.com/docs/messaging/email/quickstart
- url: https://developers.telnyx.com/docs/messaging/email/rate-limits
- url: https://developers.telnyx.com/docs/messaging/email/send-email
- url: https://developers.telnyx.com/docs/messaging/email/smtp-migration-guides
- url: https://developers.telnyx.com/docs/messaging/email/smtp-protocol-contract
updated_at: 2026-12-15T16:16:32Z
---

# Telnyx Email API

*Part 2 of 2 — see also: [Part 1](telnyx-email-api--part-1.md)*

Comprehensive reference for the Telnyx Email API covering transactional and marketing sending, batch operations, domain authentication (DKIM/SPF/DMARC), deliverability and warm-up, dedicated IPs, rate limits, error handling, the per-recipient event lifecycle, inbound inboxes, the SMTP relay, and migration from other ESPs.

## Rate limits and quotas

Three independent size ceilings: 1 MB decoded body (`422`), 25 MB total message (`422`), 150 MB HTTP request body (`413`) ([source](https://developers.telnyx.com/docs/messaging/email/rate-limits)). Idempotency-keyed requests have an additional edge cap of 8 MB (single sends) or 20 MB (batches) — exceeding it returns `413` at the edge before reaching the Email API. The batch endpoint's edge cap (20 MB) and item ceiling (1,000) are independent; chunk by whichever limit is reached first.

Three distinct `429` conditions — branch on the error code, not the status alone:

- `10011` — account daily quota exceeded; resets at midnight UTC; no `Retry-After`.
- `domain_graduation_limit_exceeded` — sender-domain warm-up ramp exhausted; carries `Retry-After`.
- `reputation_suspended` — domain reputation band is `poor`; not retryable.

Edge-level request rate limits return `429` with `x-ratelimit-limit`, `x-ratelimit-remaining`, and `x-ratelimit-reset` headers. Throttle using these rather than firing unbounded parallel batches.

## Errors

Synchronous API errors use the standard shape (`code`, `title`, `detail`). Key codes: `10006` (unauthorized API key), `10015` (validation/bad request), `10007` (forbidden — unverified/degraded/suspended domain, sender mismatch, missing scope), `10027` (idempotency key reused with a different body), `10036` (idempotency key still processing), `10016` (Edge idempotency unavailable, retry with same key).

Delivery failures use a separate 30xxx taxonomy ([source](https://developers.telnyx.com/docs/messaging/email/error-codes)) — reported via webhooks and Email Detail Records, never in HTTP responses:

- `30001` — hard bounce (permanent, not retryable)
- `30002` — deferred (temporary, retryable; MTA already retrying — do not resubmit)
- `30003` — injection failure (MTA refused injection)
- `30004` — suppressed recipient
- `30005` — queue expiry (retries exhausted)
- `30006` — gateway rejection (refused before queueing, never billable)
- `30099` — internal error

Suppression is driven by enhanced SMTP codes: `5.1.x`/`5.2.x` auto-suppress; `5.7.x` (policy/security) does not. Always branch on `error_evidence.code` — never raw SMTP codes like `"550"`.

## Event lifecycle

Delivery state is tracked **per recipient**, not per message. A send to three recipients produces three independent lifecycles ([source](https://developers.telnyx.com/docs/messaging/email/event-lifecycle)). Message statuses: `queued`, `scheduled`, `sandbox`, `sending`, `completed`, `cancelled`, `failed`.

Recipient statuses: `queued`, `sent`, `deferred`, `delivered`, `bounced`, `failed`, `expired`, `gw_reject`, `cancelled`, `injection_timeout`. Key events: `email.queued` (API accepted, not billable), `email.sent` (injected into MTA, billable), `email.delivered` (remote server accepted), `email.bounced` (permanent failure — covers hard bounce, queue expiry, admin bounce, and OOB bounce), `email.deferred` (4xx, retryable), `email.complained` (ARF spam report), `email.failed` (sender-side failure), `email.injection_timeout` (ambiguous injection timeout).

`email.queued` does not mean delivered; `email.sent` does not mean received. Billing triggers on MTA acceptance. Suppressed recipients are stripped before any attempt and never produce delivery records. `email.expired` is the legacy `email.bounced` with `canonical_event_type: email.expired` and recipient status `expired` — distinct from `email.failed` (admin/system failure, status `failed`).

`injection_timeout` is the only terminal-to-non-terminal edge: if the MTA later accepts via a `Reception` callback, the recipient reconciles to `sent`. Events are not ordered and are idempotent; key consumers on the event ID.

## Sandbox mode

Set `sandbox_mode: true` to validate and accept a message without delivering. Sandbox messages are non-billable, consume no quota, and don't affect reputation. The reserved domain `test.telnyx.com` hosts eight deterministic test addresses (e.g., `delivered@test.telnyx.com`, `hard-bounce@test.telnyx.com`, `complaint@test.telnyx.com`) that produce fixed event chains. Sandbox mode also works on batch sends via the envelope-level `sandbox_mode` field, which overrides all per-message values.

## Receiving and inboxes

Email inboxes let applications receive, read, reply to, and forward email through the API ([source](https://developers.telnyx.com/docs/messaging/email/inboxes)). Each inbox is an address on a verified domain or on Telnyx's shared inbound subdomain (zero DNS setup).

Create with `POST /v2/email_inboxes`. List messages with cursor-based pagination (newest first); bodies come back as `text_body_url` and `html_body_url` for separate fetching. Reply with `POST /email_inboxes/{id}/messages/{message_id}/actions/reply`; forward with `.../actions/forward`. Messages group into threads; labels act as mutable string tags. Sender filters support allowlist/blocklist modes (exact addresses or `@domain` wildcards). Mark messages read/unread by setting `read_at` to `true`, an ISO-8601 timestamp, or `null`.

## SMTP relay

Telnyx offers an SMTP relay (`smtp.telnyx.com:587`) alongside the REST API, sharing the same rate limits, quotas, domains, and reputation rules ([source](https://developers.telnyx.com/docs/messaging/email/smtp-protocol-contract)). Connection settings: host `smtp.telnyx.com`, port 587, STARTTLS required before AUTH, username is the literal string `apikey`, password is a Telnyx API v2 key. AUTH is refused with `538 5.7.11` if sent before STARTTLS.

Per-connection limits: 50 recipients (counted across all messages on the connection), 25 MB message, 30s idle timeout, 300s data transfer, 5-minute session after AUTH. The final `250 2.0.0 Ok: queued as <uuid>` reply carries the Telnyx message ID — use it to correlate with webhooks, events, and Email Detail Records.

Provider-specific processing headers (X-SMTPAPI, X-Mailgun-*, X-PM-*, etc.) are delivered unchanged but not acted upon. Message data must be valid UTF-8; set `Message-ID` and `Date` headers explicitly — the relay does not add them. Don't send already-signed mail — Telnyx adds its own DKIM signature.

## Migration

Map your old ESP to Telnyx: single sends (`POST /v2/email_messages`), bulk (`POST /email_messages/batch`, up to 1,000), templates (`POST /v2/email_templates` with Liquid syntax), domain auth (`POST /v2/email_domains` + DNS + verify), events (per-domain webhooks with Ed25519 signing) ([source](https://developers.telnyx.com/docs/messaging/email/migrate-to-telnyx)).

Import suppression lists before your first production send via `POST /v2/email_blocks/import` (CSV, auto-detects SendGrid/Mailgun/SES formats; maps `bounces` → `hard_bounce`, `spam_reports` → `spam_complaint`, `unsubscribes` → `unsubscribe`). Migrate from SendGrid's account-wide Event Webhook to per-domain subscriptions, and from HMAC to Ed25519 verification. Template syntax must be converted from Handlebars/Mustache to Liquid.

Run providers in parallel during cutover: keep old DNS records, route a small percentage of traffic to Telnyx, compare delivery and bounce rates via `GET /v2/email_events/stats`, then ramp. A new domain has no reputation history — expect the automatic graduation ramp (250 recipients day one) even when migrating an established identity. SMTP migrants must change port to 587 with STARTTLS and use `apikey` as the username.

## What does not translate over SMTP

SMTP has no feature-parity with the API. Behaviors you may control via headers at your old provider must move to the API: categories/tags (X-SMTPAPI, X-PM-Tag) → `tags` field; custom metadata → `metadata` field; per-message tracking toggles → `tracking` on the sending profile; template rendering (X-SMTPAPI, X-Mailgun-Template) → `template_id` + `template_variables`; scheduling (X-SMTPAPI `send_at`) → `scheduled_at`; recipient personalization fan-out → `POST /email_messages/batch`; idempotency (Resend-Idempotency-Key) → `Idempotency-Key` header.

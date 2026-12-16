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

*Part 1 of 2 — see also: [Part 2](telnyx-email-api--part-2.md)*

Comprehensive reference for the Telnyx Email API covering transactional and marketing sending, batch operations, domain authentication (DKIM/SPF/DMARC), deliverability and warm-up, dedicated IPs, rate limits, error handling, the per-recipient event lifecycle, inbound inboxes, the SMTP relay, and migration from other ESPs.

## Sending email

Send email with `POST /v2/email_messages`, which returns `202 Accepted` with `"status": "queued"`. Required fields are `from` and `to`; `subject` is required unless using `template_id` ([source](https://developers.telnyx.com/docs/messaging/email/send-email)). The `from` address must be on a verified sending domain.

Address fields accept plain strings or `{email, name}` objects. Recipients (`to`, `cc`, `bcc`) are arrays of the same shape. Pass an `Idempotency-Key` (UUID v4 header) for safe retries — reuse it only with byte-identical bodies. A replay returns the original response with `Idempotent-Replayed: true`. Keys are retained for 24 hours; only successful responses are replayed.

Templates use Liquid syntax via `template_id` and `template_variables` (must be an object). When using a template, `subject` is optional. `strict_variables: true` fails a send missing a required variable with `422` (nothing is sent); `autoescape: true` HTML-escapes rendered output.

A successful send returns the message `id`; use it with `GET /email_messages/{id}` and `GET /email_messages/{id}/events`. Retrieve sent messages filtered by `tags` or `metadata`: messages match when they have any of the supplied tags (OR), or contain all supplied metadata pairs (AND).

## Attachments

Attachments are base64-encoded in the `attachments` array (`filename`, `content_type`, `content`). Use `disposition: "inline"` for images referenced from HTML and `content_id` for `cid:` links. The submitted `content` is never returned in responses — fetch the stored file from the response `url` instead. Telnyx measures decoded size: a 25 MB message is ~33 MB on the wire.

## Tracking

Open, click, and unsubscribe tracking are configured on the account's sending profile, shared across all domains — not per domain ([source](https://developers.telnyx.com/docs/messaging/email/send-email)). Defaults: `open_tracking: false`, `click_tracking: false`, `unsubscribe_tracking: true` (RFC 8058 one-click unsubscribe, required by Gmail/Yahoo bulk-sender rules). Supplying `tracking` at registration works only for the first domain on an account; subsequent changes use `PATCH /email_domains/{id}`. SMTP relay sends are never tracked — use the API for tracked sends.

## Batch sending

Send up to 1,000 messages in one call with `POST /email_messages/batch` ([source](https://developers.telnyx.com/docs/messaging/email/batch-sending)). Each item mirrors the single-send schema, except `in_reply_to_message_id`, `reply_to_all`, and `forward_of_message_id` are not accepted. After request-wide admission checks pass, each message is validated independently — one item-level failure does not block the rest.

The response uses `207 Multi-Status` with a `data` array (successes), an `errors` array (per-item failures, each with zero-based `index`, `code`, `message`), and a `meta` summary (`total`, `succeeded`, `failed`). Fix failed messages by index and re-send only those; successful messages are already queued. Batch item error codes include `bad_request`, `validation_error`, `unprocessable_entity`, `not_found`, `forbidden`, `recipient_suppressed`, `reputation_suspended`, and `service_unavailable`.

Request-wide gates — account quota, reputation suspension, sender-domain graduation — reject the whole batch with `429` before any item is processed. The `Idempotency-Key` header applies to the entire batch request; on a partial `207` result, build a new request with only the failed `index` entries and a new key.

## Domains and DKIM

Register a sending domain with `POST /v2/email_domains`, publish the five generated DNS records, then verify with `POST /email_domains/{id}/verify` ([source](https://developers.telnyx.com/docs/messaging/email/domains)). Required: ownership (TXT) and DKIM (TXT). MX is required only when `inbound_enabled` is true. SPF and DMARC are recommended but not required for verification.

Domain `status` values: `pending` (records not yet observed), `verified` (sendable), `failed` (required record missing/wrong), `degraded` (was verified but a required record drifted — sends blocked until re-verified), `suspended` (admin action). A drift monitor re-checks verified domains every 6 hours; transition to `degraded` if a required record fails. Force an immediate check with `POST /email_domains/{id}/verify`.

Telnyx generates a 2048-bit RSA DKIM key at registration with selector `telnyx1`. Rotate with `POST /email_domains/{id}/rotate_dkim` — signing switches immediately with no dual-selector overlap; publish the replacement TXT promptly. A `PATCH` carrying `ptr_hostname` (including `null`) returns `422` and is ignored.

## Deliverability and warm-up

New verified custom domains routed over Telnyx shared egress face an automatic graduation ramp: daily recipient ceilings starting at 250 and doubling each productive UTC day (250 → 500 → 1,000 → 2,500 → 5,000 → 10,000 → 7+ days: no ceiling) ([source](https://developers.telnyx.com/docs/messaging/email/deliverability)). Days without admitted volume don't advance the ramp. Exceeding the ceiling returns `429` with code `domain_graduation_limit_exceeded` and `Retry-After`. The account daily quota is checked first; the lower remaining ceiling wins. Sibling subdomains of the same registrable domain share one ramp identity. Dedicated-IP routes follow dedicated-IP warm-up instead.

Domain reputation bands are computed from complaint rate, bounce rate, and delivery rate over a rolling 30-day window: `excellent`/`good` (no effect), `warn` (warning header; MTA rate halved; pauses ramp advancement), `poor` (sending suspended with `429 reputation_suspended`; recovers automatically once the band leaves `poor`), and `insufficient_data` (below 1,000 sends). Recovery from `poor`: stop sending, fix list quality, let the 30-day window age out, then ramp gradually.

Recommended manual warm-up pacing per mailbox provider: days 1-2 send 100-500 to recently engaged recipients; increase by 2×, then 50-100% daily, then 20-50% daily — always hold or reduce volume when deferrals, bounces, or complaints worsen.

## Dedicated IPs

Dedicated IPs cost $14/IP/month, billed while `provisioning`, `warming_up`, `active`, or `suspended` (stops only on release). Purchases require a verified, enterprise, or legacy account ([source](https://developers.telnyx.com/docs/messaging/email/dedicated-ips)). `POST /email/dedicated_ips` requires an `Idempotency-Key` header; omitting it returns `400` with code `10015`.

IP statuses: `provisioning` (purchased, no mail until `start_warmup`), `warming_up` (ramp in progress), `active` (ramp complete), `suspended` (Telnyx-only action, still billed), `released` (returned, 30-day quarantine). IPs ship with a Telnyx-managed PTR record (`mta-<ip>.msgtelnyx.com`). The warm-up ramp starts at 1,000 and doubles daily to 256,000 by day 14, then 512,000 through day 28. Start it manually via `POST /email/dedicated_ips/{id}/actions/start_warmup`.

Pause/resume and manual completion (`complete_warmup`) are available. Once the day's allowance is exhausted, further sends are held in queue (up to 7 days) and retried about once a minute. Group IPs into account-scoped pools (optional per-domain scoping); routing order is domain-scoped pool → account default pool → shared Telnyx pool. An IP belongs to at most one pool. Start warm-up before adding an IP to a routed pool.

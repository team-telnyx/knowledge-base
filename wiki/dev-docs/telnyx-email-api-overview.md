---
title: Telnyx Email API Overview
summary: A consolidated reference for Telnyx Email features including suppression
  management, dynamic templates, address validation, unsubscribe groups, and event
  webhooks for monitoring delivery and engagement.
sources:
- url: https://developers.telnyx.com/docs/messaging/email/suppressions
- url: https://developers.telnyx.com/docs/messaging/email/templates
- url: https://developers.telnyx.com/docs/messaging/email/unsubscribe-groups
- url: https://developers.telnyx.com/docs/messaging/email/validation
- url: https://developers.telnyx.com/docs/messaging/email/webhooks-events
updated_at: 2026-12-15T16:18:34Z
---

# Telnyx Email API Overview

A consolidated reference for Telnyx Email features including suppression management, dynamic templates, address validation, unsubscribe groups, and event webhooks for monitoring delivery and engagement.

## Suppressions & Unsubscribes
Suppressions block email delivery to specific recipients based on bounces, complaints, or manual blocks. The suppression model distinguishes between **reasons** (e.g., `hard_bounce`, `manual_block`) and **sources** (e.g., `system`, `manual`). Non-overridable reasons (`hard_bounce`, `spam_complaint`, `invalid`) cannot be bypassed, while `unsubscribe` and `manual_block` can be bypassed via the `ignore_suppression` flag if the API key has the `email:override` scope.

Suppressions are scoped to the `account`, `domain`, or specific sender `address`. You can manage suppressions via CRUD endpoints (`POST /email_blocks`, `DELETE /email_blocks/{id}`) or migrate data via CSV import/export. The API supports auto-detection of competitor CSV formats (SendGrid, Mailgun, SES) and native Telnyx round-trips. At send time, suppressed recipients are reported in a `suppressed` array in the response; if all recipients are suppressed, the request returns `422`.

### Unsubscribe Groups
Groups allow granular opt-outs (e.g., marketing vs. transactional). Include `group_id` in send requests to scope suppressions. Recipients unsubscribing via RFC 8058 one-click flows are automatically added to the specific group associated with the message. Groups can be managed via `/email_unsubscribe_groups` endpoints, and manual suppressions can be added/removed per group.

## Email Templates
Templates store reusable `subject`, `html_body`, and `text_body` content using [Liquid](https://shopify.github.io/liquid/) variables. This separates content from code and enables dynamic rendering per recipient.

- **Creation:** Use `POST /email_templates`. Variables can be managed via `automatic` mode (auto-extracted from content) or `explicit` mode (manually defined array).
- **Rendering:** `POST /email_templates/{id}/render` provides a pre-send preview without sending. This is ideal for agent workflows and validation.
- **Sending:** Include `template_id` and `template_variables` in `POST /email_messages`. Template content is mutually exclusive with inline `subject`/`html_body`.
- **Validation:** Enable `strict_variables` with `variable_schema` to fail requests (`422`) if required variables are missing. Enable `autoescape` to HTML-escape output in `html_body`.

## Email Validation
Validate addresses before sending to reduce bounces and protect reputation. The API runs five checks:
1. **Syntax:** RFC 5322-inspired validation.
2. **MX/DNS:** Checks for MX or A records.
3. **Disposable:** Matches against a blocklist of throwaway domains.
4. **Role-based:** Flags shared mailboxes (e.g., `admin@`, `support@`).
5. **Typo:** Suggests corrections for popular domains using Levenshtein distance.

An address is `valid` only if syntax, MX, and disposable checks pass. Use `POST /email_validations` for single checks or `POST /email_validations/batch` for up to 1,000 addresses (async job with optional webhook). A `risk_score` (0-1) and `did_you_mean` suggestion help determine action.

## Webhooks & Events
Telnyx emits events throughout the email lifecycle (queued, sent, delivered, bounced, opened, clicked, etc.).

### Webhooks
Subscribe to specific events per domain via `/email_domains/{domain_id}/webhooks`. Webhooks are recipient-scoped; each recipient in a multi-recipient email generates a separate event. Verify signatures using Ed25519 (`telnyx-signature-ed25519` header) and the raw request body.

### Polling
For systems without public HTTPS endpoints, use the Events API:
- `GET /email_events`: Cursor-based pagination of stored outbound events. Supports filtering by `event_type`, `email_id`, and time range.
- `GET /email_messages/{id}/events`: Timeline for a specific message.
- `GET /email_events/stats`: Aggregate counts and rates (delivery, bounce, open, click) for dashboards.

### Event Details
Key event types include `email.delivered`, `email.bounced` (use `error_evidence.code` to distinguish bounce types like hard bounce vs. expiration), and `email.opened`. Note that `email.sending` is accepted in subscriptions but never published as a webhook; it is available via polling. Polling does not include inbound (`email.received`) or domain lifecycle events.

All API requests use `https://api.telnyx.com/v2` and require Bearer token authentication.

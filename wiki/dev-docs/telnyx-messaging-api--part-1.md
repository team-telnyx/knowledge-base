---
title: Telnyx Messaging API
summary: Comprehensive reference for Telnyx Messaging API capabilities including SMS/MMS
  sending, 2FA, appointment reminders, message encoding, sender ID management, opt-in/out
  handling, spend limits, group messaging, hosted SMS, international compliance, error
  handling, and the Chat SDK adapter. Covers configuration via Messaging Profiles,
  delivery tracking with MDRs, sender selection with Geomatch and Number Pool, and
  best practices for throttling, encoding, and compliance.
sources:
- url: https://developers.telnyx.com/docs/messaging/messages/2fa
- url: https://developers.telnyx.com/docs/messaging/messages/advanced-opt-in-out
- url: https://developers.telnyx.com/docs/messaging/messages/alphanumeric-sender-id
- url: https://developers.telnyx.com/docs/messaging/messages/appointment-reminder
- url: https://developers.telnyx.com/docs/messaging/messages/chat-sdk-adapter
- url: https://developers.telnyx.com/docs/messaging/messages/configurable-spend-limits
- url: https://developers.telnyx.com/docs/messaging/messages/configuration-and-usage
- url: https://developers.telnyx.com/docs/messaging/messages/error-codes
- url: https://developers.telnyx.com/docs/messaging/messages/geomatch
- url: https://developers.telnyx.com/docs/messaging/messages/group-messaging
- url: https://developers.telnyx.com/docs/messaging/messages/hosted-sms
- url: https://developers.telnyx.com/docs/messaging/messages/hosted-sms/internal-transfer
- url: https://developers.telnyx.com/docs/messaging/messages/international-sms-compliance
- url: https://developers.telnyx.com/docs/messaging/messages/message-detail-records
- url: https://developers.telnyx.com/docs/messaging/messages/message-encoding
updated_at: 2026-12-15T16:16:51Z
---

# Telnyx Messaging API

*Part 1 of 2 — see also: [Part 2](telnyx-messaging-api--part-2.md)*

Comprehensive reference for Telnyx Messaging API capabilities including SMS/MMS sending, 2FA, appointment reminders, message encoding, sender ID management, opt-in/out handling, spend limits, group messaging, hosted SMS, international compliance, error handling, and the Chat SDK adapter. Covers configuration via Messaging Profiles, delivery tracking with MDRs, sender selection with Geomatch and Number Pool, and best practices for throttling, encoding, and compliance.

## Messaging Profiles

Messaging configuration is managed through **Messaging Profiles** assigned to one or more phone numbers. Profiles control webhooks, sender selection, spend limits, opt-in/out keywords, and auto-responses. Enable messaging on a number by assigning it to a profile. [Configuration and Usage](https://developers.telnyx.com/docs/messaging/messages/configuration-and-usage)

## Two-Factor Authentication (2FA)

Implement SMS-based 2FA using the Messaging API for OTP generation, delivery, and verification. Telnyx also offers a managed [Verify API](https://developers.telnyx.com/docs/identity/verify) for full OTP lifecycle handling — use it unless you need custom control. [2FA Guide](https://developers.telnyx.com/docs/messaging/messages/2fa)

Key steps:
- Generate a cryptographically secure 6-digit OTP using language-appropriate secure random functions
- Send via `POST /v2/messages` with an expiry of 3–5 minutes
- Store OTP with an attempt counter (max 3 attempts)
- Verify using constant-time comparison (e.g., `secrets.compare_digest`, `crypto.timingSafeEqual`, `hash_equals`)
- Rate limit: max 1 OTP request per 60 seconds per phone number
- Return identical responses regardless of number validity to prevent enumeration

## Appointment Reminders

Reduce no-shows with automated SMS reminders. [Appointment Reminders Guide](https://developers.telnyx.com/docs/messaging/messages/appointment-reminder)

- Send primary reminder 24 hours before (optional second reminder 2–3 hours prior for same-day)
- Only send between 9 AM–8 PM in the recipient's local timezone
- Handle CONFIRM/CANCEL replies via webhooks to update appointment status
- Track STOP/UNSUBSCRIBE in your database; cancel pending reminders for opted-out users
- Keep messages under 160 characters (single segment) when possible

## Message Encoding & Segments

SMS messages are encoded in 140-byte segments. [Message Encoding Guide](https://developers.telnyx.com/docs/messaging/messages/message-encoding)

| Encoding | Chars/segment (single) | Chars/segment (multi) | Trigger |
|----------|------------------------|-----------------------|---------|
| GSM-7 | 160 | 153 | Only GSM-7 characters |
| UTF-16 | 70 | 67 | Any non-GSM-7 char (emoji, curly quotes) |

A single non-GSM-7 character forces the entire message to UTF-16, roughly tripling cost. Enable [smart encoding](https://developers.telnyx.com/docs/messaging/messages/smart-encoding) to auto-replace Unicode characters. Max 10 segments per message.

## Alphanumeric Sender ID

Send SMS using a custom text identifier (1–11 chars, at least one letter) instead of a phone number. [Guide](https://developers.telnyx.com/docs/messaging/messages/alphanumeric-sender-id)

- One-way only — recipients cannot reply
- Not supported for US, Canada, or Puerto Rico (use long code or toll-free with fallback)
- Requires Level 2 account verification
- Starting in 2027, [US SMS Sender ID](https://developers.telnyx.com/docs/messaging/sms-sender-id) replaces alphanumeric sender for US destinations

## Sender Selection: Geomatch & Number Pool

[Geomatch](https://developers.telnyx.com/docs/messaging/messages/geomatch) automatically selects sender numbers matching the recipient's area code (NANP only — US, Canada, Caribbean). Requires [Number Pool](https://developers.telnyx.com/docs/messaging/messages/number-pool). [Sticky Sender](https://developers.telnyx.com/docs/messaging/messages/sticky-sender) maintains the same sender per recipient; when combined with Geomatch, sticky mapping takes priority. Configure via `number_pool_settings.geomatch` on your messaging profile.

## Group Messaging

Send group MMS to up to 8 recipients via `/v2/messages/group_mms`. [Guide](https://developers.telnyx.com/docs/messaging/messages/group-messaging)

- US and Canada destinations only; MMS rates apply per recipient
- Recipients reply to the group creating a multi-party conversation
- Inbound replies include a `cc` field listing all participants
- Requires v2 webhook version for inbound group messages

## Message Detail Records (MDRs)

Track message status, cost, and metadata via `GET /v2/messages/{id}`. [MDR Guide](https://developers.telnyx.com/docs/messaging/messages/message-detail-records)

**Outbound status flow:** `queued` → `sent` → `delivered` / `failed` / `gw_timeout` / `dlr_timeout`

Configure webhooks for `message.sent`, `message.delivered`, and `message.finalized` events instead of polling. Cost is calculated asynchronously — wait for `message.finalized` or retry retrieval after 5–10 seconds.

## Opt-In/Out Management

Telnyx handles standard keywords automatically at the profile level: `STOP`, `STOPALL`, `UNSTOP`, `START`, `CANCEL`, `END`, `QUIT`, `UNSUBSCRIBE`, `OPT OUT`/`OPTOUT`/`OPT-OUT`. [Advanced Guide](https://developers.telnyx.com/docs/messaging/messages/advanced-opt-in-out)

**Custom auto-responses** via `/v2/messaging_profiles/{id}/autoresp_configs` with operations: `start` (opt-in), `stop` (opt-out), `info` (HELP). Configure country-specific responses using ISO 3166-1 alpha-2 codes.

**AI opt-out detection** catches natural-language opt-outs ("please stop texting me"), billed at $0.002/classified message. Enable via `PATCH /v2/messaging_profiles/{id}` with `ai_opt_out_detection_enabled: true`. Only acts on high-confidence verdicts. [Toll-free](#limitations) numbers have a separate carrier-level opt-out system Telnyx cannot customize.

Webhook payloads include `autoresponse_type` (`STOP`, `START`, `HELP`) for real-time tracking.

## Spend Limits

Configure daily spending limits per messaging profile. [Guide](https://developers.telnyx.com/docs/messaging/messages/configurable-spend-limits)

Enable via `daily_spend_limit_enabled` and `daily_spend_limit` (USD string). When exceeded:
- HTTP 429 with error code `40333`
- Webhook `messaging-profile.spend-limit-reached`
- Email notification

Resets at midnight UTC. Increase the limit immediately for urgent messages (current spend carries over). Create separate profiles for transactional vs. marketing messages.

## Error Codes

Messaging errors fall into three categories. [Full Reference](https://developers.telnyx.com/docs/messaging/messages/error-codes)

| Category | Codes | Action |
|----------|-------|--------|
| Auto-retriable | `40006`, `40008` | Retry with exponential backoff |
| Retriable after fix | `40002`, `40005`, `40011`, `40016`–`40018`, `40318` | Reduce rate/review content, then retry |
| Temp hold | `40020`, `40320` | Wait 24h or until provisioning completes |
| Permanent | `40001`, `40003`, `40010`, `40300`, `40314`, `40322` | Fix root cause; do not retry |
| Config/compliance | `40010`, `40015`, `40019`, `40315`, `40329`, `40333` | Resolve issue, then resend |

Delivery errors appear in `message.finalized` webhooks in the `errors` array. Handle in code by inspecting error codes.

## Hosted SMS

Add messaging to phone numbers that stay with your current voice provider — no porting required. US numbers only. [Hosted SMS Guide](https://developers.telnyx.com/docs/messaging/messages/hosted-sms)

Process: Check eligibility → Create order → Verify ownership (SMS code) → Upload LOA + bill → Telnyx review (1–3 business days) → Number active. Voice service remains with your existing provider.

**Internal Transfer** moves messaging-enabled numbers between Telnyx accounts without carrier porting. Automatically detected; current owner has 72 hours to approve (auto-approved if no response). Existing 10DLC campaigns are removed and must be re-registered on the receiving account. [Guide](https://developers.telnyx.com/docs/messaging/messages/hosted-sms/internal-transfer)

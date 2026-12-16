---
title: 'Telnyx Messaging: Profiles, Redaction, RCS, and Webhooks'
summary: Reference guide for Telnyx messaging covering messaging profiles, SMS/MMS
  sending with number pooling and transcoding, message redaction, rate limiting, RCS
  rich messaging, and webhook handling for inbound and delivery events.
sources:
- url: https://developers.telnyx.com/docs/messaging/messages/message-redaction
- url: https://developers.telnyx.com/docs/messaging/messages/messaging-profiles-overview
- url: https://developers.telnyx.com/docs/messaging/messages/mm7-gateway
- url: https://developers.telnyx.com/docs/messaging/messages/mms-converter
- url: https://developers.telnyx.com/docs/messaging/messages/mms-transcoding
- url: https://developers.telnyx.com/docs/messaging/messages/number-pool
- url: https://developers.telnyx.com/docs/messaging/messages/phone-number-configuration
- url: https://developers.telnyx.com/docs/messaging/messages/rate-limiting
- url: https://developers.telnyx.com/docs/messaging/messages/rcs-ai-assistant
- url: https://developers.telnyx.com/docs/messaging/messages/rcs-capabilities
- url: https://developers.telnyx.com/docs/messaging/messages/rcs-deeplinks
- url: https://developers.telnyx.com/docs/messaging/messages/rcs-getting-started
- url: https://developers.telnyx.com/docs/messaging/messages/receive-message
- url: https://developers.telnyx.com/docs/messaging/messages/receiving-rcs-webhooks
- url: https://developers.telnyx.com/docs/messaging/messages/receiving-webhooks
updated_at: 2026-12-15T16:17:32Z
---

# Telnyx Messaging: Profiles, Redaction, RCS, and Webhooks

Reference guide for Telnyx messaging covering messaging profiles, SMS/MMS sending with number pooling and transcoding, message redaction, rate limiting, RCS rich messaging, and webhook handling for inbound and delivery events.

## Messaging Profiles
A messaging profile is the central configuration object for Telnyx messaging. It groups phone numbers, defines webhook URLs, and controls features like number pooling, smart encoding, MMS transcoding, spend limits, URL shortening, redaction, and MM7/RCS routing. Every phone number used for messaging must be assigned to a messaging profile. Create profiles via [POST /v2/messaging_profiles](https://developers.telnyx.com/docs/messaging/messages/messaging-profiles-overview) or the [Portal](https://portal.telnyx.com/#/app/messaging). Assign numbers via [PATCH /v2/messaging_phone_numbers/{number}](https://developers.telnyx.com/docs/messaging/messages/phone-number-configuration). US long codes require 10DLC registration; toll-free numbers require verification.

## Sending Messages
Send SMS/MMS via [POST /v2/messages](https://developers.telnyx.com/docs/messaging/messages/send-message) with `from`, `to`, `text`, and up to 10 `media_urls`. For automatic sender selection across pooled numbers, use [POST /v2/messages/number_pool](https://developers.telnyx.com/docs/messaging/messages/number-pool) with `messaging_profile_id` instead of `from`. Messages exceeding per-number rate limits queue automatically.

## MMS Conversion and Transcoding
**MMS Converter** (`mms_fall_back_to_sms`): when a destination cannot receive MMS, Telnyx converts to SMS with media URLs appended to the text body, each on its own line. **MMS Transcoding** (`mms_transcoding`): automatically resizes media to meet carrier limits — images to JPEG, videos to H.264 MP4; animated GIFs are not resized. The safe maximum across all carriers is 600 KB. See [MMS Media & Transcoding](https://developers.telnyx.com/docs/messaging/messages/mms-transcoding).

## Message Redaction
Redaction removes sensitive content from MDRs, webhooks, and reports while preserving delivery metadata (status, timestamps, cost, error codes). Organization-level allowlist activation is required — contact [support](https://support.telnyx.com/) first. Then configure per profile:

```
curl -X PATCH https://api.telnyx.com/v2/messaging_profiles/{profile_id} -d '{"redaction_enabled": true, "redaction_level": 2}'
```

Redacted fields: `text`/`original_text` become empty, MMS `subject` becomes empty, MMS `media` becomes an empty list, and the counterparty number (the `to` on outbound, the `from` on inbound) has its last four digits shown as `****`. The customer's own Telnyx number is never masked. Redaction applies at read time and is fixed at message creation.

Redaction levels control inbound webhooks: level `1` redacts only MDRs (webhooks stay full), level `2` (default) redacts both MDRs and inbound message webhooks. Delivery status webhooks are redacted at any level. See [Message Redaction](https://developers.telnyx.com/docs/messaging/messages/message-redaction).

## Rate Limiting and Queuing
Default account limits: SMS 50 MPS, MMS 15 MPS, RCS 1 MPS. Per-sender: Long Code 0.1 MPS, Toll-Free 20 MPS, Short Code 1000 MPS, Alphanumeric 0.1 MPS. US long-code throughput is campaign-based via 10DLC registration. Excess messages queue automatically (up to 4 hours, FIFO). When queues fill, error `40318` is returned. Implement client-side token-bucket rate limiting matching your sender type. See [Rate Limiting](https://developers.telnyx.com/docs/messaging/messages/rate-limiting).

## RCS Messaging
RCS delivers rich interactive messages (rich cards, carousels, suggested replies, read receipts) in the native messaging app. It requires agent registration and carrier approval. Send via [POST /v2/messages/rcs](https://developers.telnyx.com/docs/messaging/messages/rcs-getting-started) with `agent_id`, `messaging_profile_id`, `to`, and `agent_message.content_message`. Check recipient capabilities via [GET /v2/messaging/rcs/capabilities/{agent_id}/{number}](https://developers.telnyx.com/docs/messaging/messages/rcs-capabilities) or bulk (up to 100 numbers via POST /v2/messaging/rcs/bulk_capabilities).

Generate deeplinks via GET /v2/messages/rcs/deeplinks/{agent_id} for website buttons, QR codes, or email CTAs. Link an AI Assistant to a profile via `ai_assistant_id` for automated responses without custom webhook code.

RCS webhook payloads differ from SMS/MMS: text is nested in `payload.body.text`, media in `payload.body.user_file`, and location shares or suggestion replies appear in `payload.body.location` or `payload.body.suggestion_response`. A `message.read` event fires when a recipient opens the message.

## Receiving Webhooks
Telnyx sends webhooks for `message.received` (inbound), `message.sent` (accepted by carrier), and `message.finalized` (terminal delivery state). Webhook URL priority: per-request URL, then messaging profile URL.

Respond with `2xx` within 10 seconds. Telnyx retries once using the failover URL (up to 4 total attempts). Webhooks may be delivered multiple times — deduplicate using `data.id`. Handle out-of-order delivery using `data.occurred_at`.

Webhooks are signed with Ed25519. Each request includes `telnyx-signature-ed25519` and `telnyx-timestamp` headers; verify using your account's public key from the Portal and reject timestamps older than 5 minutes.

MMS media URLs expire after 30 days — download immediately. RCS inbound payloads place text in `payload.body.text` and media in `payload.body.user_file`. Webhook source IPs: `192.76.120.192/27`.

## Troubleshooting
- Redaction fields absent: organization is not on the allowlist — contact support.
- No webhooks: verify profile has `webhook_url`, number is assigned to the profile, endpoint is publicly reachable, and `192.76.120.192/27` is allowlisted.
- Duplicate deliveries: return 200 immediately, process asynchronously, deduplicate on `payload.id`.
- `40318` errors: queues full — implement client-side rate limiting.
- US long-code blocking: complete 10DLC registration.
- MM7 returns JSON not SOAP: stopped at edge router — verify Bearer token and `multipart/related` Content-Type with boundary.

---
title: 'Telnyx Messaging API: SMS, MMS, RCS, and Advanced Features'
summary: Guide covering Telnyx messaging capabilities including sending SMS/MMS/RCS,
  scheduling, smart encoding, SMS chunking, short codes, sticky sender, test mode,
  delivery tracking, error handling, URL shortening, and Zapier integration.
sources:
- url: https://developers.telnyx.com/docs/messaging/messages/schedule-message
- url: https://developers.telnyx.com/docs/messaging/messages/send-an-rcs-message
- url: https://developers.telnyx.com/docs/messaging/messages/send-message
- url: https://developers.telnyx.com/docs/messaging/messages/send-receive-mms
- url: https://developers.telnyx.com/docs/messaging/messages/short-code
- url: https://developers.telnyx.com/docs/messaging/messages/smart-encoding
- url: https://developers.telnyx.com/docs/messaging/messages/smil-template
- url: https://developers.telnyx.com/docs/messaging/messages/sms-chunking
- url: https://developers.telnyx.com/docs/messaging/messages/sticky-sender
- url: https://developers.telnyx.com/docs/messaging/messages/test-mode
- url: https://developers.telnyx.com/docs/messaging/messages/url-shortening
- url: https://developers.telnyx.com/docs/messaging/messages/zapier-integration
updated_at: 2026-12-15T16:18:06Z
---

# Telnyx Messaging API: SMS, MMS, RCS, and Advanced Features

*Part 1 of 2 — see also: [Part 2](telnyx-messaging-api-sms-mms-rcs-and-advanced-features--part-2.md)*

Guide covering Telnyx messaging capabilities including sending SMS/MMS/RCS, scheduling, smart encoding, SMS chunking, short codes, sticky sender, test mode, delivery tracking, error handling, URL shortening, and Zapier integration.

## Prerequisites

To use Telnyx messaging you need a [Telnyx account](https://telnyx.com/sign-up), a phone number assigned to a [messaging profile](https://portal.telnyx.com/#/app/messaging), and an [API key](https://portal.telnyx.com/#/app/api-keys). All phone numbers must be in [E.164 format](https://en.wikipedia.org/wiki/E.164) with a `+` prefix, country code, and no spaces or punctuation (e.g., `+15551234567`).

## Sending Messages

### SMS

Send immediately via `POST /v2/messages` with `from`, `to`, and `text`. A successful response returns `status: "queued"` with a message `id` for tracking. SDKs are available for Python, Node, Ruby, Go, Java, .NET, and PHP. MMS messages support `media_urls` and `subject` fields; media must be publicly accessible.

### MMS

Include `media_urls` (up to 10 publicly accessible HTTPS URLs) alongside `text`. Supported media: images (JPEG, PNG, GIF, BMP, WebP), video (MP4, 3GP), audio (MP3, AMR, WAV, OGG), and files (vCard, PDF), each up to 1 MB. Telnyx auto-transcodes oversized media. Inbound MMS arrives as webhooks with a `media` array; download attachments immediately since Telnyx-hosted URLs are ephemeral.

### RCS

Send rich interactive messages via `POST /v2/messages/rcs` using `agent_message.content_message`. Supports plain text, rich cards (media, title, action buttons), and carousels (2-10 cards). Each request accepts optional `sms_fallback` (with `from` and `text`) and `mms_fallback` (with `from`, `text`, `subject`, and `media_urls`) for non-RCS recipients. Requires a verified Google-approved [RCS agent](https://developers.telnyx.com/docs/messaging/messages/rcs-getting-started).

## Scheduling Messages

Add a `send_at` ISO 8601 UTC timestamp to a standard send request to schedule for future delivery. Constraints: at least 5 minutes and no more than 5 days in the future, accuracy within 1 minute, maximum 1 million scheduled messages. Retrieve with `GET /v2/messages/{id}` (accessible for last 10 days). Cancel with `DELETE /v2/messages/{id}` — requires `status: "scheduled"` and `send_at` more than 1 minute in the future; messages cannot be cancelled once sending begins. Use cases: appointment reminders, timezone-aware marketing, time-sensitive notifications.

## Encoding and Length

### Smart Encoding

Automatically replaces visually similar Unicode characters (curly quotes, em dashes, non-breaking spaces) with GSM-7 equivalents to keep messages in the more efficient 160-character-per-segment encoding rather than UTF-16's 70-character limit. SMS only (MMS/RCS use UTF-8). Enable at the messaging profile level or per-request via `encoding` parameter: `auto` (default), `gsm7` (force, fails on non-convertible chars like emoji), or `ucs2` (skip smart encoding). Response includes `smart_encoding` metadata with `final_encoding`, `segment_count`, and `replaced_character_count`.

### SMS Chunking

When a message exceeds the carrier segment limit (10 by default, up to 25 on some aggregator routes), it is rejected with error `40302`. Enable `auto_chunk_long_messages` in the messaging profile `features` to split long messages into independent chunks sent sequentially. Each chunk has its own ID and delivery receipt, linked via `parent_message_id` and `child_message_id`. Billed per chunk. MMS and RCS are not chunked.

## Sender Identity

### Short Codes

5- or 6-digit numbers for high-volume A2P messaging (up to 1,000 messages/second). Setup takes 8-12 weeks for carrier certification. Higher cost than long codes but offer highest throughput and carrier trust. Automatic STOP/HELP keyword handling managed by Telnyx. Suitable for alerts, 2FA, marketing campaigns, and emergency notifications. Most cost-effective for low volumes is 10DLC long code.

### Sticky Sender

Ensures the same phone number is used for all messages to a given recipient. Requires [Number Pool](https://developers.telnyx.com/docs/messaging/messages/number-pool). Enable via `number_pool_settings.sticky_sender` set to `true`. Mappings persist for 8 days of inactivity then reset; disabling clears all mappings. Combines with geomatch for local-area presence — geomatch selects a matching area code on first message, then sticky sender reuses it.

### Test Mode

A single per-account test number bypasses 10DLC campaign requirements, allowing sends to your verified phone number only. Enable via `PATCH /v2/phone_numbers/{id}/messaging` with `test_mode: true`. Messages always use templated content; group MMS is not supported. Disable with `test_mode: false`. The number must not be attached to a 10DLC campaign or hosted.

## Delivery Tracking

### Webhooks

Telnyx sends real-time events to the URL configured on your messaging profile. Messages progress through: `message.sent` (accepted by carrier), then `message.finalized` with `delivered`, `delivery_failed`, or `delivery_unconfirmed`. Not all carriers return delivery receipts. Also check status via `GET /v2/messages/{id}` (10-day window, then use an [MDR report](https://portal.telnyx.com/#/app/reporting/mdr)). Webhooks fire from `192.76.120.192/27` — use HTTPS and respond with `200` within 10 seconds.

### Delivery Failures

Failure codes in webhook `errors` array:

| Code | Meaning |
|------|---------|
| `30003` | Unreachable destination |
| `30004` | Message blocked by carrier |
| `30005` | Unknown destination |
| `30006` | Landline or unreachable number |
| `30007` | Carrier violation (content filtered) |
| `30008` | Destination capacity exceeded |

## Error Handling and Rate Limiting

Errors return structured JSON with `code`, `title`, and `detail`. Key HTTP statuses: `400` (bad request), `401` (unauthorized — check API key), `403` (forbidden — number unassigned or registration required), `404` (not found), `422` (validation), `429` (rate limited — retry after `retry-after` header), `500`/`503` (server error — retry with exponential backoff). Best practices: implement exponential backoff (1s, 2s, 4s, 8s) with jitter, set max retries (3-5), use a message queue (Redis, RabbitMQ, SQS), and monitor `x-ratelimit-remaining`.

## URL Shortening

Custom URL shortening replaces URLs from supported domains (bit.ly, tinyurl.com, t.co, and 15+ others) with branded short links on your custom domain. Enabled per messaging profile via `url_shortener_settings` with `domain`, `prefix`, `replace_blacklist_only` (set to `false` for all domains), and `send_webhooks` for click tracking. Requires contacting Telnyx sales for activation. Track engagement via [Message Engagement Reports](https://portal.telnyx.com).

## No-code Integration: Zapier

Connect Telnyx to 7,000+ apps via [Zapier](https://zapier.com/apps/telnyx/integrations) — ideal for simple automations, prototyping, and non-technical teams. Supports inbound triggers (Receive a Message) and actions (Send SMS), but not MMS media attachments or delivery status. Polling intervals: 15 minutes on free tier, 1 minute on Team/Company plans. For production or high-volume use, integrate the [Messaging API](https://developers.telnyx.com/docs/messaging/messages/send-message) directly.

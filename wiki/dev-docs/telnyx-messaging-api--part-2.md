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

*Part 2 of 2 — see also: [Part 1](telnyx-messaging-api--part-1.md)*

Comprehensive reference for Telnyx Messaging API capabilities including SMS/MMS sending, 2FA, appointment reminders, message encoding, sender ID management, opt-in/out handling, spend limits, group messaging, hosted SMS, international compliance, error handling, and the Chat SDK adapter. Covers configuration via Messaging Profiles, delivery tracking with MDRs, sender selection with Geomatch and Number Pool, and best practices for throttling, encoding, and compliance.

## International Compliance

International sending requires compliance with country-specific rules. [Guide](https://developers.telnyx.com/docs/messaging/messages/international-sms-compliance)

- **India:** DLT registration mandatory (entity, header, template approval)
- **France:** OACP sender ID registration required
- **Australia:** Sender ID registration with ACMA
- **Singapore:** SSIR registration (unregistered shows as "Likely-SCAM")
- **US/Canada:** Alphanumeric senders not supported — use [10DLC](https://developers.telnyx.com/docs/messaging/10dlc/quickstart), [toll-free](https://developers.telnyx.com/docs/messaging/toll-free-verification), or short code

GDPR/ePrivacy requires express opt-in, clear consent purpose, and easy opt-out. Send during business hours in the recipient's local time. Store consent records for 4+ years.

## Chat SDK Adapter

[@telnyx/chat-sdk-adapter](https://www.npmjs.com/package/@telnyx/chat-sdk-adapter) is the official adapter for the [Vercel Chat SDK](https://chat-sdk.dev/), enabling SMS/MMS bots in Next.js apps. [Guide](https://developers.telnyx.com/docs/messaging/messages/chat-sdk-adapter)

Install: `pnpm add @telnyx/chat-sdk-adapter chat @chat-adapter/state-memory`

Features: Ed25519-verified webhooks, outbound SMS/MMS, automatic MMS upgrade for attachments, rate-limit handling as `AdapterRateLimitError`. Thread ID format: `telnyx:<bot-number>:<user-number>`. No support for typing indicators, reactions, edits, or message history (use persistent Chat SDK state adapter).

## Throttling & Throughput

- US long codes: max 10 messages/minute per number; buy more long codes for higher throughput
- Default portal rate: 1 message/second (contact [sales@telnyx.com](mailto:sales@telnyx.com) for higher limits)
- Messages exceeding rate limits are queued (max 4-hour queue time, then rejected)
- [Rate Limiting Guide](https://developers.telnyx.com/docs/messaging/messages/rate-limiting)

## Related Resources

- [Messaging API Reference](https://developers.telnyx.com/docs/messaging/messages/send-message)
- [Verify API](https://developers.telnyx.com/docs/identity/verify) — managed OTP verification
- [10DLC Registration](https://developers.telnyx.com/docs/messaging/10dlc/quickstart)
- [Toll-Free Verification](https://developers.telnyx.com/docs/messaging/toll-free-verification)
- [Smart Encoding](https://developers.telnyx.com/docs/messaging/messages/smart-encoding)
- [Number Pool](https://developers.telnyx.com/docs/messaging/messages/number-pool)
- [Short Code Messaging](https://developers.telnyx.com/docs/messaging/messages/short-code)

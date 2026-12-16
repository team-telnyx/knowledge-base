---
title: WhatsApp Messaging, Calling, and Coexistence on Telnyx
summary: Unified guide to WhatsApp Business Platform integration on Telnyx covering
  embedded signup (standard and Tech Provider), WhatsApp coexistence with the Business
  app, template management, message sending across all message types, AI assistant
  conversation initiation, and WhatsApp Business Calling.
sources:
- url: https://developers.telnyx.com/docs/messaging/whatsapp/ai-assistant-conversations
- url: https://developers.telnyx.com/docs/messaging/whatsapp/business-calling
- url: https://developers.telnyx.com/docs/messaging/whatsapp/coexistence
- url: https://developers.telnyx.com/docs/messaging/whatsapp/coexistence/webhooks
- url: https://developers.telnyx.com/docs/messaging/whatsapp/embedded-signup
- url: https://developers.telnyx.com/docs/messaging/whatsapp/embedded-signup/tech-provider
- url: https://developers.telnyx.com/docs/messaging/whatsapp/manage-templates
- url: https://developers.telnyx.com/docs/messaging/whatsapp/quickstart
- url: https://developers.telnyx.com/docs/messaging/whatsapp/send-messages
updated_at: 2026-12-15T16:18:55Z
---

# WhatsApp Messaging, Calling, and Coexistence on Telnyx

*Part 1 of 3 — see also: [Part 2](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-2.md), [Part 3](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-3.md)*

Unified guide to WhatsApp Business Platform integration on Telnyx covering embedded signup (standard and Tech Provider), WhatsApp coexistence with the Business app, template management, message sending across all message types, AI assistant conversation initiation, and WhatsApp Business Calling.

## WhatsApp Messaging Overview

Telnyx provides WhatsApp Business Platform integration through Cloud API, enabling businesses to send messages, handle voice calls, manage coexistence with the WhatsApp Business app, initiate AI assistant conversations, and create approved message templates. All content is delivered through the [Telnyx API](https://api.telnyx.com).

## Getting Started

Prerequisites:
- Telnyx account above trial level with an API key
- Meta Business Manager account with admin access
- WhatsApp Business Account (WABA) connected via Embedded Signup
- Verified phone number added to your WABA

Complete [Embedded Signup](https://developers.telnyx.com/docs/messaging/whatsapp/embedded-signup) from Messaging Suite → WhatsApp Messaging in the [Telnyx Portal](https://portal.telnyx.com). The standard signup flow cannot register a number active in the WhatsApp Business app — use [coexistence](#whatsapp-coexistence) for that scenario.

## Embedded Signup

WhatsApp Embedded Signup connects a Meta business portfolio to Telnyx. The business completes Meta's signup window, then Telnyx provisions the WABA and phone numbers for Cloud API messaging.

### Standard Flow

Start from **Connect WhatsApp Business** in the Telnyx Portal. Meta's signup window handles Facebook login, portfolio/WABA selection, phone number entry, and verification via SMS or voice call.

For virtual numbers (VoIP/DID), Meta may not deliver SMS verification codes — use voice call verification instead. See [Meta's phone number requirements](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers/phone-numbers#business-phone-number-types).

### Tech Provider Flow

ISVs and SaaS platforms can embed Meta's onboarding into their own portal via two paths:

- **Hosted signup** — Generate a time-limited onboarding URL via `POST /v2/whatsapp/hosted_signups`. Telnyx handles code exchange, webhook subscription, credit line sharing, and number registration. Set `signup_type: "coexistence"` for numbers that must remain active in the Business app.
- **Custom integration** — Embed the Facebook JavaScript SDK with `FB.login()`, passing `extras.setup.solutionID` to link the WABA to Telnyx's Multi-Partner Solution.

Both paths require your Meta App to be linked to Telnyx via a partner invitation. Verify with `GET /v2/whatsapp/foreign_apps` and confirm `enabled: true`. Full SDK code samples in [Source 5](https://developers.telnyx.com/docs/messaging/whatsapp/embedded-signup/tech-provider).

### Provisioning States

Signup sessions progress through: `SUBSCRIBE_WEBHOOKS` → `ASSIGNED_USERS` → `SHARE_CREDIT_LINE` → `VERIFY_CREDIT_LINE` → `REGISTER_PHONE_NUMBER` → `ADD_WABA_TO_DB` → `ADD_PHONE_NUMBERS_TO_DB` → `COMPLETE`. The `status` field reports `INCOMPLETE`, `PENDING`, `SUCCESS`, or `FAILURE`. Check with `GET /v2/whatsapp/signup/{session_id}/status`.

Common failures: `SHARE_CREDIT_LINE` errors when the WABA already has a payment method or Meta's month-end close is running; `VERIFY_CREDIT_LINE` when the WABA still bills its own payment method; `SUBSCRIBE_WEBHOOKS` or `ASSIGNED_USERS` when the WABA was not shared with Telnyx.

### Signup Webhook

Telnyx sends a `whatsapp.waba_added` event when a signup session succeeds or fails. Configure the destination URL with `PATCH /v2/whatsapp/user_data`.

## WhatsApp Coexistence

[WhatsApp Coexistence](https://developers.telnyx.com/docs/messaging/whatsapp/coexistence) connects a phone number already active in the WhatsApp Business app to the Telnyx WhatsApp API. The business continues manual conversations in the app while automation sends messages through Telnyx. The Business app and Cloud API share the phone number but not billing or customer service window state.

### Prerequisites

- WhatsApp Business app version 2.24.17 or later
- Phone number registered in the Business app (do not deregister)
- Administrator access to the Meta business portfolio owning the number
- Use the coexistence option in Embedded Signup

### Onboarding Steps

1. In the Telnyx Portal, open Messaging Suite → WhatsApp Messaging, select **Add Account** or **Connect WhatsApp Business**, and tick **Enable WhatsApp Business App coexistence**
2. Sign in to Meta and connect the existing WhatsApp Business app
3. Enter the phone number and confirm the connection via a message from the Facebook Business Account (**Connect** → **Connect to the Business Platform**)
4. Choose **Share chats** (sync up to 6 months of history) or **Don't share chats**
5. Copy the verification code from the Business app and paste it into Meta's signup window
6. Configure webhook delivery via [Update WABA settings](/api-reference/whatsapp-business-accounts/update-waba-settings), including `account_update` in `webhook_events`
7. Assign the phone number to a messaging profile for `message.echo` and `message.received` events

### Coexistence States

After onboarding, the number enters `sync_pending` and advances through these states:

| State | Cloud API Sends | Description |
|---|---|---|
| `pending_onboarding` | Blocked | Signup started but not complete |
| `sync_pending` | Blocked | Onboarding complete, sync not started |
| `syncing` | Blocked | Meta synchronization in progress |
| `sync_complete` | Blocked | Sync done, activation finalizing |
| `active` | Allowed | Ready for Cloud API sends |
| `history_declined` | Blocked | Business declined history sharing |
| `sync_deadline_expired` | Blocked | Sync not initiated before 24h deadline |
| `offboarded` | Blocked | Meta offboarded the connection |
| `disconnected` | Blocked | Business disconnected Telnyx |

Meta allows synchronization only within 24 hours of completing onboarding. After that window, disconnect and re-do coexistence signup to start fresh. Check state with `GET /v2/whatsapp/phone_numbers/{phone_number}` or list phone numbers via `GET /v2/whatsapp/business_accounts/{waba_id}/phone_numbers`, which exposes `is_on_biz_app`, `coexistence_state`, and `sync_deadline` fields.

### Messaging Behavior

- Business app messages produce `message.echo` webhooks (treat as outbound activity)
- Business app messages do **not** open or extend the 24-hour customer service window
- Business app messages are free and do **not** create billing events
- Cloud API messages follow standard WhatsApp pricing and service window rules
- Coexistence webhooks are best-effort, not a complete archive

### Throughput and Limitations

Meta limits coexistence numbers to **20 Cloud API messages per second**. On excess, Meta returns error 130429; Telnyx reports the message as `failed` with code `40011`. See [Meta's Cloud API throughput](https://developers.facebook.com/documentation/business-messaging/whatsapp/throughput).

Key limitations: no group chats, broadcast lists, disappearing messages, view-once messages, live location, or voice/video calls via Cloud API while coexistence is enabled. Existing companion devices are unlinked during onboarding. Catalogs, orders, status, greetings, away messages, quick replies, labels, business profile, and channels remain in the Business app but are not synchronized to Cloud API.

### Disconnecting

Disconnect from the WhatsApp Business app: Settings → Account → Business Platform → Disconnect. Telnyx transitions the number to `disconnected`. Reconnect by completing coexistence signup again.

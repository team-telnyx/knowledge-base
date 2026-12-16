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

*Part 3 of 3 — see also: [Part 1](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-1.md), [Part 2](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-2.md)*

Unified guide to WhatsApp Business Platform integration on Telnyx covering embedded signup (standard and Tech Provider), WhatsApp coexistence with the Business app, template management, message sending across all message types, AI assistant conversation initiation, and WhatsApp Business Calling.

## AI Assistant Conversations

Start proactive WhatsApp conversations with an AI Assistant using `POST /v2/ai/assistants/{assistant_id}/chat/whatsapp`. The assistant picks an approved template, fills variables from your `content`, and Telnyx sends it. Customer replies land in the same conversation; the assistant answers free-form within the 24-hour window. Full details in [Source 1](https://developers.telnyx.com/docs/messaging/whatsapp/ai-assistant-conversations).

### Prerequisites

- Connected WhatsApp number on your account
- The assistant set as the AI assistant on the number's messaging profile (mismatched assistants are rejected)
- A `whatsapp_template` tool on the assistant with at least one approved template
- Data retention enabled and PII redaction disabled in the assistant's privacy settings

### Request Fields

| Field | Required | Description |
|---|---|---|
| `from` | Yes | Your WhatsApp number in E.164 format |
| `to` | Yes | Customer number (E.164) or business-scoped user ID |
| `content` | Yes | Instruction for the assistant, including template variable values |
| `conversation_metadata` | No | Stored on the conversation; `telnyx_` prefix and `assistant_id` key are reserved |

The response returns `conversation_id` and `message_id`. Track delivery via [messaging webhooks](https://developers.telnyx.com/docs/messaging/whatsapp/send-messages) and read messages with the [conversations API](/api-reference/conversations/get-conversation-messages).

### Error Responses

| Status | Meaning |
|---|---|
| 400 | Invalid/missing fields, reserved metadata key, invalid from/to, or assistant mismatch |
| 401 | Missing or invalid API key |
| 403 | Number not on account, or account inactive/blocked/unverified/messaging disabled |
| 404 | Assistant does not exist |
| 409 | Messaging profile disabled, or duplicate in-flight Idempotency-Key |
| 413 | Idempotency-Key with body > 256 KB |
| 422 | No template returned, template unavailable on WABA, privacy settings block storage, or Idempotency-Key reused with different body |
| 503 | Assistant unreachable, or send failed — retry |

## WhatsApp Business Calling

WhatsApp Business Calling lets you receive and place voice calls over WhatsApp using your Telnyx numbers. Calls route through your configured Voice API, SIP, or TeXML connection. With over 2 billion WhatsApp users, customers can call without leaving the app. Full details in [Source 2](https://developers.telnyx.com/docs/messaging/whatsapp/business-calling).

### How It Works

- **Inbound** — Calls route through your existing voice connection (Voice API, SIP, TeXML, or AI agent)
- **Outbound** — Use SIP URI: `<destination>@whatsapp-<your_telnyx_number_without_plus>.sip.telnyx.com`
- **On-net** — Calls route through Meta's network, not PSTN
- **Concurrency** — Meta allows up to 1,000 concurrent calls per business number

Outbound calling is not available for numbers in the US, Canada, Egypt, Vietnam, and Nigeria (Meta platform restriction).

### Prerequisites

- Telnyx account with API key
- WhatsApp Business Account connected via Embedded Signup
- Verified phone number added to WABA
- Voice connection (Voice API, SIP, or TeXML) configured in [Telnyx Portal](https://portal.telnyx.com)
- WABA daily messaging limit of at least 2,000 unique recipients

### Enabling and Disabling

Check: `GET /v2/whatsapp/phone_numbers/{phone_number}/calling_settings`. Enable: `PATCH` with `{ "enabled": true }`. Disable: set `enabled` to `false`.

### Outbound Calls

The WhatsApp user must grant calling permission before you can call them:

- **Permission request message** — Rate-limited to 1 request per 24 hours and 2 per 7 days per user
- **Callback permission** — User calls your business first, granting 7 days of temporary permission (requires "Allow Callbacks" enabled in Meta Business Suite)
- **Profile permission** — User enables calling from your WhatsApp Business Profile (permanent until revoked)

Temporary permissions last 7 days. After 2 consecutive unanswered outbound calls, WhatsApp sends a nudge notification; after 4 consecutive unanswered calls, calling permission is automatically revoked. Place calls via `POST /v2/calls` with `to` set to the SIP URI format.

## Webhooks and Delivery Tracking

Configure webhooks on your messaging profile to receive real-time delivery status. Key events:

- `message.sent` — WhatsApp accepted the message
- `message.finalized` — Message reached a final state (check `to[].status` for `delivered` or `delivery_failed`, and `errors` for failure details)
- `message.read` — Recipient read the message (when read receipts are enabled)

Initial API responses return `id` and `to[].status` (typically `queued`). Verify delivery through the [Telnyx Portal](https://portal.telnyx.com) (Messaging → Message Logs), webhook events, or the API response. [Verify webhook signatures](https://developers.telnyx.com/docs/development/api-fundamentals/webhooks/receiving-webhooks) before processing.

## Error Handling

Common WhatsApp errors return error code `40008`, covering template issues (pending, rejected, paused, disabled) and delivery failures. For AI assistant conversations, see the [status code table](#ai-assistant-conversations) above. For message download endpoints: 404 (not found), 429 (rate limited), 503 (fetch failed). General API errors are documented in the [Error Codes Reference](https://developers.telnyx.com/docs/development/api-fundamentals/api-errors).

## Next Steps

- [Quickstart: Send your first WhatsApp message end-to-end](https://developers.telnyx.com/docs/messaging/whatsapp/quickstart)
- [Review template approval best practices](https://support.telnyx.com/en/articles/13986483)
- [Explore the WhatsApp API reference](https://api.telnyx.com)
- [Handle inbound messages and delivery callbacks](https://developers.telnyx.com/docs/messaging/whatsapp/send-messages)

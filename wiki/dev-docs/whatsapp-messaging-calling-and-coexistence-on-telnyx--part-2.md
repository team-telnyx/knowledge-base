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

*Part 2 of 3 — see also: [Part 1](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-1.md), [Part 3](whatsapp-messaging-calling-and-coexistence-on-telnyx--part-3.md)*

Unified guide to WhatsApp Business Platform integration on Telnyx covering embedded signup (standard and Tech Provider), WhatsApp coexistence with the Business app, template management, message sending across all message types, AI assistant conversation initiation, and WhatsApp Business Calling.

## Coexistence Webhooks

WhatsApp Coexistence webhooks deliver customer-facing events for Business app messages and lifecycle changes. Return HTTP `2xx` promptly and [verify every webhook](https://developers.telnyx.com/docs/development/api-fundamentals/webhooks/receiving-webhooks).

### Event Summary

| Telnyx Event | Source (Meta) | Purpose |
|---|---|---|
| `message.echo` | `smb_message_echoes` | Mirrors a message sent from the Business app |
| `whatsapp.account.update` | `account_update` | Reports offboarding, reconnection, or partner removal |
| `message.received` (type: `edit`) | `messages` | Reports a user message edit (up to 15 min after original) |
| `message.received` (type: `revoke`) | `messages` | Reports a user message deletion (up to 2 days after original) |

Meta's `history` and `smb_app_state_sync` synchronization events are consumed internally and not delivered as customer webhooks.

### message.echo

Delivered to the messaging profile webhook assigned to the phone number (not the WABA webhook). Includes `origin: whatsapp_business_app` and `direction: outbound`. Non-billable, does not extend the customer service window. Deduplicate using `data.payload.id` or `data.payload.body.foreign_id`.

If the WABA `webhook_events` includes `messages`, each inbound message is delivered twice — once to the WABA webhook as `whatsapp.messages` and once to the messaging profile as `message.received`. Remove `messages` from `webhook_events` or process each message once. Full payload examples in [Source 4](https://developers.telnyx.com/docs/messaging/whatsapp/coexistence/webhooks).

### whatsapp.account.update

Inspect `data.payload.event` to determine the transition:

| Event | Expected State |
|---|---|
| `ACCOUNT_OFFBOARDED` | `offboarded` |
| `ACCOUNT_RECONNECTED` | `sync_pending` |
| `PARTNER_REMOVED` | `disconnected` |

Treat lifecycle events as idempotent — delayed or duplicate Meta events can arrive. Meta may include `disconnection_info` with `PARTNER_REMOVED`, but the customer webhook does not expose it; use `data.payload.event` as the signal.

### Message Edits and Revocations

Delivered via standard `message.received` events. Inspect `data.payload.body.type`: `edit` for text/media caption edits, `revoke` for deletions. The `original_message_id` field contains the Telnyx UUID when a mapping is available, or the original Meta `wamid` — treat as an opaque string. Keep unknown fields and enum values when storing payloads for forward compatibility.

## Message Templates

WhatsApp requires pre-approved templates for business-initiated conversations outside the 24-hour customer service window. Manage templates via the Telnyx Management API at `POST /v2/whatsapp/message_templates`. Full code samples in [Source 7](https://developers.telnyx.com/docs/messaging/whatsapp/manage-templates).

### Lifecycle

Templates progress: Created → `PENDING` → `APPROVED` or `REJECTED`. Approved templates can be `PAUSED` or `DISABLED`. Review typically takes 24–48 hours.

### Categories

| Category | Use Case | Opt-in Required | Pricing |
|---|---|---|---|
| `AUTHENTICATION` | OTP codes, login verification | No | Lowest |
| `UTILITY` | Order updates, shipping, alerts | Yes | Medium |
| `MARKETING` | Promotions, newsletters | Yes | Highest |

### Best Practices

- Set a display name for the phone number before submitting templates
- Always include sample values in the `example` field for templates with parameters (`{{1}}`, `{{2}}`, etc.)
- Complete your business profile (website, description, industry category)
- Edit rejected templates rather than recreating — Meta enforces a 30-day reuse restriction on names
- Use lowercase letters, numbers, and underscores only in template names; avoid `test`, `sample`, `demo`
- Choose the most specific category — Meta may reclassify miscategorized templates

### Media Headers

Templates with `IMAGE`, `VIDEO`, or `DOCUMENT` headers require a media handle as the sample, not a public URL. Upload the sample via `POST /v2/whatsapp/media/upload` (multipart/form-data; JPEG/PNG up to 5 MB, MP4 up to 16 MB, PDF up to 100 MB), then pass the returned `data.id` as `example.header_handle`. Passing a URL returns Meta error subcode 2388273.

## Sending Messages

All messages use `POST /v2/messages/whatsapp`. The `whatsapp_message` object's `type` field determines the content structure. Required fields: `from` (E.164 business number), `to` (E.164 recipient or BSUID), and `whatsapp_message`. Full code samples in [Source 9](https://developers.telnyx.com/docs/messaging/whatsapp/send-messages).

For Telnyx numbers, the messaging profile resolves automatically from the `from` number. For non-Telnyx numbers, pass `messaging_profile_id` or receive error `10004` (Invalid source number).

### Template Messages

Required to start conversations outside the 24-hour window. Reference by `name` and `language`, or by `template_id` (the Telnyx UUID from `GET /v2/whatsapp/message_templates`). Error code `40008` indicates the template is pending, rejected, paused, or disabled.

### Text Messages

Send within the 24-hour conversation window. Body must be 1–4096 bytes. Set `preview_url: true` to render link previews.

### Media Messages

Send images, videos, documents, audio, and stickers. Each media object requires exactly one of `link` (publicly accessible URL) or `id` (Meta media ID). Captions are optional (max 1024 bytes). Only one media type per message. Audio and stickers do not support captions.

### Downloading Inbound Media

Inbound media webhooks include a Telnyx-hosted `url` for direct download. If Telnyx could not pre-fetch, the media object contains a Meta `id` instead. Retrieve by `GET /v2/whatsapp/media/{phone_number}/{id}` — the response body is raw media bytes with the appropriate `Content-Type` header.

Error responses: 404 (phone number not found or media ID unresolvable), 429 (Meta rate limiting — retry after `Retry-After` header), 503 (Telnyx could not fetch from Meta).

### Interactive Messages

Supports: `button` (up to 3 quick replies), `cta_url`, `list` (selectable rows with sections), `location_request_message`, `carousel` (scrollable media cards), and `flow` (multi-screen forms). Button taps and list selections return the button/row `id` in inbound webhooks.

### Flows

WhatsApp Flows open multi-screen forms (sign-up, booking, intake) inside WhatsApp. Create the Flow in WhatsApp Manager first, then send with `interactive.type: "flow"`. Use `mode: "draft"` to test unpublished flows. Required parameters: `flow_message_version` (must be `3`), `flow_id` or `flow_name` (exactly one), `flow_cta` (1–20 chars, no emoji). Optional: `flow_token`, `flow_action` (`navigate` or `data_exchange`), `flow_action_payload`.

To start a Flow outside the 24-hour window, send an approved template with a flow button, passing `flow_token` and optional `flow_action_data` in the button component.

Flow responses arrive in `message.received` webhooks with submitted data in `body.interactive.nfm_reply.response_json` (JSON-encoded string including the original `flow_token`).

### Location and Contacts

Location messages pass latitude/longitude as strings (lat -90 to 90, lon -180 to 180). Contact messages support 1–257 contacts per message.

### Replies and Reactions

Include `context.message_id` to reply to a specific message. Send reactions (emoji) referencing a received message's ID.

### Business-Scoped User IDs (BSUIDs)

When users hide their numbers behind usernames, inbound messages include `body.from_user_id` (format: `US.` + country code, up to 128 alphanumeric chars). Reply by passing the BSUID as `to` from a number in the same portfolio. Authentication templates cannot be sent to BSUIDs (Meta error 131062).

### Callback Tracking

Use `biz_opaque_callback_data` to attach tracking data returned in delivery webhooks.

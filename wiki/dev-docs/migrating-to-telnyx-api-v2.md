---
title: Migrating to Telnyx API v2
summary: A guide to migrating Voice, Messaging, and Fax applications from older APIs
  to Telnyx API v2, covering authentication, webhook structure changes, signature
  validation, and endpoint updates.
sources:
- url: https://developers.telnyx.com/docs/development/migration/call-control-migration-guide
- url: https://developers.telnyx.com/docs/development/migration/messaging-migration-guide
- url: https://developers.telnyx.com/docs/development/migration/twilio-migration-guide
updated_at: 2026-12-15T16:42:40Z
---

# Migrating to Telnyx API v2

A guide to migrating Voice, Messaging, and Fax applications from older APIs to Telnyx API v2, covering authentication, webhook structure changes, signature validation, and endpoint updates.

## Overview

Migrating to Telnyx API v2 involves three shared changes across Voice, Messaging, and Fax services: new API v2 authentication, restructured webhooks with EdDSA signatures, and updated endpoint URLs. This page consolidates the migration guides for Voice (Call Control), Messaging (SMS/MMS), and Fax (from Twilio).

## API v2 Authentication

All API v2 services require a new API key generated in the Mission Control Portal under **Auth** → **Auth v2**.

![API Key View](/assets/images/voice_programmable-voice_voice-api-v2-migration-guide_portal-authentication-v2.png)

1. Click **Create Key** and confirm the secure-storage pop-up.
2. The key is displayed only once. After creation, you can disable or delete it from the Auth v2 page, which also shows creation and recent usage info.

This workflow is identical for Voice, Messaging, and Fax.

## Webhook Structure and Signature Validation

### Data Object and Event Naming

All API v2 webhooks now wrap their payload in a top-level `data` object. The old top-level `created_at` field (API v1) is renamed to `occurred_at`.

The `event_type` field changes from `snake_case` to `dot.case`:

| Service | v1 event_type | v2 event_type |
|---------|---------------|---------------|
| Voice | `call_answered` | `call.answered` |
| Voice | `speak_started` | `call.speak.started` |
| Messaging | `delivered` | `message.finalized` |
| Messaging | `sent` | `message.sent` |
| Fax | (n/a — Twilio) | `fax.receiving.started`, `fax.media.processing.started`, `fax.received`, `fax.failed` |

Events can contain multiple dots to indicate relationships (e.g. `call.speak.started`).

### Enabling v2 Webhooks

API v2 webhooks are not enabled by default:

- **Voice**: Update [Call Control Application](https://portal.telnyx.com/#/app/call-control/applications) settings
- **Messaging**: Update [Messaging Profile](https://portal.telnyx.com/#/app/messaging) settings
- **Fax**: Configure a webhook URL in the [Fax Application](https://portal.telnyx.com/#/app/fax/applications)

![API V2 Webhook](/assets/images/voice_programmable-voice_voice-api-v2-migration-guide_portal-voice-application-settings-api-v2.png)

![Messaging Webhook Version](/assets/images/mms-api-v2-migration-guide_messaging-profile-settings-api-v2.png)

### Webhook Signatures

API v1 used HMAC-SHA256 with the `X-Telnyx-Signature` header. API v2 uses [EdDSA](https://en.wikipedia.org/wiki/EdDSA) with a public-private key pair. The public key is available in the [Mission Control Portal](https://portal.telnyx.com/#/app/account/public-key).

The signature is computed by Base64-encoding the concatenation of the timestamp, a pipe character, and the JSON payload: `timestamp|payload`. The signature is sent in the `telnyx-signature-ed25519` header and the timestamp in the `telnyx-timestamp` header. Use your language's cryptographic libraries to verify — see the [Telnyx SDKs](/docs/development/sdk) for examples.

## Voice API Migration (Call Control)

The base URL changes to `https://api.telnyx.com/v2/`. Commands are otherwise identical, just at a new path:

- API v1 answer: `https://api.telnyx.com/calls/{call_control_id}/actions/answer`
- API v2 answer: `https://api.telnyx.com/v2/calls/{call_control_id}/actions/answer`

See the [Call Control API Reference](https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-commands-and-resources) and [quickstart guide](https://developers.telnyx.com/docs/voice/programmable-voice/sending-commands).

## Messaging API Migration (SMS/MMS)

The send endpoint moves from `https://sms.telnyx.com/messages` to `https://api.telnyx.com/v2/messages`.

See the [Messaging API Reference](https://developers.telnyx.com/api-reference/profiles/create-a-messaging-profile) and [quickstart guide](https://developers.telnyx.com/docs/messaging/messages/send-message).

## Fax API Migration (Twilio to Telnyx)

Telnyx offers a Fax API for migrating from Twilio's Programmable Fax (sunset December 17th). The main changes are authentication and the send endpoint.

### Account Configuration

In the [Mission Control Portal](https://portal.telnyx.com/) configure:

- A [Telnyx Portal Account](https://telnyx.com/sign-up)
- An [Outbound Voice Profile](https://portal.telnyx.com/#/app/outbound-profiles) (for outbound faxes)
- A [Fax Application](https://portal.telnyx.com/#/app/fax/applications)
- A [Phone Number](https://portal.telnyx.com/#/app/numbers/search-numbers) enabled with the Fax Application

Record your **API V2 Key**, Fax **Application ID** (`connection_id`), and **Phone Number** for use as `from`.

### Sending Faxes

Send a POST to `https://api.telnyx.com/v2/faxes` with parameters: `connection_id`, `to`, `from`, and `media_url` (a public PDF URL), using `Authorization: Bearer YOUR_API_KEY`. SDK equivalents exist in Python (`telnyx.Fax.create`), PHP, Node, Java, .NET, and Ruby. See the [Fax Quickstart](/docs/programmable-fax/quickstart).

### Receiving Faxes

Inbound faxes arrive via webhooks configured in the Fax Application. For local development, tunnel with [ngrok](https://ngrok.com/).

![TwiML Twilio Telnyx Conference Flow](/assets/images/twiml-conferencing-3.png)

### Fax Webhook Events

| Event | Description |
|-------|-------------|
| `fax.receiving.started` | Fax began transmitting to Telnyx |
| `fax.media.processing.started` | Telnyx received the fax, generating a PDF |
| `fax.received` | PDF ready; `media_url` is a signed AWS link (valid 10 min) |
| `fax.failed` | Transmission failed; check `failure_reason` in the payload |

## Quick Reference

| Step | Action |
|------|--------|
| 1 | Generate an API v2 key in [Auth v2](https://portal.telnyx.com/#/app/auth/v2) |
| 2 | Enable v2 webhooks in Voice, Messaging, or Fax application settings |
| 3 | Update endpoint URLs to use the `https://api.telnyx.com/v2/` base |
| 4 | Update webhook handlers: read from top-level `data`, use `occurred_at`, match `dot.case` event types |
| 5 | Replace HMAC-SHA256 validation with EdDSA verification using the [public key](https://portal.telnyx.com/#/app/account/public-key) and `telnyx-signature-ed25519` / `telnyx-timestamp` headers |

## References

- [Call Control API Reference](https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-commands-and-resources)
- [Messaging API Reference](https://developers.telnyx.com/api-reference/profiles/create-a-messaging-profile)
- [Fax Quickstart](/docs/programmable-fax/quickstart)
- [Telnyx SDKs](/docs/development/sdk)

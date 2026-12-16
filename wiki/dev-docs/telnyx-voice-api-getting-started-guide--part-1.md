---
title: Telnyx Voice API Getting Started Guide
summary: A comprehensive guide to building voice applications with the Telnyx Voice
  API, covering account setup, authentication, webhook configuration, outbound calling,
  call recordings, event handling, and regional considerations for European deployments.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-fundamentals
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-services-in-europe
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-webhooks
updated_at: 2026-12-15T16:22:36Z
---

# Telnyx Voice API Getting Started Guide

*Part 1 of 2 — see also: [Part 2](telnyx-voice-api-getting-started-guide--part-2.md)*

A comprehensive guide to building voice applications with the Telnyx Voice API, covering account setup, authentication, webhook configuration, outbound calling, call recordings, event handling, and regional considerations for European deployments.

## Overview

The Telnyx Voice API enables you to build applications that make and receive phone calls, support browser-based WebRTC calling, and integrate with AI assistants, speech recognition, and media streaming. This guide consolidates the core setup steps, webhook event handling, and regional deployment guidance.

## Prerequisites and Account Setup

Before calling the Voice API you need:
- A Telnyx account — follow the [account creation guide](/docs/account-setup/create-account).
- An API key — generate and store it using the [API key creation guide](/docs/development/api-fundamentals/create-api-keys).
- A public phone number — buy one via the [phone number purchase guide](/docs/numbers/phone-numbers/buy-phone-number).
- (Optional) A local webhook tunneling tool such as [ngrok](/docs/development/development-tools/ngrok-setup#ngrok) for development.

A Voice API Application defines how Telnyx handles calls to and from your numbers. Create one in the Mission Control Portal under **Real-Time Communication > Voice > Programmable Voice** and configure the following settings:

### Application Configuration Options
- **Application name**: user-assigned label.
- **Webhook URL**: destination for call events (must include `https`).
- **Webhook failover URL**: backup used after two consecutive delivery failures.
- **Webhook API version**: `1` or `2` (v2 recommended).
- **Anchor site**: routes media through the site with lowest round-trip time — set to a European anchor (Frankfurt, London, or Amsterdam) for European deployments.
- **Tags**: organizational labels.
- **Enable hang-up on timeout** and **Custom webhook timeout**: control webhook response windows.
- **DTMF type**: digit handling (RFC 2833 recommended).
- **Enable call cost**: receive billing-related webhooks.

### Inbound Configuration Options
- **SIP subdomain**: custom SIP address (e.g. `yourname.sip.telnyx.com`).
- **SIP subdomain receive settings**: restrict callers to your connections only.
- **Inbound channel limit**: max simultaneous inbound calls.
- **Enable SHAKEN/STIR headers**: caller-identity verification to reduce spoofing.
- **Codecs**: select supported audio/video formats.

### Outbound Configuration Options
- **Outbound voice profile**: routing and billing profile to associate.
- **Outbound channel limit**: max simultaneous outbound calls.

![Voice API Applications List](/assets/images/voice-api-apps-list.png)

## Making Your First Outbound Call

Use the `/v2/calls` endpoint with your API key, purchased number, destination, and the application's `connection_id` (Application ID):

For calls hosted in Europe, use the regional endpoint `https://api.telnyx.eu/v2/calls` to reduce latency. After pasting the example, remove any extra newlines.

```bash
curl --location 'https://api.telnyx.eu/v2/calls' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer YOUR_API_KEY' \
--data '{
   "to": "+18727726004",
   "from": "+18022455739",
   "connection_id": "1684641123236054244"
}'
```

### Example Webhook Sequence

When a call runs, Telnyx sends a series of events. The common envelope wraps a `data` object containing `record_type`, `event_type`, `id`, `occurred_at`, and a `payload` with call details, plus a `meta` object with `attempt` and `delivered_to`.

Key fields in `payload`:
- `call_control_id`: used to issue call control commands for this leg.
- `call_leg_id`: unique ID for correlating webhooks on a leg.
- `call_session_id`: shared across related legs (e.g. transfers).
- `connection_id`: Voice API connection used.
- `from` / `to`: caller/callee number or SIP URI.
- `direction`: `incoming` or `outgoing`.
- `state` / `hangup_cause` / `hangup_source`: call lifecycle details.
- `call_quality_stats`: MOS and jitter metrics reported at hangup.

Typical sequence:
1. `call.initiated` — a call leg is created via [Dial](/api-reference/call-commands/dial), [Transfer](/api-reference/call-commands/transfer-call), or an inbound call.
2. `call.answered` — the remote party picks up.
3. `call.hangup` — the call ends, with hangup cause and quality stats.

## Webhook Event Types

Webhooks are HTTP callbacks notifying your app of real-time call events. Delivery flows from the call event to your primary URL; on failure it falls back to the configured failover URL, if any.

### Call State Events
| Event | Description | Triggered by |
|-------|-------------|--------------|
| `call.initiated` | A new call leg has been created | [Dial](/api-reference/call-commands/dial), [Transfer](/api-reference/call-commands/transfer-call), or inbound call |
| `call.answered` | The call has been answered | [Answer](/api-reference/call-commands/answer-call), or remote pickup |
| `call.hold` | The call has been placed on hold | The call is held |
| `call.unhold` | The call has been taken off hold | The call is unheld |
| `call.hangup` | The call has ended | [Hangup](/api-reference/call-commands/hangup-call), Reject, or remote hangup |
| `call.bridged` | Two call legs have been connected | [Bridge](/api-reference/call-commands/bridge-calls), [Transfer](/api-reference/call-commands/transfer-call) |

### Audio, DTMF, and Recording Events
| Event | Description | Triggered by |
|-------|-------------|--------------|
| `call.playback.started` | Audio file playback has started | [Play audio](/api-reference/call-commands/play-audio-url) |
| `call.playback.ended` | Audio file playback has finished | Playback completes or [Stop playback](/api-reference/call-commands/stop-audio-playback) |
| `call.speak.started` | Text-to-speech playback has started | [Speak text](/api-reference/call-commands/speak-text) |
| `call.speak.ended` | Text-to-speech playback has finished | Speak completes |
| `call.dtmf.received` | A DTMF digit was received | Keypad press during [Gather](/api-reference/call-commands/gather-using-audio) |
| `call.gather.ended` | A gather operation has completed | Gather finishes |
| `call.recording.saved` | A call recording has been saved | [Recording stop](/api-reference/call-commands/recording-stop), or call ends while recording |

### AMD, Forking, Queue, Transcription, and Streaming Events
| Event | Description | Triggered by |
|-------|-------------|--------------|
| `call.machine.detection.ended` | Standard AMD determined human vs. machine | [Dial](/api-reference/call-commands/dial) with `answering_machine_detection` |
| `call.machine.greeting.ended` | Machine greeting finished (beep detected) | [Dial](/api-reference/call-commands/dial) with greeting detection |
| `call.machine.premium.detection.ended` | Premium AMD determined human vs. machine | [Dial](/api-reference/call-commands/dial) with premium AMD |
| `call.machine.premium.greeting.ended` | Premium AMD greeting/beep detection completed | [Dial](/api-reference/call-commands/dial) with premium AMD |
| `call.fork.started` | Media forking has started | [Forking start](/api-reference/call-commands/forking-start) |
| `call.fork.stopped` | Media forking has stopped | [Forking stop](/api-reference/call-commands/forking-stop) |
| `call.enqueued` | Call was placed in a queue | [Enqueue](/api-reference/call-commands/enqueue-call) |
| `call.dequeued` | Call was removed from a queue | Dequeue command or call ends |
| `call.transcription` | Real-time transcription data received | [Transcription start](/api-reference/call-commands/transcription-start) |
| `streaming.started` | Media streaming has started | [Streaming start](/api-reference/call-commands/streaming-start) |
| `streaming.stopped` | Media streaming has stopped | [Streaming stop](/api-reference/call-commands/streaming-stop) |
| `streaming.failed` | Media streaming failed; `failure_reason` indicates why | See [Stream failures](/docs/voice/programmable-voice/media-streaming#stream-failures) |

---
title: Telnyx Voice API Features
summary: Comprehensive guide to Telnyx Voice API capabilities including real-time
  media streaming, noise suppression, voice payments, call queueing, recording redaction,
  SIPREC, speech-to-text, recording storage, webhook handling, and TeXML-based call
  control.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/media-streaming
- url: https://developers.telnyx.com/docs/voice/programmable-voice/noise-suppression
- url: https://developers.telnyx.com/docs/voice/programmable-voice/pay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/queueing-calls
- url: https://developers.telnyx.com/docs/voice/programmable-voice/receiving-webhooks
- url: https://developers.telnyx.com/docs/voice/programmable-voice/recording-redaction
- url: https://developers.telnyx.com/docs/voice/programmable-voice/sending-commands
- url: https://developers.telnyx.com/docs/voice/programmable-voice/siprec-client
- url: https://developers.telnyx.com/docs/voice/programmable-voice/siprec-server
- url: https://developers.telnyx.com/docs/voice/programmable-voice/speech-to-text
- url: https://developers.telnyx.com/docs/voice/programmable-voice/storing-call-recordings
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-answering-machine
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-bin-dynamic
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-fundamentals
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-instruction-fetching
updated_at: 2026-12-15T16:23:34Z
---

# Telnyx Voice API Features

*Part 1 of 2 — see also: [Part 2](telnyx-voice-api-features--part-2.md)*

Comprehensive guide to Telnyx Voice API capabilities including real-time media streaming, noise suppression, voice payments, call queueing, recording redaction, SIPREC, speech-to-text, recording storage, webhook handling, and TeXML-based call control.

## Overview

The Telnyx Voice API provides programmable voice capabilities spanning real-time media streaming, noise suppression, voice payments, call queueing, recording, transcription, and TeXML-based call control. Commands are authenticated with Bearer API keys and targeted using `call_control_id`. Webhooks deliver call events to configured URLs with possible duplicates, out-of-order delivery, and retries.

## Real-Time Media Streaming

Media Streaming forks call audio to a WebSocket endpoint (`stream_url`) in real-time for sentiment analysis, AI integration, or transcription. Set `stream_track` to `inbound_track` (default), `outbound_track`, or `both_tracks`. Only one stream per call; requesting media forking replaces the WebSocket with an RTP connection.

WebSocket connections are signed with Ed25519 (same key as webhooks). Verify `telnyx-signature-ed25519` over `{telnyx-timestamp}|{stream_url}` using your account's public key from the [Mission Control Portal](https://portal.telnyx.com/#/app/api-keys). The connection flow sends `connected`, then `start` (with `media_format` containing encoding, sample_rate, channels), then `media` frames (base64 RTP payloads without headers), `dtmf` frames, and finally `stop`. The `streaming.started` and `streaming.stopped` webhooks bracket the session. Use `sequence_number` or `chunk` to reorder frames; `timestamp` is the RTP timestamp.

### Bidirectional Streaming

Set `stream_bidirectional_mode: "rtp"` to send media back to the call. Supported codecs: PCMU (8kHz, default), PCMA, G722, OPUS, AMR-WB, L16. The L16 codec reduces latency for AI platforms natively supporting linear PCM. One bidirectional RTP stream per call. Media files (base64 MP3) can also be sent via `media` events (max 1/sec, queued in order). Control with `clear`, `mark`, and `dtmf` messages.

### Reconnection and Failures

Reconnects are on by default; disable with `enable_reconnect: false`. Up to 4 attempts with ~30s total backoff. Reconnects reuse the same `stream_url` and are re-signed with a new `telnyx-timestamp`. Server-side close (codes 1000, 1007, 1008, 1011) or 4xx HTTP responses end the stream without retry. The `streaming.failed` webhook reports `connection_failed`, `disconnected`, `disconnected_no_reconnect`, or engine-specific errors.

## Noise Suppression

Improves audio quality and AI performance for Voice API and TeXML calls. The `direction` parameter is from Telnyx's perspective (not yours): `inbound` (audio Telnyx plays to remote), `outbound` (audio received from remote), `both`. For STT and streaming use `outbound` or `both`. Charged per direction.

Four engines: `Denoiser` (default), `DeepFilterNet` (full-band 48kHz, WebRTC), `Krisp` (speaker isolation), `AiCoustics` (STT-optimized). Config options: Krisp `model` and `suppression_level` (0–100); DeepFilterNet `attenuation_limit` (0–100) and `mode`; AiCoustics `enhancement_level` (0–1) and `voice_gain` (0.1–4).

## Pay Over Voice

Secure IVR-based payments (credit card or ACH debit) keeping card data out of recordings, transcriptions, and AI assistants. Payment Connectors store processor endpoints and auth credentials (AES-256 encrypted), managed via [Portal](https://portal.telnyx.com) or [Pay Connectors API](https://developers.telnyx.com/api-reference/pay-connectors/create-a-pay-connector).

![Payment Connectors list](/assets/images/voice-pay-connectors-list.png)

![Create Payment Connector](/assets/images/voice-pay-create-connector.png)

Start sessions via Voice API (`POST /v2/calls/{call_control_id}/actions/pay`), TeXML `<Pay>` verb, or AI Assistant Pay Tool. During sessions: recordings are muted, transcriptions silenced, DTMF suppressed from AI and webhooks, and `sensitive_dtmf` is set. Processors receive POST with payment details and return `charge_id` (charge) or `token_id` (tokenize), or `error_code`/`error_message`. Webhooks deliver `call.payment.progress` after each step and `call.payment.completed` at session end.

![Add Pay Tool](/assets/images/voice-pay-ai-assistant-tool.png)

## Call Queueing

Place calls in queues via `enqueue` with `queue_name`; existing queues append, new names create queues. Bridge agents using the `bridge` command with the `queue` parameter. Dequeue via hangup, bridging elsewhere, `max_wait_time_secs` expiry, or `leave_queue`. Empty queues are auto-garbage-collected. Webhooks notify enqueue and dequeue events.

## Receiving Webhooks

Delivered to primary then failover URLs. Order is not guaranteed; retries cause duplicates and out-of-order delivery. Use `command_id` to deduplicate within 60 seconds. Webhook fields include `call_control_id`, `call_leg_id`, `call_session_id`, `event_type`, and `from`/`to` numbers. See [Command Retries](https://developers.telnyx.com/docs/voice/programmable-voice/command-retries#synchronous-commands) for synchronous command handling.

## Sending Commands

Authenticated with `Authorization: Bearer YOUR_API_KEY`. Key commands and responses: Answer (`call.answered`), Dial (`call.initiated`, `call.answered`), Bridge (`call.bridged` for both legs), Hangup (`call.hangup`, `call.recording.saved`), Recording start/stop (`call.recording.saved`), Speak (`call.speak.started`, `call.speak.ended`), Transfer (`call.initiated`, `call.bridged`). HTTP status codes: 200 OK, 403 Forbidden, 404 Not Found, 422 Invalid Parameters.

## Recording Redaction

Silences PCI, PII, or PHI from recordings using Deepgram STT, charged at [their rate](https://telnyx.com/pricing/speech-to-text). Enable on Voice API commands (`redaction`/`record_redaction`), TeXML verbs (`redaction="pci,pii"`/`recordingRedaction`), or AI Assistants (`telephony_settings.recording_settings.redaction`). Redacted files delivered in `call.recording.saved` webhooks.

## SIPREC

Standard SIP-based call recording for compliance. The SRC client creates sessions to a Telnyx SRS. Create server connectors via `POST /v2/siprec_connectors`, start/stop with `siprec_start`/`siprec_stop` commands or `<Siprec>` TeXML verbs.

![Configure siprec server connection](/assets/images/siprec_server_portal.png)

Server setup: assign a SIP subdomain, configure the SRC to `sip:username@siprec.telnyx.com;secure=true` with `X-DestHost` header, and authenticate with `X-Auth-Token` (max 2 tokens per connection). Two `call.initiated` webhooks fire per session with custom SIP headers; both legs must be answered and recorded.

![SIPREC call flow](/assets/images/siprec_call_flow.png)

## Speech-to-Text

Multiple engines supported: Google (default), Telnyx, Deepgram, Azure, xAI, AssemblyAI, Speechmatics, Soniox, Parakeet, Cohere, Reson8, FishAudio, Humain. Start via `transcription_start` endpoint or `<Transcription>` TeXML verb. Webhooks deliver `call.transcription` events with `transcription_data` containing `transcript`, `confidence`, and `is_final`.

## Call Recording Storage

Default: Telnyx-owned S3 buckets with download URLs in `call.recording.saved` webhooks (10-minute expiry). Custom storage via `POST /v2/custom_storage_credentials/{call_control_application_id}` supports GCS (`backend: "gcs"`), S3, and Azure Blob. The webhook `recording_urls` field shows the destination path (`gs://`, `s3://`, or Azure HTTPS URL).

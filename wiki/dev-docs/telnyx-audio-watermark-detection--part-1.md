---
title: Telnyx Audio Watermark Detection
summary: The Telnyx audio watermark detection API identifies whether audio contains
  an inaudible watermark embedded by Telnyx text-to-speech models. It supports both
  HTTP (file-based) and WebSocket (streaming) interfaces, returning detection results
  with confidence levels per channel. The API detects only Telnyx TTS watermarks and
  cannot retrieve the watermark payload or originating organization.
sources:
- url: https://developers.telnyx.com/docs/voice/watermark-detection
- url: https://developers.telnyx.com/docs/voice/watermark-detection/errors
- url: https://developers.telnyx.com/docs/voice/watermark-detection/websocket
updated_at: 2026-12-15T16:26:32Z
---

# Telnyx Audio Watermark Detection

*Part 1 of 2 — see also: [Part 2](telnyx-audio-watermark-detection--part-2.md)*

The Telnyx audio watermark detection API identifies whether audio contains an inaudible watermark embedded by Telnyx text-to-speech models. It supports both HTTP (file-based) and WebSocket (streaming) interfaces, returning detection results with confidence levels per channel. The API detects only Telnyx TTS watermarks and cannot retrieve the watermark payload or originating organization.

## Overview

Supported Telnyx text-to-speech models embed an inaudible watermark in synthesized speech. The detection API reads audio and answers whether it contains a Telnyx TTS watermark, along with a confidence level. It does not return watermark payloads or organization identifiers. A `false` result does not prove the audio is human-generated.

| Interface | Endpoint | Use it for |
|-----------|----------|------------|
| HTTP | `POST https://api.telnyx.com/v2/audio_watermark_detections` | Recorded files up to 100 MB / 60 min per channel |
| WebSocket | `wss://api.telnyx.com/v2/audio_watermark_detections/stream` | Live or streaming audio |

Detection targets only Telnyx watermarks. Speech from other TTS services, third-party voices via Telnyx, or Telnyx models without watermarks will return `watermark_detected: false`.

## HTTP Quickstart

Upload audio as `multipart/form-data` with a `file` part:

```bash
curl https://api.telnyx.com/v2/audio_watermark_detections \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -F file=@call-recording.wav
```

Response:

```json
{
  "data": {
    "record_type": "audio_watermark_detection",
    "id": "257ef836-7f93-49e2-b282-b49289463a68",
    "watermark_detected": true,
    "confidence": "high",
    "channels": [
      { "channel": 0, "watermark_detected": false },
      { "channel": 1, "watermark_detected": true }
    ],
    "audio": {
      "duration_millis": 20280,
      "sample_rate": 16000,
      "format": "wav",
      "channels": 2
    },
    "created_at": "2026-12-04T14:50:25.200Z"
  }
}
```

Requests are synchronous. Set HTTP client timeout to at least 120 seconds for long recordings.

## Reading Results

| Field | Description |
|-------|-------------|
| `watermark_detected` | `true` if detected on at least one channel |
| `confidence` | `high`, `medium`, or `low` — reliability indicator |
| `channels` | Per-channel results in order |
| `audio` | Metadata: duration, sample rate, format, channel count |
| `id` | Detection ID; not stored, include when contacting support |

A `true` result is rarely wrong due to checksum validation. A `false` result means no watermark was read — the audio may still be synthetic or compressed too heavily.

### Confidence Levels

When a watermark is detected, `confidence` reflects the best channel. Otherwise it reflects the least certain channel.

| Value | Detected: true | Detected: false |
|-------|----------------|-----------------|
| `high` | Read directly | No watermark in 20+ seconds or silence |
| `medium` | Read after wider search | No watermark in under 20 seconds |
| `low` | Not used | Signs of watermark but unreadable; or less than 2 seconds |

Treat `false` with `low` as inconclusive.

### Channels

Each channel is analyzed independently. In call recordings with one channel per leg, `channels` identifies which leg carried Telnyx TTS. Send separate channels when available — a mono mix masks the watermark.

## Detection Factors

Effective detection requires several seconds of synthesized speech.

| Audio | 8s | 12s | 20s |
|------|-----|------|------|
| TTS output | ~85% | ~88% | ~93% |
| After phone call + 8kHz MP3 | ~72% | ~87% | ~92% |

- Low-bitrate codecs (AMR-NB <=7.95 kbit/s, Opus <=8 kbit/s, MP3 <=16 kbit/s) remove the watermark.
- Edited audio may fail even if components are individually watermarked.
- Repeated prompts reduce reliability — freshly synthesized utterances read better.
- Less than 2 seconds of audio cannot be read.

## Supported Audio

| | HTTP | WebSocket |
|-|------|-----------|
| Formats | WAV (PCM, µ-law, A-law, float), MP3, FLAC, OGG, AIFF | Raw `l16`, `mulaw`, `alaw` |
| Sample Rate | 8–48 kHz native; others resampled | 8000–48000 Hz |
| Channels | Up to 8 | Up to 2, interleaved |
| Size | Up to 100 MB | 65,536 bytes per frame |
| Duration | Up to 60 min/channel | 590s/session, up to 60 min total |

AAC/M4A and video containers are unsupported. Convert first:

```bash
ffmpeg -i input.m4a output.wav
```

## WebSocket Streaming

Endpoint: `wss://api.telnyx.com/v2/audio_watermark_detections/stream`

### Authentication

Send API key via header:

```
Authorization: Bearer YOUR_API_KEY
```

For browsers, use subprotocols instead:

```javascript
const encoded = btoa(apiKey).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
const ws = new WebSocket(
  "wss://api.telnyx.com/v2/audio_watermark_detections/stream?format=mulaw&sample_rate=8000",
  ["telnyx-auth-ws", `base64url.bearer.telnyx.${encoded}`]
);
ws.binaryType = "arraybuffer";
```

Never expose API keys in client-side code; proxy streams through your server when needed.

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `sample_rate` | integer | Required | 8000–48000 Hz |
| `format` | string | `l16` | `l16`, `mulaw`, or `alaw` |
| `channels` | integer | `1` | 1 or 2 |

### Session Flow

1. Open WebSocket with query parameters.
2. Send audio as binary frames (raw samples, interleaved). Max 65,536 bytes per frame. 20 ms frames recommended.
3. Receive `detection` messages as watermarks are found.
4. Send `{"type": "end_of_stream"}` when finished.
5. Server sends `summary`, then closes with code `1000`.

### Messages

**Detection** — sent once per channel where watermark is found, as soon as detected:

```json
{ "type": "detection", "channel": 0, "watermark_detected": true, "detected_at_millis": 4000 }
```

Each channel is first checked after 4 seconds, then approximately every 2 seconds thereafter.

**Summary** — sent after `end_of_stream` or session limit. Contains the same data as HTTP response.

### Session Limits

Sessions limited to 590 seconds or 60 minutes of audio. Server sends `summary`, then a `max_session_duration` error frame, and closes with `1008`.

## Errors

HTTP errors use standard Telnyx format with `errors` array containing stable `code` and `title` fields. `detail` is human-readable only.

### HTTP Error Codes

| Status | Code | Title | Cause |
|--------|------|-------|-------|
| 400 | `10015` | Bad Request | Invalid multipart/form-data |
| 401 | `10009` | Authentication failed | Missing/invalid API key |
| 403 | `10038` | Feature not permitted | Account level restriction |
| 413 | `37001` | Audio file too large | Exceeds 100 MB |
| 413 | `37002` | Audio too long | Exceeds 60 min/channel |
| 415 | `37003` | Unsupported format | Invalid file type or >8 channels |
| 422 | `10004` | Missing parameter | No `file` part |
| 422 | `37004` | Invalid audio | Empty/no audio |
| 422 | `37005` | Data locality mismatch | Organization region not served |
| 429 | `10011` | Too many requests | Rate limited |
| 500 | `10007` | Unexpected error | Retry; contact support if persists |
| 503 | `37006` | Service unavailable | Retry after `Retry-After` header |

### WebSocket Errors

| Code | Close Code | Cause |
|------|------------|-------|
| `invalid_params` | 1008 | Missing/unsupported query params |
| `max_session_duration` | 1008 | Session/audio limit reached |
| `internal_error` | 1011 | Retry after reconnecting |
| `overloaded` | 1013 | Reconnect with exponential backoff |
| `chunk_too_large` | None | Frame dropped; session continues |
| `decode_error` | None | Frame dropped; session continues |
| `unsupported_message` | None | Frame dropped; session continues |

### Close Codes

| Code | Reason | Action |
|------|--------|--------|
| 1000 | `end_of_stream` | None |
| 1008 | `invalid_params` | Fix params |
| 1008 | `max_session_duration` | Open new session for remaining audio |
| 1011 | `internal_error` | Reconnect |
| 1013 | `overloaded` | Exponential backoff |

Unexpected closes (e.g., 1001, 1012) require reconnection with exponential backoff.

## Limits and Access

- Audio held in memory only; not stored.
- Pretrial and everroam accounts cannot access the API (returns 403).
- When detection is busy, requests fail with 503 and include `Retry-After`.

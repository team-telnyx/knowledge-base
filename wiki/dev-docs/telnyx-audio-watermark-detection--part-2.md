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

*Part 2 of 2 — see also: [Part 1](telnyx-audio-watermark-detection--part-1.md)*

The Telnyx audio watermark detection API identifies whether audio contains an inaudible watermark embedded by Telnyx text-to-speech models. It supports both HTTP (file-based) and WebSocket (streaming) interfaces, returning detection results with confidence levels per channel. The API detects only Telnyx TTS watermarks and cannot retrieve the watermark payload or originating organization.

## Next Steps

- Streaming detection: Detect watermark in live streams.
- Telnyx Audio Watermark Detection Errors: Detailed error codes and recovery procedures.

Refer to the [HTTP API reference](https://api-reference/audio-watermark-detection/detect-the-telnyx-tts-watermark-in-an-audio-file) and [WebSocket API reference](https://api-reference/websockets/detect-the-telnyx-tts-watermark-over-websocket) for full schemas.

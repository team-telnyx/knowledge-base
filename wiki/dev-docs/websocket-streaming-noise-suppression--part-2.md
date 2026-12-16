---
title: WebSocket Streaming Noise Suppression
summary: Denoise raw PCM audio by streaming it over a WebSocket connection to Telnyx
  and receiving the same audio back with background noise removed. The service runs
  AI noise suppression on Telnyx infrastructure, is independent of any call, and can
  be used with any audio source, for example before sending audio to a speech-to-text
  engine. In-call noise suppression for live Voice API or TeXML calls is covered separately.
sources:
- url: https://developers.telnyx.com/docs/voice/noise-suppression/websocket-streaming
- url: https://developers.telnyx.com/docs/voice/noise-suppression/websocket-streaming/examples
updated_at: 2026-12-15T16:22:21Z
---

# WebSocket Streaming Noise Suppression

*Part 2 of 3 — see also: [Part 1](websocket-streaming-noise-suppression--part-1.md), [Part 3](websocket-streaming-noise-suppression--part-3.md)*

Denoise raw PCM audio by streaming it over a WebSocket connection to Telnyx and receiving the same audio back with background noise removed. The service runs AI noise suppression on Telnyx infrastructure, is independent of any call, and can be used with any audio source, for example before sending audio to a speech-to-text engine. In-call noise suppression for live Voice API or TeXML calls is covered separately.

## Errors

### HTTP Errors (Handshake)

| Code | Cause |
|------|-------|
| 400 | `sample_rate` or `channels` is not a valid non-negative integer |
| 401 | Missing or invalid API key |
| 503 | The server is restarting and does not accept new sessions. Reconnect with backoff. |

### Error Messages

The server sends errors as JSON text frames:

```json
{
  "type": "error",
  "code": "invalid_params",
  "message": "unsupported sample_rate 96000 (supported: 8000-48000 Hz)"
}
```

`code` is a stable identifier. `message` is a human-readable description; do not parse it.

### Error Codes

| Error code | Close code | Cause |
|------------|------------|-------|
| `invalid_params` | 1008 | A query parameter has an unsupported value: `format`, `sample_rate`, `channels`, `model`, or `quality`. |
| `max_session_duration` | 1008 | The session reached the 590-second limit. The server returns the remaining audio before it closes. |
| `session_error` | 1011 | The server could not start the noise suppression session. |
| `processing_error` | 1011 | The noise suppression engine failed. |
| `encode_error` | 1011 | The server could not encode the denoised audio. |
| `server_shutdown` | 1001 | The server is restarting, for example during a deploy. The server returns the remaining audio before it closes. |
| `max_connections` | 1013 | The server has too many open sessions. Try again later. |
| `overloaded` | 1013 | The server is overloaded and does not accept new sessions. Try again later. |
| `chunk_too_large` | None, the session continues | The binary frame is larger than 65,536 bytes. The server drops the chunk. |
| `decode_error` | None, the session continues | The frame length is not a whole number of samples. The server drops the chunk. |
| `unsupported_message` | None, the session continues | The server does not recognize the text frame. The only supported text frame is `end_of_stream`. |

### Close Codes

When the server closes the connection, the close frame reason is the error code. Before every close that the server makes with a code other than `1000`, including at the session limit, it sends the matching error message. A close caused by a network failure comes without an error message.

| Close code | Reason | What to do |
|------------|--------|---------|
| 1000 | `end_of_stream` | Nothing. Normal end: the server returned all audio after your `end_of_stream`. |
| 1001 | `server_shutdown` | The server is restarting. Reconnect with backoff. |
| 1008 | `invalid_params` | A query parameter has an unsupported value. Fix the parameter before you reconnect. |
| 1008 | `max_session_duration` | The session reached the 590-second limit. Reconnect to continue. |
| 1011 | `session_error`, `processing_error`, `encode_error` | Server error. Reconnect and try again. |
| 1013 | `max_connections`, `overloaded` | The service is busy and does not accept new sessions. Open sessions continue. Reconnect after a short wait. |

### Reconnecting

Close code `1001` and HTTP `503` mean that the server is restarting, for example during a deploy. Close codes `1011` (server error) and `1013` (service busy) are also temporary. None of these are errors in your request. Reconnect with exponential backoff; the new session goes to a healthy server. The new session starts empty: the service keeps no state between connections. Audio that you sent after the server started to close is not returned. For a live stream, continue with new audio on the new connection. For a file, send the file again.

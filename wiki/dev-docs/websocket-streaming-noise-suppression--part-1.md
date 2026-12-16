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

*Part 1 of 3 — see also: [Part 2](websocket-streaming-noise-suppression--part-2.md), [Part 3](websocket-streaming-noise-suppression--part-3.md)*

Denoise raw PCM audio by streaming it over a WebSocket connection to Telnyx and receiving the same audio back with background noise removed. The service runs AI noise suppression on Telnyx infrastructure, is independent of any call, and can be used with any audio source, for example before sending audio to a speech-to-text engine. In-call noise suppression for live Voice API or TeXML calls is covered separately.

## Endpoint

`wss://api.telnyx.com/v2/noise_suppression`

## Authentication

Send your API key in the `Authorization` header of the WebSocket upgrade request:

```
Authorization: Bearer YOUR_API_KEY
```

A request without valid credentials fails with HTTP `401` before the WebSocket opens.

## Connection Lifecycle

### Handshake

Set all options as query parameters on the upgrade request. You cannot change them during the session.

```
GET /v2/noise_suppression?format=l16&sample_rate=16000&channels=1 HTTP/1.1
Host: api.telnyx.com
Upgrade: websocket
Connection: Upgrade
Authorization: Bearer YOUR_API_KEY
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
```

### Streaming

Send audio as binary frames. For each binary frame you send, the server returns exactly one message: a binary frame with denoised audio, or a text frame with a JSON error.

```
Client → Server  binary: 640 bytes (20 ms)
Client ← Server  binary: 640 bytes denoised
Client → Server  binary: 640 bytes (20 ms)
Client ← Server  binary: 640 bytes denoised
```

### End of Stream

When you have no more audio, send this text frame:

```json
{"type": "end_of_stream"}
```

The server then returns all remaining audio, including the audio held back by the model's processing delay, as one final binary frame, then closes the connection with close code `1000`. Keep reading until you receive the close frame.

```
Client → Server  text:   {"type":"end_of_stream"}
Client ← Server  binary: remaining denoised audio
Client ← Server  close:  1000 end_of_stream
```

Always send `end_of_stream` before you stop. If you close the WebSocket without it, the server cannot send the remaining audio and the end of your stream is lost.

## Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | string | `l16` | Audio encoding. `l16` or `f32le`. Used for both input and output. |
| `sample_rate` | integer | `16000` | Sample rate in Hz. Any integer from `8000` to `48000`. Used for both input and output. See Sample Rates. |
| `channels` | integer | `1` | Number of channels. Only `1` (mono) is supported. |
| `model` | string | `rook` | Noise suppression model. `rook`, `quail`, or `quail-vf`. See Models. |
| `quality` | string or number | `balanced` | Enhancement strength. See Quality. |

An unsupported value closes the connection with an `invalid_params` error and close code `1008`. See Errors.

## Sample Rates

The service accepts any integer sample rate from `8000` to `48000` Hz. A value outside that range closes the connection with an `invalid_params` error and close code `1008`. The output uses the same sample rate as the input.

Use the native sample rate of your audio. Send telephony and PSTN (narrowband) audio at `8000`.

Do not upsample 8 kHz audio to a higher rate. The full-band model treats the missing upper band as noise and lowers the speech level by about 14 dB.

## Models

You select the model family with `model`. The service selects the model variant that matches your `sample_rate`.

| `model` | Use for | `8000` | `8001` to `16000` | `16001` to `48000` |
|---------|---------|--------|-------------------|--------------------|
| `rook` (default) | Audio for human listeners | 8 kHz model | 16 kHz model | 48 kHz model |
| `quail` | Audio for speech-to-text | 8 kHz model | 16 kHz model | 16 kHz model |
| `quail-vf` | Audio for voice AI or speech-to-text with background speakers | 16 kHz model | 16 kHz model | 16 kHz model |

`quail-vf` uses the 16 kHz model at every sample rate. Above `16000`, `quail` also uses the 16 kHz model. The output keeps your sample rate, but its audio bandwidth is limited to the 16 kHz model's bandwidth (8 kHz).

`quail-vf` (Quail Voice Focus) keeps the primary speaker and removes background speakers as well as noise. Use it when other voices near the caller, such as a TV or people in the room, would otherwise reach the voice agent or speech-to-text engine.

## Quality

`quality` sets the enhancement strength: how much noise the model removes.

| Value | Enhancement strength |
|-------|----------------------|
| A number from `0.0` to `1.0` | The given strength. `0.0` is the lightest processing, `1.0` is the strongest. |
| `low_latency` | `0.5`. Lighter processing. The name is kept for compatibility. |
| `balanced` | `0.8`. The default. |
| `high_quality` | `1.0`. The strongest processing. |

Any other value, for example `1.5` or `max`, closes the connection with an `invalid_params` error.

## Audio Format

Audio is raw mono PCM with no container and no header. Do not send WAV headers. Strip the header and send only the sample data.

| `format` | Sample type | Bytes per sample | Byte order |
|----------|-------------|------------------|------------|
| `l16` | 16-bit signed integer | 2 | little-endian |
| `f32le` | 32-bit float, range -1.0 to 1.0 | 4 | little-endian |

The output uses the same `format` and `sample_rate` as the input.

`l16` is little-endian. This is different from the big-endian L16 of RTP (RFC 3551). Byte-swap RTP payloads before you send them.

## Chunk Size

- Each binary frame must contain a whole number of samples: a multiple of 2 bytes for `l16`, a multiple of 4 bytes for `f32le`.
- The maximum binary frame size is **65,536 bytes**.
- 20 ms chunks are a good default. At 16 kHz `l16`, 20 ms is 640 bytes. At 8 kHz `l16`, 20 ms is 320 bytes.

## Buffering and Latency

The model processes audio in fixed-size internal frames, and it has a short processing delay. The server keeps input that does not fill a complete frame and processes it together with your next chunk. As a result:

- A response can be smaller or larger than the matching request. It can also be an **empty** binary frame. Ignore empty frames.
- The output starts with the model's processing delay. The first samples you receive correspond to that delay, not to your first input samples.
- When you send `end_of_stream`, the server returns all of the audio that it still holds. The total output is your input length plus the processing delay.

## Session Duration

Sessions are limited to 590 seconds (just under 10 minutes). Reconnect to continue longer streams.

At the limit, the server returns the remaining audio, sends a `max_session_duration` error message, and closes the connection with code `1008`. You do not lose audio. To end with a normal close (`1000`) instead, send `end_of_stream` before the limit and then open a new connection for the rest of the stream.

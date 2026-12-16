---
title: Telnyx WebSocket TTS API
summary: The Telnyx WebSocket text-to-speech API streams text to wss://api.telnyx.com/v2/text-to-speech/speech?voice=Provider.Model.VoiceId
  and returns synthesized audio incrementally. After a required space handshake, send
  text segments (optionally flush partial sentences) and consume audio, final, and
  error frames until isFinal.
sources:
- url: https://developers.telnyx.com/docs/voice/tts/websocket-streaming/errors
- url: https://developers.telnyx.com/docs/voice/tts/websocket-streaming/examples
- url: https://developers.telnyx.com/docs/voice/tts/websocket-streaming/messages
updated_at: 2026-12-15T16:25:41Z
---

# Telnyx WebSocket TTS API

The Telnyx WebSocket text-to-speech API streams text to wss://api.telnyx.com/v2/text-to-speech/speech?voice=Provider.Model.VoiceId and returns synthesized audio incrementally. After a required space handshake, send text segments (optionally flush partial sentences) and consume audio, final, and error frames until isFinal.

## Overview
Telnyx offers a WebSocket-based text-to-speech streaming API at `wss://api.telnyx.com/v2/text-to-speech/speech?voice=Provider.Model.VoiceId`. Pass an `Authorization: Bearer <API_KEY>` header during the upgrade. The connection lets you stream text and receive synthesized audio incrementally. See Voice Settings for provider-specific configuration.

## Client → Server Messages
All client messages are JSON text frames:
- Text frame: `{"text": "..."}` — text to synthesize. Send `" "` (single space) as the first frame to handshake, and `""` (empty) to signal end-of-sequence.
- `voice_settings`: provider-specific voice config. Only honored in the handshake frame.
- `flush`: when `true`, immediately synthesizes buffered text without waiting for a sentence boundary.
- `force`: when `true`, stops the current synthesis worker and starts a new one; the original handshake is replayed. Use for barge-in/interruption.

Message sequence:
1. Handshake (required first): `{"text": " "}``
2. Text (one or more): `{"text": "Hello, welcome to Telnyx."}``
3. Flush (optional): `{"text": "incomplete fragment", "flush": true}``
4. Interrupt (optional): `{"force": true}``
5. End of sequence: `{"text": ""}``

## Server → Client Messages
- Audio chunk (complete sentence): `{"audio": "<base64>", "text": "...", "isFinal": false, "cached": false, "timeToFirstAudioFrameMs": 245}`. The `timeToFirstAudioFrameMs` field appears only on the first chunk.
- Streamed audio chunk: providers such as Telnyx Qwen3TTS, Minimax, Resemble, and Inworld deliver audio incrementally — `{"audio": "<base64>", "text": null, "isFinal": false, "cached": false}`. For these providers the text-bearing chunk returns `audio: null`; collect audio bytes from the streamed frames. For AWS Polly and Azure, audio is in the `audio` field of the regular chunk.
- Final frame: `{"audio": null, "text": "", "isFinal": true}` — synthesis complete. The connection stays open.
- Error frame: `{"error": "..."}` — the connection closes shortly after.

## Example: Basic Streaming (Python)
```python
import json, base64, websockets

async def tts_stream():
    url = "wss://api.telnyx.com/v2/text-to-speech/speech?voice=Minimax.speech-2.8-turbo.English_radiant_girl"
    headers = {"Authorization": "Bearer YOUR_API_KEY"}
    async with websockets.connect(url, additional_headers=headers) as ws:
        await ws.send(json.dumps({"text": " "}))            # handshake
        await ws.send(json.dumps({"text": "Hello from Telnyx TTS."}))
        await ws.send(json.dumps({"text": ""}))              # end of input
        chunks = []
        async for message in ws:
            data = json.loads(message)
            if data.get("error"):
                print(data["error"]); break
            if data.get("audio"):
                chunks.append(base64.b64decode(data["audio"]))
            if data.get("isFinal"):
                break
        open("output.mp3", "wb").write(b"".join(chunks))

# asyncio.run(tts_stream())
```
Send each text segment as its own `{"text": "..."}` frame. End with `{"text": ""}` to flush remaining audio. Consume frames until `isFinal`.

## Advanced Patterns
- Conversational / barge-in: send text, wait for audio, then `{"force": true}` to interrupt and start new synthesis (handshake replays automatically), followed by new `{"text": "..."}` segments.
- LLM token streaming: stream tokens directly as `{"text": "<token>"}`. The server buffers and synthesizes at sentence boundaries. Markdown in LLM output (headers, bold, italics, code blocks, links) is automatically stripped before synthesis. End with `{"text": ""}` to flush.

## Errors and Troubleshooting
Handshake (HTTP upgrade) errors:
- 400 — invalid parameters: unsupported provider, missing fields, or invalid voice format. Use the `Provider.Model.VoiceId` format (e.g., `Telnyx.KokoroTTS.af_heart`).
- 401 — missing or invalid API key. Send `Authorization: Bearer <key>`.
- 403 — Ultra model restricted on the public WebSocket endpoint; use the [REST API](https://developers.telnyx.com/docs/voice/tts/rest-api) instead.
- 403 — cloned voice restricted; the organization requires identity verification for cloned voices. Complete L2 verification in the [Telnyx Portal](https://portal.telnyx.com).

Runtime errors arrive as `{"error": "<message>"}` and close the connection soon after:
- `"Error in audio response"` — the TTS provider returned an error during synthesis.
- `"Error in remaining audio response"` — provider error while synthesizing buffered text during connection close.

Troubleshooting:
- Connection rejected (400) → invalid voice format → use `Provider.Model.VoiceId`.
- Connection rejected (401) → missing auth → add Authorization header.
- No audio after connecting → missing handshake → send `{"text": " "}` first.
- `audio` is `null` → expected for streamed providers → collect audio from streamed frames.
- Text sent but no response → sentence buffering → send more text, use `flush: true`, or end with punctuation.
- Ultra not working on WebSocket → intentional restriction → use REST API.
- Cloned voice rejected → identity verification required → complete L2 in the portal.

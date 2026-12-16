---
title: Telnyx WebSocket Speech-to-Text Streaming
summary: Connect to Telnyx's real-time speech-to-text WebSocket API using query parameters
  for engine, model, audio format, and features like interim results, redaction, and
  keyword boosting. Binary audio frames are streamed from client to server, and JSON
  responses return partial and final transcripts with confidence scores.
sources:
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/examples
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/audio-formats
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/end-of-turn
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/endpointing
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/engines-and-models
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/interim-results
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/keyword-boosting
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/language
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/noise-suppression
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/parameters/redaction
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/pricing
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/production-patterns
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/responses
updated_at: 2026-12-15T16:24:45Z
---

# Telnyx WebSocket Speech-to-Text Streaming

Connect to Telnyx's real-time speech-to-text WebSocket API using query parameters for engine, model, audio format, and features like interim results, redaction, and keyword boosting. Binary audio frames are streamed from client to server, and JSON responses return partial and final transcripts with confidence scores.

## Connection

Connect to `wss://api.telnyx.com/v2/speech-to-text/transcription` and pass all configuration as query string parameters. Authentication uses a Bearer token. All parameters are locked at connection time and cannot be changed mid-session.

Supported engines include Deepgram (default), Telnyx, Google, Azure, xAI, AssemblyAI, Speechmatics, Soniox, Parakeet, Cohere, Reson8, Humain, FishAudio, and community engines. Community engines require an `api_key_ref` pointing to an integration secret.

## Engines and Models

Set via `transcription_engine` and `model` parameters. Deepgram defaults to `nova-3` with variants like `nova-3-medical`, `nova-2`, `flux`, and `flux-multi`. Other engines have fixed defaults: Telnyx uses Whisper, Google uses `latest_long`, Azure uses `azure/fast`, xAI uses `xai/grok-stt`, and so on. See Engines and Models for the full table.

## Audio Formats

Set via `input_format`. Container formats (mp3, webm, wav, flac, ogg) are self-describing — the server reads the sample rate from headers. Raw formats (linear16, linear32, mulaw, alaw, opus, amr_nb, amr_wb, g729, speex) require an explicit `sample_rate` parameter. Audio is sent as binary WebSocket frames — no base64 or JSON wrapping. Chunk size recommendation: 2048–8192 bytes.

Engine compatibility varies. `linear16` works universally. Flux drops support for mp3, flac, webm_opus, amr_nb, amr_wb, g729, and speex. Reson8 and FishAudio accept raw formats only. See Audio Formats for the complete compatibility matrix.

## Language

BCP-47 language code, default `en-US`. Pass `multi` (or aliases `auto`/`auto_detect`) for automatic language detection on supporting engines. Some engines like Soniox, Parakeet, and AssemblyAI auto-detect regardless of the parameter. Cohere only accepts `ar` or `en`. See Language for per-engine language support.

## Interim Results

Set `interim_results=true` to receive partial (non-final) transcripts as speech is processed. Default is `false` (final-only). Partials have `confidence: 0.0` — only meaningful on final results. Supported by Deepgram, Speechmatics, Soniox, and FishAudio.

## Endpointing

Controls silence duration before finalizing an utterance. Default 100 ms. Supported by Deepgram, xAI, Google, Speechmatics, and Soniox. Soniox requires 500–3000 ms. Set to `false` to disable. See Endpointing.

## End-of-Turn Detection (Flux only)

Deepgram Flux uses confidence-based turn detection. `eot_threshold` (0.5–0.9) triggers EndOfTurn. Optional `eager_eot_threshold` (0.3–0.9) triggers speculative early response, cancelled by TurnResumed if speech resumes. `eot_timeout_ms` (500–10000) forces EndOfTurn after max silence. See End-of-Turn Detection for profiles.

## Keyword Boosting

Two parameters: `keyterm` (Nova-3, Flux, FishAudio) — comma-separated terms without intensifiers. `keywords` (Nova legacy) — terms with intensity scores like `Telnyx:2`. See Keyword Boosting.

## Redaction (Deepgram only)

Replaces sensitive data in transcripts. Values: `pci` (credit cards), `ssn` (Social Security numbers), `numbers` (all numeric sequences). Comma-separated for multiple. Applies to final and interim results. See Redaction.

## Noise Suppression

Raw audio formats only (linear16, linear32). Set `noise_suppression=true`. Unsupported engines return error 40009. See Noise Suppression.

## Messages

### Client to Server

Binary frames carry raw audio bytes. JSON text frames carry control messages:

- `Finalize` — flush buffer, force final transcript (Deepgram only)
- `CloseStream` — end session gracefully (Deepgram, Speechmatics, Soniox)
- `KeepAlive` — reset idle timeout (Deepgram only)

### Server to Client

All responses are JSON text frames with:

- `transcript` (string, always)
- `is_final` (boolean, always)
- `speech_final` (boolean, Deepgram — speaker stopped)
- `confidence` (float 0.0–1.0, when available)
- `utterance_end` (boolean, Deepgram — silence boundary)

Errors include an `errors` array with `code`, `title`, `detail`, and `source.parameter`.

## Examples

### Python

```python
import asyncio, json, websockets
async def transcribe():
    url = ("wss://api.telnyx.com/v2/speech-to-text/transcription"
           "?transcription_engine=Deepgram&model=nova-3&input_format=wav&interim_results=true")
    headers = {"Authorization": "Bearer YOUR_API_KEY"}
    async with websockets.connect(url, additional_headers=headers) as ws:
        async def listen():
            async for message in ws:
                data = json.loads(message)
                prefix = "FINAL" if data.get("is_final") else "partial"
                print(f"[{prefix}] {data.get('transcript', '')}")
        listener = asyncio.create_task(listen())
        with open("audio.wav", "rb") as f:
            while chunk := f.read(4096):
                await ws.send(chunk)
                await asyncio.sleep(0.05)
        await asyncio.sleep(3)
        await ws.send(json.dumps({"type": "CloseStream"}))
        listener.cancel()
asyncio.run(transcribe())
```

### JavaScript

```javascript
const WebSocket = require("ws"), fs = require("fs");
const url = new URL("wss://api.telnyx.com/v2/speech-to-text/transcription");
url.searchParams.set("transcription_engine", "Deepgram");
url.searchParams.set("model", "nova-3");
url.searchParams.set("input_format", "wav");
url.searchParams.set("interim_results", "true");
const ws = new WebSocket(url.toString(), {
  headers: { Authorization: "Bearer YOUR_API_KEY" },
});
ws.on("open", () => {
  const audio = fs.readFileSync("audio.wav");
  for (let i = 0; i < audio.length; i += 4096) {
    ws.send(audio.slice(i, i + 4096));
  }
  setTimeout(() => {
    ws.send(JSON.stringify({ type: "CloseStream" }));
    ws.close();
  }, 3000);
});
ws.on("message", (data) => {
  const msg = JSON.parse(data);
  const prefix = msg.is_final ? "FINAL" : "partial";
  console.log(`[${prefix}] ${msg.transcript || ""}`);
});
```

## Production Patterns

### Connection Recovery

Treat sessions as disposable. Reconnect on network failure, server close, idle timeout, and restart. Retry with bounded exponential backoff (250ms → 500ms → 1s → 2s → 5s max) plus 0–500ms jitter. Fix parameter/auth errors before retrying.

### Audio Buffering

Buffer at the producer boundary. Use 2048–8192 byte chunks, cap buffer at 5–10 seconds, pause or drop stale audio under backpressure. For live audio, dropping stale data is preferred over late delivery.

### Shutdown

Drain the audio queue, send `CloseStream`, wait for final transcripts, then close the socket. Set a timeout — if finals don\'t arrive, close and mark as incomplete.

## Pricing

Pricing varies by engine and model. FishAudio `fish/transcribe-stream-2` was free until December 31, 2026. Contact sales or check the [pricing page](https://telnyx.com/pricing/speech-to-text) for current rates.

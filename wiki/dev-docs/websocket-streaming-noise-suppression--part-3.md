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

*Part 3 of 3 — see also: [Part 1](websocket-streaming-noise-suppression--part-1.md), [Part 2](websocket-streaming-noise-suppression--part-2.md)*

Denoise raw PCM audio by streaming it over a WebSocket connection to Telnyx and receiving the same audio back with background noise removed. The service runs AI noise suppression on Telnyx infrastructure, is independent of any call, and can be used with any audio source, for example before sending audio to a speech-to-text engine. In-call noise suppression for live Voice API or TeXML calls is covered separately.

## Examples

Complete Python and Node.js code that denoises a WAV file is linked under the source documents; the approach is summarised here.

### Prerequisites

- A Telnyx API key.
- A mono 16-bit PCM WAV file with a sample rate from 8 kHz to 48 kHz. To convert a file with `ffmpeg`:

```bash
ffmpeg -i input.mp3 -ac 1 -ar 16000 -c:a pcm_s16le noisy.wav
```

For telephony audio, use `-ar 8000`. Do not upsample 8 kHz audio to a higher rate.

### How the Examples Work

1. Read the sample rate from the WAV header.
2. Connect with `format=l16`, the same `sample_rate`, and `channels=1`.
3. Send the audio in 20 ms binary chunks, then send `{"type": "end_of_stream"}`.
4. Read messages until the server closes the connection. Keep the binary frames and print JSON errors.
5. On close `1000`, write the denoised audio to `denoised.wav`.
6. On close `1001`, `1011`, or `1013`, or HTTP `503`, the failure is temporary. Wait, then send the file again on a new connection, with exponential backoff. Any other close is an error.

The examples send the whole file in one session, so they suit files shorter than 590 seconds. A longer file reaches the session limit and closes with `1008`. Split longer audio into parts and send each part in its own session.

### Python Example

```python Python
# pip install websockets
import asyncio
import contextlib
import json
import wave

import websockets

API_KEY = "YOUR_API_KEY"
INPUT_FILE = "noisy.wav"
OUTPUT_FILE = "denoised.wav"
URL = "wss://api.telnyx.com/v2/noise_suppression"

# Temporary failures: server restart, server error, server busy.
RETRY_CLOSE_CODES = {1001, 1011, 1013}

class Retryable(Exception):
    """A temporary failure (see RETRY_CLOSE_CODES, or HTTP 503). Try again."""

async def denoise_once(pcm, sample_rate):
    chunk_bytes = sample_rate // 50 * 2  # 20 ms
    url = f"{URL}?format=l16&sample_rate={sample_rate}&channels=1"
    headers = {"Authorization": f"Bearer {API_KEY}"}
    output = bytearray()

    try:
        async with websockets.connect(url, additional_headers=headers) as ws:
            async def send():
                for i in range(0, len(pcm), chunk_bytes):
                    await ws.send(pcm[i:i + chunk_bytes])
                await ws.send(json.dumps({"type": "end_of_stream"}))

            sender = asyncio.create_task(send())
            try:
                async for message in ws:
                    if isinstance(message, bytes):
                        output.extend(message)  # empty frames add nothing
                    else:
                        print("Error:", json.loads(message))
            except websockets.ConnectionClosedError:
                pass  # the close code is checked below
            finally:
                sender.cancel()
                with contextlib.suppress(asyncio.CancelledError, websockets.ConnectionClosed):
                    await sender
            if ws.close_code in RETRY_CLOSE_CODES:
                raise Retryable(f"closed with {ws.close_code} {ws.close_reason}")
            if ws.close_code != 1000:
                raise RuntimeError(f"closed with {ws.close_code} {ws.close_reason}")
    except websockets.InvalidStatus as e:
        if e.response.status_code == 503:  # server is draining
            raise Retryable("service unavailable") from e
        raise
    return bytes(output)

async def denoise():
    with wave.open(INPUT_FILE, "rb") as wav:
        if wav.getsampwidth() != 2 or wav.getnchannels() != 1:
            raise ValueError("Input must be mono 16-bit PCM")
        sample_rate = wav.getframerate()
        pcm = wav.readframes(wav.getnframes())

    for attempt in range(5):
        try:
            output = await denoise_once(pcm, sample_rate)
            break
        except Retryable as e:
            if attempt == 4:
                raise RuntimeError("service unavailable after 5 attempts") from e
            print(f"{e}, retrying")
            await asyncio.sleep(2 ** attempt)

    with wave.open(OUTPUT_FILE, "wb") as out:
        out.setnchannels(1)
        out.setsampwidth(2)
        out.setframerate(sample_rate)
        out.writeframes(output)
    print(f"Wrote {len(output)} bytes to {OUTPUT_FILE}")

asyncio.run(denoise())
```

### Node.js Example

```javascript Node.js
// npm install ws
const fs = require("fs");
const WebSocket = require("ws");

const API_KEY = "YOUR_API_KEY";
const INPUT_FILE = "noisy.wav";
const OUTPUT_FILE = "denoised.wav";
const URL = "wss://api.telnyx.com/v2/noise_suppression";

// Find the "fmt " and "data" chunks of a PCM WAV file.
function readWav(path) {
  const buf = fs.readFileSync(path);
  let fmt;
  let data;
  for (let pos = 12; pos + 8 <= buf.length; ) {
    const id = buf.toString("ascii", pos, pos + 4);
    const size = buf.readUInt32LE(pos + 4);
    if (id === "fmt ") fmt = buf.subarray(pos + 8, pos + 8 + size);
    if (id === "data") data = buf.subarray(pos + 8, pos + 8 + size);
    pos += 8 + size + (size % 2);
  }
  if (fmt.readUInt16LE(14) !== 16 || fmt.readUInt16LE(2) !== 1) {
    throw new Error("Input must be mono 16-bit PCM");
  }
  return { sampleRate: fmt.readUInt32LE(4), pcm: data };
}

function writeWav(path, pcm, sampleRate) {
  const header = Buffer.alloc(44);
  header.write("RIFF", 0);
  header.writeUInt32LE(36 + pcm.length, 4);
  header.write("WAVEfmt ", 8);
  header.writeUInt32LE(16, 16);
  header.writeUInt16LE(1, 20);
  header.writeUInt16LE(1, 22); // mono
  header.writeUInt32LE(sampleRate, 24);
  header.writeUInt32LE(sampleRate * 2, 28);
  header.writeUInt16LE(2, 32);
  header.writeUInt16LE(16, 34);
  header.write("data", 36);
  header.writeUInt32LE(pcm.length, 40);
  fs.writeFileSync(path, Buffer.concat([header, pcm]));
}

// Temporary failures: server restart, server error, server busy.
const RETRY_CLOSE_CODES = [1001, 1011, 1013];

// Resolves with the denoised audio. Rejects with err.retryable = true on a
// temporary failure (RETRY_CLOSE_CODES or HTTP 503).
function denoiseOnce(pcm, sampleRate) {
  const chunkBytes = Math.floor(sampleRate / 50) * 2; // 20 ms
  return new Promise((resolve, reject) => {
    const ws = new WebSocket(
      `${URL}?format=l16&sample_rate=${sampleRate}&channels=1`,
      { headers: { Authorization: `Bearer ${API_KEY}` } },
    );
    const output = [];

    ws.on("open", () => {
      for (let i = 0; i < pcm.length; i += chunkBytes) {
        ws.send(pcm.subarray(i, i + chunkBytes));
      }
      ws.send(JSON.stringify({ type: "end_of_stream" }));
    });

    ws.on("message", (data, isBinary) => {
      if (isBinary) output.push(data); // empty frames add nothing
      else console.error("Error:", JSON.parse(data));
    });

    ws.on("unexpected-response", (req, res) => {
      const err = new Error(`HTTP ${res.statusCode}`);
      err.retryable = res.statusCode === 503; // server is draining
      reject(err);
      req.destroy();
    });

    // 1000: all audio returned. RETRY_CLOSE_CODES: try again.
    ws.on("close", (code, reason) => {
      if (code === 1000) return resolve(Buffer.concat(output));
      const err = new Error(`Closed with ${code} ${reason}`);
      err.retryable = RETRY_CLOSE_CODES.includes(code);
      reject(err);
    });

    ws.on("error", reject);
  });
}

async function main() {
  const { sampleRate, pcm } = readWav(INPUT_FILE);
  for (let attempt = 0; ; attempt += 1) {
    try {
      const denoised = await denoiseOnce(pcm, sampleRate);
      writeWav(OUTPUT_FILE, denoised, sampleRate);
      console.log(`Wrote ${denoised.length} bytes to ${OUTPUT_FILE}`);
      return;
    } catch (err) {
      if (!err.retryable || attempt >= 4) throw err;
      console.error(`${err.message}, retrying`);
      await new Promise((r) => setTimeout(r, 2 ** attempt * 1000));
    }
  }
}

main().catch((err) => {
  console.error("Error:", err.message);
  process.exitCode = 1;
});
```

### Real-time Streams

For live audio, such as a microphone or a media stream, send each chunk as soon as you capture it and play or forward each binary response as soon as it arrives. Keep chunks small (10–40 ms) for low latency. When the stream ends, send `{"type": "end_of_stream"}` and keep reading until the server closes the connection.

Sessions are limited to 590 seconds. At the limit, the server returns the remaining audio and closes with `1008` and a `max_session_duration` error. Reconnect to continue.

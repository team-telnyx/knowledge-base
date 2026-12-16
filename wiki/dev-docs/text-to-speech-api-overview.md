---
title: Text-to-Speech API Overview
summary: The Telnyx Text-to-Speech API enables real-time audio synthesis via REST
  and WebSocket. It supports multiple engines, including Telnyx Ultra, Grok, Kokoro,
  and Qwen3, offering streaming capabilities, expressive modes, and extensive voice
  customization options for various application scenarios.
sources:
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/grok
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/kokoro
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/qwen3
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/sukhan
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/ultra
- url: https://developers.telnyx.com/docs/voice/tts/providers/xai
- url: https://developers.telnyx.com/docs/voice/tts/rest-api
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/api-reference
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/errors
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/examples
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/pricing
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/request
- url: https://developers.telnyx.com/docs/voice/tts/rest-api/response
- url: https://developers.telnyx.com/docs/voice/tts/websocket-streaming
- url: https://developers.telnyx.com/docs/voice/tts/websocket-streaming/configuration
updated_at: 2026-12-15T16:26:42Z
---

# Text-to-Speech API Overview

The Telnyx Text-to-Speech API enables real-time audio synthesis via REST and WebSocket. It supports multiple engines, including Telnyx Ultra, Grok, Kokoro, and Qwen3, offering streaming capabilities, expressive modes, and extensive voice customization options for various application scenarios.

## Core Concepts

Text-to-Speech (TTS) converts text into audio over HTTP or WebSocket. REST uses chunked transfer encoding to stream audio for real-time playback without waiting for the full file. WebSocket streams text and audio concurrently over a persistent connection, buffering text and synthesizing at sentence boundaries.

## Endpoints

- **REST:** `POST https://api.telnyx.com/v2/text-to-speech/speech`
- **WebSocket:** `wss://api.telnyx.com/v2/text-to-speech/speech`

For exhaustive field definitions, see the [REST API Reference](https://developers.telnyx.com/docs/voice/tts/rest-api/api-reference) and [WebSocket Messages](https://developers.telnyx.com/docs/voice/tts/websocket-streaming/messages).

## Voice Format and Providers

Voices use the format `Provider.Model.VoiceId` or `Provider.VoiceId` for single-model providers.

- **Telnyx Ultra** (`Telnyx.Ultra.<voice>`): Sub-100ms latency, REST only. Supports SSML emotions, pauses, and 38 languages. Requires L2 identity verification for cloned voices.
- **xAI Grok** (`xAI.<voice>`): Expressive multilingual voices. Higher latency than Ultra. Supports Expressive Mode with inline speech tags (e.g., `[pause]`, `<whisper>`). Available via REST or AI Assistants.
- **KokoroTTS** (`Telnyx.KokoroTTS.<voice>`): Lightweight, lowest latency. 5 languages. Fixed synthesis parameters; REST supports MP3 only.
- **Qwen3TTS** (`Telnyx.Qwen3TTS.<clone_name>`): Voice cloning model. 11 languages. Uses organization-scoped clone names created in the Voice Design lab.
- **Sukhan** (`Telnyx.Sukhan.<voice_id>`): Urdu-only, 14 voices. No prosody controls. Native 22050Hz; rejects other rates/formats.

See [Grok](https://developers.telnyx.com/docs/voice/tts/providers/telnyx/grok), [Ultra](https://developers.telnyx.com/docs/voice/tts/providers/telnyx/ultra), [Kokoro](https://developers.telnyx.com/docs/voice/tts/providers/telnyx/kokoro), [Qwen3](https://developers.telnyx.com/docs/voice/tts/providers/telnyx/qwen3), and [Sukhan](https://developers.telnyx.com/docs/voice/tts/providers/telnyx/sukhan) for specific voice samples and parameter details.

## Configuration

### REST API

- `voice`: Dot-separated voice identifier.
- `text`: Text to synthesize (Markdown is stripped).
- `output_type`: `binary_output` (streaming), `base64_output`, or `audio_id` (async retrieval).
- `voice_settings`: Provider-specific tuning (e.g., `voice_speed`, `emotion`, `language_boost`).
- `language`: BCP-47 code for supported providers.
- `pronunciation_dict_id`: UUID for custom word replacements.

### WebSocket Streaming

Configuration is split between query parameters and the initialization frame. Both are immutable after connection.

1. **Query Parameters** (set in URL): `voice`, `audio_format`, `sample_rate`, `language`, `disable_cache`.
2. **Initialization Frame** (`{"text": " "}`): Contains `voice_settings` for provider-specific tuning. Configuration is locked once the worker starts.

**Lifecycle:**
- Send init frame.
- Send text frames: `{"text": "..."}` for normal synthesis, `{"text": "...", "flush": true}` to force synthesis, `{"force": true}` for barge-in.
- Receive audio chunks and final frame `{"isFinal": true}`.
- Send `{"text": ""}` to gracefully close and flush remaining buffer.

### Expressive Mode

Available for AI Assistants using Ultra or Grok voices. Enables the AI to dynamically insert speech tags (e.g., `[laughter]`, `<emphasis>`, `<whisper>`) based on context. Enable via `expressive_mode: true` in assistant `voice_settings`.

For Ultra: Supports inline SSML `<emotion>` tags and `<break>` for pacing.
For Grok: Supports xAI-specific inline tags like `[pause]` and wrapping tags like `<loud>`.

## Errors and Pricing

- **Errors:** REST returns an `errors` array with numeric string codes (e.g., `90103` for synthesis failure, `90104` for voice listing failure). Validation errors return schema-level details.
- **Pricing:** Varies by engine. See [Pricing](https://developers.telnyx.com/docs/voice/tts/rest-api/pricing) for current rates.

## Compatibility

The REST endpoint is compatible with the OpenAI Audio API using `base_url: "https://api.telnyx.com/v2"`.

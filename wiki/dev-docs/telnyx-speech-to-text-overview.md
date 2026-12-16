---
title: Telnyx Speech-to-Text Overview
summary: A comprehensive guide to Telnyx STT, covering real-time WebSocket streaming,
  REST file transcription, in-call integration, supported engines, and migration from
  third-party providers.
sources:
- url: https://developers.telnyx.com/docs/voice/stt/community-engines
- url: https://developers.telnyx.com/docs/voice/stt/getting-started
- url: https://developers.telnyx.com/docs/voice/stt/in-call-transcription
- url: https://developers.telnyx.com/docs/voice/stt/migration
- url: https://developers.telnyx.com/docs/voice/stt/models
- url: https://developers.telnyx.com/docs/voice/stt/overview
- url: https://developers.telnyx.com/docs/voice/stt/rest-api
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/parameters
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/parameters/audio-formats
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/parameters/model-config
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/parameters/models
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/parameters/response
- url: https://developers.telnyx.com/docs/voice/stt/rest-api/pricing
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming
- url: https://developers.telnyx.com/docs/voice/stt/websocket-streaming/errors
updated_at: 2026-12-15T16:25:12Z
---

# Telnyx Speech-to-Text Overview

A comprehensive guide to Telnyx STT, covering real-time WebSocket streaming, REST file transcription, in-call integration, supported engines, and migration from third-party providers.

Telnyx Speech-to-Text (STT) provides audio transcription capabilities through three primary methods: real-time streaming over WebSocket, file-based transcription via REST API, and in-call transcription during live voice calls. The platform supports multiple third-party and self-hosted engines, requiring no external provider accounts.

## Transcription Methods

### WebSocket Streaming
Real-time STT over a persistent connection allows for partial and final transcripts as audio is processed. The endpoint is `wss://api.telnyx.com/v2/speech-to-text/transcription`.
- **Configuration:** Set via query parameters (engine, model, language, format) at connection time.
- **Audio Format:** Raw binary chunks. 
- **Lifecycle:** Connect (HTTP Upgrade) -> Stream (Binary in, JSON out) -> Teardown (`CloseStream`).
- **Error Handling:** Invalid parameters return JSON errors (e.g., `40001` for invalid format) and close the connection.

### REST API
Synchronous file transcription using the OpenAI-compatible endpoint `POST /v2/ai/audio/transcriptions`.
- **Input:** Upload `file` (multipart) or provide `file_url`.
- **Output:** `json` (text only) or `verbose_json` (text, duration, segments, word timestamps).
- **Limits:** 100 MB max file size. 
- **Formats:** Supports mp3, wav, webm (Deepgram) and broader formats like flac, m4a, ogg (Whisper/Parakeet) which are decoded via ffmpeg.

### In-Call Transcription
Enables STT on live voice calls via Voice API (`transcription_start`) or TeXML. Audio codec is managed by the Telnyx platform. Supports built-in vendors and [Community STT Engines](https://developers.telnyx.com/docs/voice/stt/community-engines).

## Engines and Models

Telnyx aggregates 13+ engines behind a single API. Key models include:
- **Deepgram:** `nova-3` (recommended for English accuracy, diarization, timestamps), `nova-3-medical` (clinical), `flux` (low latency voice agents).
- **Whisper (Telnyx):** `openai/whisper-large-v3-turbo` (multilingual, 50+ langs), `openai/whisper-tiny` (lightweight).
- **Parakeet:** `nvidia/parakeet-v3` (multilingual, auto-detect), `omi-health/omi-med-stt-v1` (medical).
- **Others:** Google, Azure, xAI, AssemblyAI, Speechmatics, Soniox, Cohere, Reson8, Humain, FishAudio.

### Model Selection Guide
- **High Accuracy English:** Deepgram `nova-3`.
- **Voice Agents (Low Latency):** Deepgram `flux` or AssemblyAI `stt-3-7-realtime-agent`.
- **Multilingual Files:** Whisper `large-v3-turbo`.
- **Diarization:** Deepgram `nova-3`, `reson8/prerecorded`, `fish/transcribe-2-pro`, or Parakeet models.
- **Medical:** Deepgram `nova-3-medical` or Omi Health models.

## REST API Parameters

- **model:** Determines engine and features. Defaults to `openai/whisper-large-v3-turbo`.
- **response_format:** `json` (default) or `verbose_json` (includes segments/timestamps).
- **model_config:** JSON string for engine-specific options.
  - **Deepgram:** `diarize`, `multichannel`, `smart_format`, `punctuate`.
  - **Reson8/Parakeet/FishAudio:** `diarize`, `max_speakers`.
  - **Note:** `multichannel` bills per channel; `diarize` does not change billing.

## Community STT Engines

Allows users to register custom WebSocket STT servers.
- **Registration:** `POST /v2/stt_integrations`. Engine starts as `draft`.
- **Visibility:** `private` (own org only) or `public` (marketplace, requires approval).
- **Authentication:** Callers bring their own key (`api_key_ref`) which Telnyx forwards to the engine. Telnyx stores no keys.
- **Wire Protocol:** Engine receives binary audio and sends `Transcript` frames. Telnyx verifies HMAC-SHA256 signatures for session security.

## Migration from Third-Party Providers

Most migrations require 2-3 lines of code changes.
- **Auth:** Change from provider-specific headers (e.g., `Token`, `xi-api-key`) to `Authorization: Bearer <TELNYX_KEY>`.
- **URL:** Replace provider endpoint with `wss://api.telnyx.com/v2/speech-to-text/transcription` (WebSocket) or `https://api.telnyx.com/v2/ai/audio/transcriptions` (REST).
- **Parameters:** Map provider params to Telnyx query/body params (e.g., `model_id` -> `model`).
- **Responses:** Standardized JSON. E.g., Deepgram `results.channels[0].alternatives[0].transcript` becomes `transcript` (WebSocket) or `text` (REST).

## Pricing

Pricing varies by engine and model. 
- **Multichannel:** Deepgram bills duration × channels.
- **Free Tier:** Fish Audio `fish/transcribe-2-pro` is free until Dec 31, 2026.
- See [Telnyx Pricing](https://telnyx.com/pricing/speech-to-text) for current rates.

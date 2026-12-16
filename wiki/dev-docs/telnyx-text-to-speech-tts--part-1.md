---
title: Telnyx Text-to-Speech (TTS)
summary: Telnyx TTS provides synthesized speech across in-house engines (Ultra, Kokoro,
  Grok, Bayan, Sukhan, Qwen3TTS) and third-party providers (AWS Polly, Azure, ElevenLabs,
  and more). It covers available voices and formats, the three integration interfaces
  (WebSocket streaming, REST API, in-call playback), provider-specific voice settings,
  pronunciation dictionaries, and SSML controls. Full details are consolidated from
  the Telnyx TTS documentation.
sources:
- url: https://developers.telnyx.com/docs/voice/tts/available-voices
- url: https://developers.telnyx.com/docs/voice/tts/in-call-playback
- url: https://developers.telnyx.com/docs/voice/tts/overview
- url: https://developers.telnyx.com/docs/voice/tts/pronunciation-dictionaries
- url: https://developers.telnyx.com/docs/voice/tts/providers/aws
- url: https://developers.telnyx.com/docs/voice/tts/providers/aws/ssml-tags
- url: https://developers.telnyx.com/docs/voice/tts/providers/azure
- url: https://developers.telnyx.com/docs/voice/tts/providers/elevenlabs
- url: https://developers.telnyx.com/docs/voice/tts/providers/fishaudio
- url: https://developers.telnyx.com/docs/voice/tts/providers/inworld
- url: https://developers.telnyx.com/docs/voice/tts/providers/minimax
- url: https://developers.telnyx.com/docs/voice/tts/providers/resemble
- url: https://developers.telnyx.com/docs/voice/tts/providers/soniox
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx
- url: https://developers.telnyx.com/docs/voice/tts/providers/telnyx/bayan
updated_at: 2026-12-15T16:25:01Z
---

# Telnyx Text-to-Speech (TTS)

*Part 1 of 2 — see also: [Part 2](telnyx-text-to-speech-tts--part-2.md)*

Telnyx TTS provides synthesized speech across in-house engines (Ultra, Kokoro, Grok, Bayan, Sukhan, Qwen3TTS) and third-party providers (AWS Polly, Azure, ElevenLabs, and more). It covers available voices and formats, the three integration interfaces (WebSocket streaming, REST API, in-call playback), provider-specific voice settings, pronunciation dictionaries, and SSML controls. Full details are consolidated from the Telnyx TTS documentation.

## Overview

Telnyx offers TTS through its own engines and several third-party providers. Choose from 9 voice providers, from in-house Telnyx Ultra (44 languages) to AWS Polly, Azure, Minimax, and ElevenLabs. Pricing varies by provider and model — see [TTS pricing](https://telnyx.com/pricing/text-to-speech).

## Interfaces

Three integration paths are available:

- **WebSocket streaming** — real-time streaming. Send text and receive audio chunks as they are synthesized.
- **REST API** — HTTP POST returning audio as binary, base64, or an async `audio_id` URL. OpenAI SDK compatible.
- **In-call playback** — TTS during live calls via Call Control `speak` or TeXML `<Say>`.

## Voice Selection

All interfaces use the format `Provider.Model.VoiceId`. Telnyx is the **default provider** — if no provider is specified, you get Telnyx. Retrieve the full machine-readable voice list with `GET https://api.telnyx.com/v2/text-to-speech/voices`.

## Telnyx Voices

These in-house engines are provided. Voice format: `Telnyx.<Model>.<VoiceId>`.

| Model | Latency | Quality | Languages | Voice Source | WebSocket | REST |
|-------|---------|---------|-----------|-------------|-----------|------|
| Kokoro TTS | Lowest | Good | 5 | Pre-built | Yes | Yes |
| Qwen3TTS | Medium | High | 11 | Cloned (Voice Design) | Yes | Yes |
| Ultra | Lowest | Highest | 44 | Pre-built + Cloned | No | Yes |
| Grok | Higher | High | 20+ | Pre-built | Voice AI | Yes |
| Bayan | Low | Good | Arabic (13 dialects) + English | Pre-built + Cloned | Yes | Yes |
| Sukhan | Low | Good | Urdu | Pre-built | Yes | Yes |

Voice clones can be created with Qwen3TTS, Ultra, Bayan, Minimax, or Resemble. Ultra is REST-only. Grok is available for Voice AI Assistants and direct REST TTS calls.

## Third-Party Providers

| Provider | Voice Format | Notes |
|----------|-------------|-------|
| AWS Polly | `aws.Polly.<Engine>.<VoiceId>` | Standard, neural, generative, long-form engines |
| Azure | `azure.<VoiceId>` | Flat identifiers; SSML support |
| ElevenLabs | `elevenlabs.<Model>.<VoiceId>` | Requires own API key; voices passed through |
| Minimax | `minimax.<Model>.<VoiceId>` | System and cloned voices |
| Resemble | `Resemble.<Model>.<VoiceId>` | Pro, Turbo (default), Urdu models |
| Inworld | `inworld.<Model>.<VoiceId>` | Mini, Max, TTS2 models |
| Fish Audio | `FishAudio.<Model>.<VoiceId>` | Cross-lingual; s3-pro, s2.1-pro, s2-pro |
| Soniox | `Soniox.tts-rt-v2.<VoiceId>` | Real-time; ~200 voices, 63 languages |
| xAI | `xAI.Grok.<VoiceId>` | Expressive multilingual with speech tags |

## In-Call Playback

In-call TTS uses the same voice format as WebSocket and REST: `Provider.Model.VoiceId`. All models (including Ultra) are available for in-call playback.

- **Voice API:** use the [`speak`](/api-reference/call-commands/speak-text) command with a `voice` parameter.
- **TeXML:** use the `<Say voice="...">` element.
- **AI Assistants:** configure the voice model in assistant settings.

## Pronunciation Dictionaries

Dictionaries control how specific words and phrases are spoken. Items are applied automatically before synthesis — no changes to text input required. Each dictionary holds up to 2,000 items (5,000 dictionaries per organization). Two item types are supported:

- **Alias** (text replacement) — e.g. `"ASAP"` → `"as soon as possible"`
- **Phoneme** (IPA notation) — e.g. `"GIF"` → `"ɡɪf"` with `alphabet: "ipa"`

Matching rules: items starting/ending with a letter, digit, or underscore match whole words only (case-insensitive); items starting/ending with other characters match anywhere. Spaces and punctuation between words must match exactly. SSML tags themselves are not matched. At the same position, the longest match wins.

Pass `pronunciation_dict_id` when synthesizing. REST API: include in the request body. WebSocket: pass as a query parameter on the connection URL. Updates use optimistic locking — concurrent modifications return `409 Conflict`; re-fetch and retry. Requests over limits return `422`.

### File Upload Formats

Two formats are supported for file-based creation via `multipart/form-data`:

- **PLS/XML** — standard [W3C Pronunciation Lexicon Specification](https://www.w3.org/TR/pronunciation-lexicon/). One `<alias>` or `<phoneme>` per `<lexeme>`. Duplicate graphemes (case-insensitive) across lexemes return `422`. Graphemes differing only by case collapse to one item.
- **Plain text** — line-based: `word=alias` for aliases, `word:/phoneme/` for IPA.

File upload limit is 20 MiB (20,971,520 bytes); multipart bodies over ~22 MB return `413`.

## SSML Tags

SSML is an XML-based markup language for customizing speech tone by adjusting pitch, volume, and duration. Supported tags:

- `<break time="3s"/>` — pause (time or strength: none, weak, medium, strong, x-strong)
- `<emphasis level="strong">` — affects volume and rate (strong, moderate, reduced)
- `<lang xml:lang="es">` — language override
- `<p>` — paragraph pause (longer than comma/sentence)
- `<phoneme alphabet="ipa" ph="...">` — phonetic pronunciation (ipa or x-sampa)
- `<prosody volume="loud" rate="slow" pitch="+10%">` — volume, rate, pitch
- `<s>` — sentence pause
- `<say-as interpret-as="telephone">` — interpretation type (characters, cardinal, date, time, address, telephone, etc.)
- `<sub alias="Mercury">Hg</sub>` — substitute word for text

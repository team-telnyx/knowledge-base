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

*Part 2 of 2 — see also: [Part 1](telnyx-text-to-speech-tts--part-1.md)*

Telnyx TTS provides synthesized speech across in-house engines (Ultra, Kokoro, Grok, Bayan, Sukhan, Qwen3TTS) and third-party providers (AWS Polly, Azure, ElevenLabs, and more). It covers available voices and formats, the three integration interfaces (WebSocket streaming, REST API, in-call playback), provider-specific voice settings, pronunciation dictionaries, and SSML controls. Full details are consolidated from the Telnyx TTS documentation.

## Provider Voice Settings

Each provider accepts a `voice_settings` object with provider-specific fields. The `output_type` field (`binary_output`, `base64_output`, or `audio_id`) is common to REST across providers. Below are the key provider-specific settings:

### AWS Polly

Voice format: `aws.Polly.<Engine>.<VoiceId>`. The engine can also be parsed from a hyphenated suffix on the voice ID (e.g. `Lucia-longform` → engine `long-form`).

REST fields: `engine` (standard, neural, generative, long-form), `output_format`, `sample_rate`, `lexicon_names`, `language_code`, `text_type` (text or ssml). WebSocket query params: `audio_format`, `sample_rate`, `language`, `text_type`.

### Azure

Voice format: `azure.<VoiceId>`. Default: `en-US-AvaMultilingualNeural`.

REST fields: `output_format` (e.g. `audio-24khz-160kbitrate-mono-mp3`), `language_code`, `text_type`, `effect` (eq_car, eq_telecomhp8k), `gender` (Male, Female). WebSocket query params: `audio_format`, `sample_rate`, `language`, `text_type`.

### ElevenLabs

Requires your own API key configured in your Telnyx account. Voice format: `elevenlabs.<Model>.<VoiceId>`. Voice IDs come from your own ElevenLabs account. Call Control, TeXML, and AI Assistants require `ElevenLabs` casing; the TTS API accepts either casing.

REST fields: `model_id` (eleven_flash_v2_5, eleven_multilingual_v2, eleven_v3), `stability` (0.0–1.0), `similarity_boost` (0.0–1.0), `style` (0.0–1.0), `use_speaker_boost` (boolean). WebSocket query params: `audio_format`, `sample_rate`, `language`.

### Fish Audio

Voice format: `FishAudio.<Model>.<VoiceId>`. A Telnyx-hosted provider exposing a shortlist of Fish Audio voices from their public Voice Library. Cross-lingual — any voice can speak any language.

Models: `s3-pro` (latest), `s2.1-pro` (default, improved quality/latency over s2-pro), `s2-pro` (previous gen, multi-speaker). The `s1` model is retired after Dec 31, 2026; existing `FishAudio.s1.<VoiceId>` strings are synthesized with `s2.1-pro` at the same price. Only curated catalog voices are accepted.

Supports inline emotion/tone markers in text: `[happy]`, `[sad]`, `[excited]`, `[whispering]`, `[laughing]`, plus intensity modifiers like `[very excited]`. S1 uses parentheses syntax `(happy)`.

REST fields: `format` (mp3, wav, pcm, opus), `sample_rate`. WebSocket query params: `audio_format` (mp3, wav, linear16), `sample_rate`. Valid sample rates: pcm/wav → 8000/16000/24000/32000/44100/48000; mp3 → 32000/44100; opus → 48000.

### Inworld

Voice format: `inworld.<Model>.<VoiceId>`. Models: `inworld-tts-1.5-mini` (Mini, default), `inworld-tts-1.5-max` (Max), `inworld-tts-2` (TTS2, supports `delivery_mode`).

REST fields: `encoding` (MP3, LINEAR16), `sample_rate`, `language_code`, `delivery_mode` (STABLE, BALANCED, CREATIVE — TTS2 only). WebSocket query params: `audio_format`, `sample_rate`, `language`.

### Minimax

Voice format: `minimax.<Model>.<VoiceId>`. `voice_id` can be a system voice or a cloned voice from Voice Design.

REST fields: `speed` (float), `vol` (float), `pitch` (integer), `language_boost` (string). WebSocket query params: `audio_format`, `sample_rate`.

### Resemble

Voice format: `Resemble.<Model>.<VoiceId>`. Models: Pro, Turbo (default), Urdu. `<VoiceId>` is a stock voice name or a clone UUID.

REST fields: `format` (mp3, wav), `precision` (PCM_16, PCM_24, PCM_32, MULAW), `sample_rate`. WebSocket query params: `audio_format`, `sample_rate`.

### Soniox

Voice format: `Soniox.tts-rt-v2.<VoiceId>`. Real-time streamed synthesis. ~200 voices under `tts-rt-v2`, each with its own accent but every voice can speak any of 63 supported languages. SSML is not supported.

Language is a two-letter ISO 639-1 code (e.g. `en`, `it`, `pt`); default `en`. REST fields: `language`, `speed` (0.7–1.3), `reduce_silence` (boolean), `audio_format` (mp3, wav, pcm_s16le, pcm_mulaw, pcm_alaw), `sample_rate`. Valid sample rates: mp3 → 16000/24000/44100/48000; wav/pcm_s16le → 8000/16000/24000/44100/48000; pcm_mulaw/pcm_alaw → 8000.

A request produces up to two minutes of audio; split longer text into multiple requests.

### Bayan

Voice format: `Telnyx.Bayan.<speaker>`. Arabic voice model with 113 speakers across 13 dialects (Modern Standard Arabic plus Egyptian, Emirati, Saudi, Jordanian, Iraqi, Lebanese, Syrian, Palestinian, Kuwaiti, Bahraini, Qatari, Omani) plus English speakers. Native audio is 16kHz.

REST fields: `language` (speaker's dialect by default), `voice_speed` (0.5–2.0), `response_format` (pcm, wav, mp3), `sampling_rate` (16000 native; 8000, 22050, 24000 resampled and require pcm). Non-native sample rates or non-PCM output at non-native rates return `422`.

Supports `Telnyx.Bayan.<clone_id>` voice clones created via `POST /v2/voice_clones/from_upload` with `model_id: "Bayan"`.

## Retrieving Voices

Browse and filter available voices by provider, model, and language using the interactive voice explorer (web) or programmatically via `GET https://api.telnyx.com/v2/text-to-speech/voices`. For third-party providers, list voices from your own account as needed (e.g. ElevenLabs voices are not in the default catalog).

For configuration details on third-party providers, see the [Text-to-Speech guide](/docs/voice/programmable-voice/tts).

---
title: Voice Design Lab
summary: The Telnyx Voice Design Lab lets you create custom synthetic voices for text-to-speech
  — either generating a voice from a text description (Voice Design) or cloning a
  voice from an audio recording (Voice Clone). This page covers both workflows, model
  selection, generation parameters, recording best practices, API usage, error codes,
  and how to use custom voices across AI Assistants, Call Control, and the TTS API.
sources:
- url: https://developers.telnyx.com/docs/voice/voice-design-lab
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/clone-voice/concepts
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/clone-voice/errors
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/clone-voice/parameters
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/clone-voice/quickstart
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/clone-voice/responses
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/design-voice/api-details
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/design-voice/concepts
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/design-voice/prompting-guide
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/design-voice/quickstart
- url: https://developers.telnyx.com/docs/voice/voice-design-lab/using-custom-voices
updated_at: 2026-12-15T16:25:56Z
---

# Voice Design Lab

*Part 1 of 2 — see also: [Part 2](voice-design-lab--part-2.md)*

The Telnyx Voice Design Lab lets you create custom synthetic voices for text-to-speech — either generating a voice from a text description (Voice Design) or cloning a voice from an audio recording (Voice Clone). This page covers both workflows, model selection, generation parameters, recording best practices, API usage, error codes, and how to use custom voices across AI Assistants, Call Control, and the TTS API.

## Overview

The Voice Design Lab lets you create custom voices for text-to-speech. You can start from a description (write what you want in plain text — age, tone, accent, energy) or from a recording (upload audio or record in the browser). The AI generates or captures the voice identity.

## Voice Design: Generate from Text

Voice design generates a synthetic voice from a natural language description. This is distinct from cloning, which uses source audio. The API flow is two-step:

1. **POST /v2/voice_designs** — generates audio samples from a prompt, returns a design ID + version
2. **POST /v2/voice_clones** — saves a design as a production-ready voice clone using `voice_design_id` and `version`

The portal combines these behind a single "Save This Voice" button.

### Providers

Set via `provider` on `POST /v2/voice_designs`.

| Provider | Value | Notes |
|---|---|---|
| Telnyx (Qwen3TTS, default) | `"telnyx"` | Respects generation parameters |
| Minimax | `"minimax"` | May interpret prompts differently; 40+ languages |

Both support: Auto, Chinese, English, Japanese, Korean, German, French, Russian, Portuguese, Spanish, Italian.

### Generation Parameters (Telnyx only)

Ignored when `provider` is `"minimax"`. Defaults are a good starting point.

| Parameter | Default | Range | Effect |
|---|---|---|---|
| temperature | 0.9 | 0–2 | Higher = more varied/creative output |
| top_k | 50 | 1–1000 | Lower = more focused vocabulary |
| top_p | 1.0 | 0–1 | Nucleus sampling cutoff |
| repetition_penalty | 1.05 | 1–2 | Reduces repeated patterns |
| max_new_tokens | 2048 | 100–4096 | Maximum output length |

### Prompting Guide

**Recommended format:** `<Gender>, <Age range>. <Quality/energy>. <1–2 sentences on timbre, pace, delivery>`

Example: *Female, mid-thirties. Warm and full, slightly husky. Moderate pace, sounds like someone who smiles while talking.*

**Dimensions to describe:** age (young adult, mid-thirties, elderly), tone/timbre (deep, smooth, gravelly, airy, warm), gender, pacing (measured, rapid-fire, relaxed, rhythmic), emotion/energy (calm, enthusiastic, authoritative, warm), accent/regional (be specific), and use case context.

**Common pitfalls:** Avoid vague prompts like "nice voice" — be specific about at least 3 dimensions. Avoid contradictory traits (e.g., "whisper" + "booming"). Results differ between Telnyx and Minimax. The portal's **Enhance** button expands short descriptions into detailed prompts.

## Voice Cloning: Clone from Audio

Voice cloning captures a speaker's vocal characteristics (timbre, cadence, accent, pronunciation) from an audio sample and applies them to new speech synthesis. The clone is a statistical representation, not a recording — the model learns patterns and encodes them into parameters that guide TTS. This means the cloned voice can say things the original never said, but quality is bounded by what the model can learn from your sample. Poor recordings, background noise, or inconsistent delivery degrade the clone.

### Two Creation Methods

| Method | When to use |
|---|---|
| Upload audio | You have a recording ready |
| From a voice design | You used Voice Design to create it |

Both produce a voice clone with a voice ID for production use via `POST /v2/voice_clones/from_upload`.

### Models

Set via `model_id` on `POST /v2/voice_clones/from_upload`, or use `provider` to select Minimax or Resemble. All models: 20 MB max file, support WAV/MP3/FLAC/OGG/M4A.

| Model | Provider | Languages | Audio length | Sync/Async | `ref_text` |
|---|---|---|---|---|---|
| Qwen3TTS (default) | Telnyx | 10 | 3–15s (5–10s optimal) | Sync (201) | Optional |
| Ultra | Telnyx | 42 | Up to 60s | Async (202) | Optional |
| Bayan | Telnyx | `ar` (default), `en` | ~10s | Sync (201) | **Required** |
| speech-2.8-turbo | Minimax | 40+ | 10s–5min | Sync (201) | Optional |
| Pro | Resemble | 23 (required) | ~10s | Sync (201) | Not used |
| Turbo | Resemble | English (`en-US` default) | ~10s | Sync (201) | Not used |
| Urdu | Resemble | `ur` (default) | ~10s | Sync (201) | Not used |

### API Examples

**Default Telnyx clone (sync):**

```http
POST /v2/voice_clones/from_upload
Content-Type: multipart/form-data

audio_file: recording.wav
name: My Custom Voice
language: en
gender: female
```

**Ultra clone (async — poll until active):**

```http
POST /v2/voice_clones/from_upload
Content-Type: multipart/form-data

audio_file: recording.wav
name: My Ultra Voice
language: en
provider: telnyx
model_id: Ultra
```
Returns `202 Accepted` with `status: "pending"`. Poll `GET /v2/voice_clones/{id}` until `status` is `"active"`.

**Bayan clone (requires ref_text):**

```http
POST /v2/voice_clones/from_upload
Content-Type: multipart/form-data

audio_file: recording.wav
name: My Bayan Voice
language: ar
provider: telnyx
model_id: Bayan
ref_text: <exact transcript of recording.wav>
```

**Resemble clone:**

```http
POST /v2/voice_clones/from_upload
Content-Type: multipart/form-data

audio_file: recording.wav
name: My Resemble Voice
language: en-US
provider: resemble
model_id: Turbo
```

### The `ref_text` Parameter

Body parameter on `POST /v2/voice_clones/from_upload`. A transcript of the audio. Required for Bayan (exact transcript needed), optional for all other models, ignored for Resemble. An inaccurate transcript can make Bayan synthesis truncated or garbled.

### Resemble Model Rules

Set `provider` to `resemble` and `model_id` to `Pro`, `Turbo`, or `Urdu`. A clone works only with the model it was created for — to use the same speaker on another model, create a separate clone.

- **Pro:** `language` required (ar, da, de, el, en-US, es, fi, fr-fr, he, hi, it, ja, ko, ms, nl, no, pl, pt, ru, sv, sw, tr, zh)
- **Turbo:** English only (`en`, `en-US`, default `en-US`)
- **Urdu:** `ur` (default)

### Voice ID Format

Every clone response includes fields to construct: `{Provider}.{Model}.{provider_voice_id}`

- Telnyx Qwen3TTS: `Telnyx.Qwen3TTS.<clone UUID>`
- Telnyx Ultra: `Telnyx.Ultra.<Cartesia-assigned ID>`
- Telnyx Bayan: `Telnyx.Bayan.<clone UUID>`
- Minimax: `Minimax.speech-2.8-turbo.<encoded ID>`
- Resemble: `Resemble.<Model>.<clone UUID>`

### Clone Status

| Status | Meaning |
|---|---|
| `active` | Ready to use (immediate for Qwen3TTS, Bayan, Minimax, Resemble) |
| `pending` | Being processed (Ultra only — poll until active) |
| `failed` | Processing failed |
| `expired` | Voice was not kept alive |

## Recording Best Practices

1. **Match your recording to your use case** — the AI replicates energy, emotion, and pacing, including inconsistencies.
2. **Speak clearly, avoid background noise** — it gets cloned too. A $100–300 USB condenser in a quiet room is sufficient.
3. **Avoid long pauses** — the clone mimics pauses between sentences.
4. **Trim dead air** — speech from start to finish, no silence at beginning or end.
5. **Speak in the target language** — if you want Spanish, record in Spanish.
6. **Keep it consistent** — same tone, accent, and energy throughout. The AI clones stutters and "uhms" too.
7. **Aim for the right volume** — target -23 to -18 dB RMS, peaks no higher than -3 dB.
8. **Audio codec** — MP3 at 128 kbps+ or WAV is fine.

## Errors

| Status | Code | Detail | Applies to |
|---|---|---|---|
| 404 | 10005 | Clone not found / invalid UUID | All |
| 409 | 10012 | Duplicate `provider_voice_id` | create |
| 422 | 10027 | Changeset / validation errors | All create/update |
| 413 | 10015 | File too large (max 20 MB) | create_from_upload |
| 400 | 10015 | FFmpeg audio processing failure | create_from_upload |
| 429 | 10011 | Provider rate limit exceeded | All |
| 422 | 10038 | Minimax audio validation (too short, too long, low quality, noisy) | Minimax |

Provider-specific 422 failures: invalid `provider`+`model_id` combo, unsupported `language` for model (Bayan: only `ar`/`en`; Resemble: see model rules above), missing or empty `ref_text` for Bayan.

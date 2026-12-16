---
title: Data Residency and Compliance for Telnyx AI
summary: Covers where Telnyx AI data is processed and stored across Inference API,
  Voice AI Assistants, and web chat, including opt-in region pinning, storage controls,
  STT/TTS/LLM providers, and retention/training settings.
sources:
- url: https://developers.telnyx.com/docs/inference/data-residency
updated_at: 2026-12-15T16:09:46Z
---

# Data Residency and Compliance for Telnyx AI

*Part 2 of 3 — see also: [Part 1](data-residency-and-compliance-for-telnyx-ai--part-1.md), [Part 3](data-residency-and-compliance-for-telnyx-ai--part-3.md)*

Covers where Telnyx AI data is processed and stored across Inference API, Voice AI Assistants, and web chat, including opt-in region pinning, storage controls, STT/TTS/LLM providers, and retention/training settings.

## In-Region Processing for AI Assistants

### Can an Assistant Be Restricted to One Region?

Yes, per assistant, as an opt-in. Set `privacy_settings.in_transit_data_locality` to `true`:

```json
{
  "name": "My assistant",
  "model": "moonshotai/Kimi-K2.6",
  "instructions": "You are a helpful assistant.",
  "privacy_settings": {
    "in_transit_data_locality": true
  }
}
```

With it enabled, the assistant's conversations are processed inside your organization's data-locality region. Covered processing that cannot be handled in region fails instead of being served elsewhere.

### What It Covers

| Channel | Covered | Not Covered |
| --- | --- | --- |
| **Voice** (phone calls, WebSocket, WebRTC) | Model calls, Telnyx-hosted speech services (transcription, TTS), PII redaction and insights | How the call reaches Telnyx through carriers |
| **Web chat** | Every model call of a chat turn, including tool-call follow-ups and conversation-flow conditions, and insights | — |
| **SMS and WhatsApp** | Model calls of each turn | How messages travel through carriers. Messages are never refused for ingress region. |

### What It Requires

Enabling the setting is rejected with a `400` unless all of these hold:

- **Your data-locality region has in-region inference.** Available for `USA`, `EU`, `AUS`, `UAE`. Other regions have no in-region capacity.
- **Every model the assistant could use is Telnyx-hosted or a customer-provided `external_llm`.** This includes `model`, `fallback_config`, and any conversation-flow node overriding the model. Third-party models (OpenAI, Anthropic, Google) are rejected.
- **The insight model is available in your region.** When `insight_settings.model` is set.

Telnyx cannot verify where a customer-supplied URL processes requests — `external_llm`, webhook tools, callbacks, or recording storage. Keeping that step in region is your responsibility.

A voice call is also checked at call start and fails when:

- Its STT model or TTS voice is not self-hosted by Telnyx.
- The assistant uses a speech-to-speech model.
- The call's media is anchored outside your region.

### Connect Through Your Region's Hostname

Web chat requests and WebSocket/WebRTC conversations must **enter the platform** in your region. A request arriving elsewhere is refused rather than forwarded.

| Data-Locality Region | API Hostname |
| --- | --- |
| `USA` | `api.telnyx.com` |
| `EU` | `api.telnyx.eu` |
| `AUS` | `api.telnyx.com.au` |
| `UAE` | `api.telnyx.me` |

If a model cannot be served in your region at that moment, the chat turn returns a `422`.

This setting governs only **covered processing**. Carrier transport, request ingress, authentication, logging, billing, and operational handling are separate systems.

## STT, TTS, and LLM Providers (Voice AI)

For Voice AI Assistants, STT, TTS, and LLM providers depend on the models and voices you select. Some are **self-hosted by Telnyx**; others are **third-party** services.

### Speech-to-Text (STT)

| Model | Provider | Hosting |
| --- | --- | --- |
| `deepgram/flux`, `deepgram/nova-3`, `deepgram/nova-2` | Deepgram | Self-hosted |
| `assemblyai/stt-3-7-realtime-agent` (and legacy aliases) | AssemblyAI | Self-hosted |
| `speechmatics/standard` | Speechmatics | Self-hosted |
| `speechmatics/linden-1` (preview) | Speechmatics | Third-party |
| `distil-whisper/distil-large-v2` | Whisper | Self-hosted |
| `cohere/ar-stt` | Cohere | Self-hosted |
| `nvidia/parakeet-v3`, `omi-health/omi-med-stt-v1` | NVIDIA / Omi Health | Self-hosted |
| `azure/fast` | Azure | Third-party |
| `google/latest_long` | Google | Third-party |
| `reson8/turns` | Reson8 | Self-hosted |
| `humain/realtime` | Humain | Third-party |
| `fish/transcribe-stream-2` | Fish Audio | Third-party |
| `soniox/stt-rt-v4`, `v5`, `v6` | Soniox | Third-party |
| `xai/grok-stt` | xAI | Third-party |

### Text-to-Speech (TTS)

TTS is delivered through Telnyx's TTS gateway integrating multiple providers:

| Provider | Hosting |
| --- | --- |
| Telnyx (in-house voices, including Telnyx Ultra) | Self-hosted |
| Resemble | Self-hosted |
| ElevenLabs | Third-party |
| AWS | Third-party |
| Azure | Third-party |
| Minimax | Third-party |
| Inworld | Third-party |
| xAI | Third-party |

See [Text to Speech voices](/docs/voice/tts/overview) for the current catalog.

### Large Language Model (LLM)

The assistant's model is served through Telnyx's inference platform.

- **Self-hosted by Telnyx** (open models): Qwen, Moonshot (Kimi), and MiniMax M3 families (e.g., `moonshotai/Kimi-K2.6`).
- **Third-party:** Anthropic (Claude), OpenAI (GPT), Google (Gemini). Not self-hosted — prompts are sent to external providers.

The available models evolve — see [Models](/docs/inference/models) for the current catalog.

For data residency concerns, choose a self-hosted model to keep prompt/response generation on Telnyx infrastructure.

### Can STT, TTS, or LLM Processing Be Restricted to the EU?

Yes, per assistant. Enable `privacy_settings.in_transit_data_locality` and use self-hosted STT, TTS, and LLM. Without the setting, there is **no hard guarantee** of processing region for any provider.

For the **Inference API**, region pinning is per request — see [Can Inference traffic be pinned to a specific region?](#can-inference-traffic-be-pinned-to-a-specific-region).

## Recordings

Call recordings are **enabled by default** for Voice AI Assistants. They can be turned off. When enabled, recordings are stored as Media Storage, subject to the [Data Locality](/docs/account-setup/data-locality) setting.

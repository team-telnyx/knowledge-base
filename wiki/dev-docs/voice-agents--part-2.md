---
title: Voice Agents
summary: Telnyx voice agents use hosted Speech-to-Text and Text-to-Speech models configured
  in the voice block of agent.json. This page covers phone number setup, STT/TTS tuning,
  filler audio, latency optimization, log-based measurement, and current limitations.
sources:
- url: https://developers.telnyx.com/docs/agents/voice
updated_at: 2026-12-15T16:38:52Z
---

# Voice Agents

*Part 2 of 2 — see also: [Part 1](voice-agents--part-1.md)*

Telnyx voice agents use hosted Speech-to-Text and Text-to-Speech models configured in the voice block of agent.json. This page covers phone number setup, STT/TTS tuning, filler audio, latency optimization, log-based measurement, and current limitations.

## Limitations
- **Speech settings.** STT runs with its default language and model; `voice.stt` tunes end-of-turn detection only. TTS has no language or model setting: the voice in `voice.tts.voice`, `Telnyx.<model>.<voice>`, sets both, and `voice.tts.voiceSettings` passes provider settings through.
- **TeXML applications.** A `texml_application` channel is declared, validated and wired, but its handler is not implemented, and a webhook to it answers 501. Calls go through a phone number or a `call_control_application` channel.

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

*Part 2 of 2 — see also: [Part 1](voice-design-lab--part-1.md)*

The Telnyx Voice Design Lab lets you create custom synthetic voices for text-to-speech — either generating a voice from a text description (Voice Design) or cloning a voice from an audio recording (Voice Clone). This page covers both workflows, model selection, generation parameters, recording best practices, API usage, error codes, and how to use custom voices across AI Assistants, Call Control, and the TTS API.

## Using Custom Voices

Voice clones are used with their voice ID `{Provider}.{Model}.{voice_id}`:

- **AI Assistants:** Select the custom voice in the assistant's voice settings. Qwen3TTS clones appear under Telnyx/Qwen3TTS; Minimax under Minimax; set Bayan to `Telnyx.Bayan.<id>`; Resemble to `Resemble.<Model>.<id>`.
- **Call Control:** Pass the voice ID in the `voice` field of the `speak` command.
- **TTS WebSocket:** Pass the voice ID as the `voice` query parameter. [Ultra clones](https://developers.telnyx.com/docs/voice/tts/rest-api) are not available over WebSocket — use the REST API. See the [TTS streaming guide](https://developers.telnyx.com/docs/voice/tts/websocket-streaming) for the full connection flow.

Cloned voice usage requires L2 identity verification or the `voice.cloned_voice_usage: allowed` capability on the organization. The first synthesis with a Bayan clone takes ~1 second longer.

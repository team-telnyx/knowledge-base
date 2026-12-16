---
title: LiveKit Integration with Telnyx for Voice Agents
summary: Telnyx integrates with LiveKit's agent framework to power real-time, programmable
  voice agents. Use Telnyx for LLM inference via the OpenAI plugin, and add native
  speech-to-text (STT) and text-to-speech (TTS) through the Telnyx LiveKit plugin.
  This guide covers a complete voice assistant quickstart, plugin installation options,
  and STT/TTS configuration examples.
sources:
- url: https://developers.telnyx.com/docs/inference/livekit
updated_at: 2026-12-15T16:10:43Z
---

# LiveKit Integration with Telnyx for Voice Agents

Telnyx integrates with LiveKit's agent framework to power real-time, programmable voice agents. Use Telnyx for LLM inference via the OpenAI plugin, and add native speech-to-text (STT) and text-to-speech (TTS) through the Telnyx LiveKit plugin. This guide covers a complete voice assistant quickstart, plugin installation options, and STT/TTS configuration examples.

## Overview

[LiveKit's agent framework](https://docs.livekit.io/agents/overview/) lets you build real-time, programmable voice agents. Telnyx integrates with LiveKit through the OpenAI plugin for LLM inference and through a [Telnyx plugin](#telnyx-stt-and-tts-plugins) for native STT and TTS.

## Voice Assistant Example

This example uses Telnyx for LLM inference via `openai.LLM.with_telnyx()`, with Telnyx STT and TTS.

**Set up and activate a virtual environment:**

```bash
python -m venv venv
source venv/bin/activate
```

**Install requirements:**

```bash
pip install -r requirements.txt
pip install "telnyx-livekit-plugin @ git+https://github.com/team-telnyx/telnyx-livekit-plugin.git#subdirectory=telnyx-livekit-plugin"
```

**Download model files** (voice-activity detection weights):

```bash
python agent.py download-files
```

**Agent code:**

```python
from dotenv import load_dotenv
from livekit.agents import AutoSubscribe, JobContext, WorkerOptions, cli, voice, llm
from livekit.plugins import openai, silero, telnyx

load_dotenv()

async def entrypoint(ctx: JobContext):
    initial_ctx = llm.ChatContext().append(
        role="system",
        text=(
            "You are a helpful voice assistant powered by Telnyx. "
            "Keep responses short and conversational."
        ),
    )

    await ctx.connect(auto_subscribe=AutoSubscribe.AUDIO_ONLY)

    session = voice.AgentSession(
        llm=openai.LLM.with_telnyx(
            model="zai-org/GLM-5.3-Flash",
            reasoning_effort="high",
        ),
        vad=silero.VAD.load(),
        stt=telnyx.STT(),
        tts=telnyx.TTS(voice="Minimax.speech-2.8-turbo.English_radiant_girl"),
        chat_ctx=initial_ctx,
    )
    session.start(ctx.room)

    await session.say("Hey, how can I help you today?", allow_interruptions=True)

if __name__ == "__main__":
    cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

**Set environment variables:**

```bash
export TELNYX_API_KEY=<your Telnyx API key>
export LIVEKIT_URL=<your LiveKit server URL>
export LIVEKIT_API_KEY=<your LiveKit API key>
export LIVEKIT_API_SECRET=<your LiveKit API secret>
```

**Run the agent worker:**

```bash
python agent.py dev
```

**Test with a LiveKit frontend:** Use the [LiveKit Agents Playground](https://agents-playground.livekit.io) to test your agent without building a frontend.

## Telnyx STT and TTS Plugins

Two Telnyx plugins provide native STT and TTS for LiveKit agents. Both install the `livekit.plugins.telnyx` module and provide `telnyx.STT` and `telny.TTS`, so install only one.

| Plugin | Maintained by | Notes |
|--------|---------------|-------|
| [`telnyx-livekit-plugin`](https://github.com/team-telnyx/telnyx-livekit-plugin) | Telnyx | Recommended. Includes `telnyx.deepgram.STT` for Telnyx-hosted Deepgram Nova-3, Nova-2, and Flux models. |
| [`livekit-plugins-telnyx`](https://github.com/livekit/agents/tree/main/livekit-plugins/livekit-plugins-telnyx) | LiveKit | Official plugin, published on PyPI. |

**Install the Telnyx-maintained plugin:**

```bash
pip install "telnyx-livekit-plugin @ git+https://github.com/team-telnyx/telnyx-livekit-plugin.git#subdirectory=telnyx-livekit-plugin"
```

**Or install the official plugin:**

```bash
pip install livekit-plugins-telnyx
```

## STT (Speech-to-Text)

Use `telnyx.STT()` for real-time speech-to-text via Telnyx's WebSocket streaming API:

```python
from livekit.plugins import telnyx

session = voice.AgentSession(
    stt=telnyx.STT(),
    # ... other plugins
)
```

## TTS (Text-to-Speech)

Use `telnyx.TTS()` for real-time text-to-speech over Telnyx's WebSocket streaming API. Pass a `voice` parameter to select a specific voice:

```python
from livekit.plugins import telnyx

session = voice.AgentSession(
    tts=telnyx.TTS(voice="Minimax.speech-2.8-turbo.English_radiant_girl"),
    # ... other plugins
)
```

See TTS Available Voices for the full list of voice options.

## Related Resources

- [LiveKit Telnyx LLM plugin docs](https://docs.livekit.io/agents/models/llm/plugins/telnyx/)
- SIP Trunk Configuration for LiveKit
- Inference Getting Started

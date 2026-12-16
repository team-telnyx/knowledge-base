---
title: Audio Language Models on Telnyx
summary: Learn how to use Audio Language Models available through Telnyx by identifying
  available models via the models API and interacting with them through the chat completions
  API, passing audio as URLs or base64-encoded content.
sources:
- url: https://developers.telnyx.com/docs/inference/audio-language-models
updated_at: 2026-12-15T16:09:07Z
---

# Audio Language Models on Telnyx

Learn how to use Audio Language Models available through Telnyx by identifying available models via the models API and interacting with them through the chat completions API, passing audio as URLs or base64-encoded content.

## Overview

Audio Language Models are identified in the [models API](https://developers.telnyx.com/api-reference/openai-chat/get-available-models-openai-compatible) with a `task` type of `audio-text-to-text`. These models process audio input and can perform tasks such as transcription and translation through the [chat completions API](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible).

Audio is made available to the model in two main ways:

- Passing a link to the audio in a user message
- Passing the base64 encoded audio directly in a user message

Before starting, ensure the `TELNYX_API_KEY` environment variable is set.

## Getting Started

Configure the OpenAI SDK with Telnyx's endpoint:

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("TELNYX_API_KEY"),
    base_url="https://api.telnyx.com/v2/ai/openai"
)
```

## Audio Input Methods

### Passing an Audio URL

Provide a publicly accessible audio URL in the `audio_url` field of a user message content item with `type: "audio_url"`.

### Passing Base64-Encoded Audio

Encode the audio content as base64 and embed it as a data URI. The helper function below retrieves audio from a remote URL and encodes it:

```python
import base64
import requests

def encode_audio_base64_from_url(audio_url: str) -> str:
    """Encode audio retrieved from a remote url to base64 format."""
    with requests.get(audio_url) as response:
        response.raise_for_status()
        result = base64.b64encode(response.content).decode("utf-8")
    return f"data:audio/ogg;base64,{result}"
```

## Example: Transcription and Translation

The following example uses the `fixie-ai/ultravox-v0_4_1-llama-3_1-8b` model to transcribe an audio sample (both via URL and base64) and then translate it to French:

```python
def process_audio(audio_url, instructions):
    chat_completion = client.chat.completions.create(
        model="fixie-ai/ultravox-v0_4_1-llama-3_1-8b",
        messages=[
            {"role": "system", "content": instructions},
            {"role": "user", "content": [
                {"type": "audio_url", "audio_url": {"url": audio_url}}
            ]}
        ],
    )
    return chat_completion.choices[0].message.content

audio_url = "https://upload.wikimedia.org/wikipedia/commons/e/e0/Phrase_de_Neil_Armstrong.oga"
audio_base64 = encode_audio_base64_from_url(audio_url)

instructions = "Transcribe this verbatim. Do NOT respond with anything but the transcription."
print(f"Transcribe link: {process_audio(audio_url, instructions)}")
print(f"Transcribe base64: {process_audio(audio_base64, instructions)}")

instructions = "Translate this to French. Be faithful to the original while sounding like a native French speaker. Do NOT respond with anything but the translation."
print(f"Translate link: {process_audio(audio_url, instructions)}")
```

For the sample audio (linked above; note that some browsers may not render the embedded player), the output would resemble:

```
Transcribe link: That's one small step for man, one giant leap for mankind.
Transcribe base64: That's one small step for man, one giant leap for mankind.
Translate link: C'est un petit pas pour un homme, un grand pas pour l'humanité.
```

## Notes

- The model identifier shown (`fixie-ai/ultravox-v0_4_1-llama-3_1-8b`) is one example of an available Audio Language Model; consult the [models API](https://developers.telnyx.com/api-reference/openai-chat/get-available-models-openai-compatible) for the full and current list of models with the `audio-text-to-text` task type.
- Both audio input methods (URL and base64) produce equivalent results since the audio content is the same.
- The chat completions API supports additional configuration options (temperature, max tokens, etc.) as described in the [OpenAI-compatible API reference](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible).

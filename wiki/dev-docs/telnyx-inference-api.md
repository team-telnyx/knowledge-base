---
title: Telnyx Inference API
summary: The Telnyx Inference API provides an OpenAI-compatible chat completion interface.
  Use a Telnyx API v2 key with the SDK base URL https://api.telnyx.com/v2/ai/openai,
  then send chat requests using curl or the OpenAI Python SDK as shown in this quickstart
  guide.
sources:
- url: https://developers.telnyx.com/docs/inference/getting-started
updated_at: 2026-12-15T16:10:13Z
---

# Telnyx Inference API

The Telnyx Inference API provides an OpenAI-compatible chat completion interface. Use a Telnyx API v2 key with the SDK base URL https://api.telnyx.com/v2/ai/openai, then send chat requests using curl or the OpenAI Python SDK as shown in this quickstart guide.

## Overview
The Telnyx Inference API accepts OpenAI-compatible chat completion requests. Use a **Telnyx API key** and the SDK base URL `https://api.telnyx.com/v2/ai/openai`. The full HTTP endpoint for chat completions ends in `/openai/chat/completions`. See the [Chat Completions API reference](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible) for all request parameters and response fields.

## Prerequisites
- A [Telnyx account](https://telnyx.com/sign-up).
- An API v2 key from [API Keys in Mission Control Portal](https://portal.telnyx.com/#/app/api-keys). See [Create and manage API keys](https://developers.telnyx.com/docs/development/api-fundamentals/create-api-keys) for key setup.
- cURL for the shell example, or **Python 3.10+** for the Python example.

## Set Your API Key
Replace the placeholder with the Telnyx API key. Run this in the same terminal used for the requests below:

**macOS / Linux:**
```shell
export TELNYX_API_KEY=“YOUR_TELNYX_API_KEY”
```

**Windows PowerShell:**
```powershell
$env:TELNYX_API_KEY=“YOUR_TELNYX_API_KEY”
```
Keep the key on the server or in a local environment variable. Do not commit it to source control or include it in browser or mobile application code.

## Send a Chat Completion
These examples use `zai-org/GLM-5.3-Flash`. See [Available Models](https://developers.telnyx.com/docs/inference/models) for model IDs and capabilities, or [list models through the API](https://developers.telnyx.com/api-reference/openai-chat/get-available-models-openai-compatible).
### Using cURL (no SDK required)
Run this in a macOS or Linux shell:
```shell
curl --request POST \
  --url “https://api.telnyx.com/v2/ai/openai/chat/completions” \
  --header ”Authorization: Bearer $TELNYX_API_KEY” \
  --header ”Content-Type: application/json” \
  --data {
    “model”: “zai-org/GLM-5.3-Flash”,
    “messages”: [
      {“role”: “user”, ”content”: “Describe Telnyx in one sentence.”}
    ]
  }’
```
A successful request returns JSON with the answer in `choices[0].message.content`. The `usage` object reports token counts. The answer text varies between requests.
### Using the Python SDK
Create a virtual environment and install the OpenAI SDK:

**macOS / Linux:**
```shell
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade openai
```

**Windows PowerShell:**
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade openai
```
Save this as `quickstart.py`:
```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ[“TELNYX_API_KEY”],
    base_url=“https://api.telnyx.com/v2/ai/openai”,
)

response = client.chat.completions.create(
    model=“zai-org/GLM-5.3-Flash”,
    messages=[
        {“role”: “user”, ”content”: “Describe Telnyx in one sentence.”}
    ],
)

print(response.choices[0].message.content)
```
Run it in the activated environment:
```shell
python quickstart.py
```
The script prints the model’s final answer. A reasoning model may take time to produce it; use streaming below to see output as it arrives.

## Stream the Response (Optional)
In `quickstart.py`, keep the imports and `client` setup, then replace the request and final `print` with this code. Run `python quickstart.py` again:
```python
stream = client.chat.completions.create(
    model=“zai-org/GLM-5.3-Flash”,
    messages=[
        {“role”: “user”, ”content”: “Describe Telnyx in one sentence.”}
    ],
    stream=True,
)

reasoning_started = False
answer_started = False
for chunk in stream:
    if not chunk.choices:
        continue
    delta = chunk.choices[0].delta
    reasoning = getattr(delta, “reasoning_content”, None)
    if reasoning:
        if not reasoning_started:
            print(“--- reasoning ---")
            reasoning_started = True
        print(reasoning, end=””, flush=True)
    if delta.content:
        if not answer_started:
            print(“\n--- answer ---")
            answer_started = True
        print(delta.content, end=””, flush=True)
print()
```
Reasoning models can return `reasoning_content` separately from the final answer in `content`: on `message` for a non-streaming response, or `delta` when streaming. Models without reasoning omit this field. The example prints both separately so the reasoning phase does not appear silent. Omit the reasoning print block to display only the answer in an application.
The examples use the model’s default reasoning effort. Set `reasoning_effort` only to a value supported by the selected model — the model list returns each model’s accepted values as `supported_reasoning_efforts`; an unsupported value returns a `400` error naming the value and the accepted set.

## Troubleshooting

| Symptom | What to check |
|:--------|:--------------|
| `KeyError: ‘TELNYX_API_KEY’` | Set the environment variable in the terminal running Python, then rerun the script. |
| Authentication fails (`401`) | Use an active Telnyx API v2 key and the Telnyx base URL. Check whether the key has expired or been revoked. |
| The request rejects a model or parameter | Copy the exact model ID from [Available Models](https://developers.telnyx.com/docs/inference/models), and check supported parameters in the [API reference](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible). |
| Rate limit reached (`429`) | Reduce request volume and retry with backoff. See [Inference rate limits](https://developers.telnyx.com/docs/inference/rate-limits). |
| No answer appears yet | A reasoning model can emit `reasoning_content` before `content`. Use the streaming example to see progress. If `finish_reason` is `length`, increase `max_tokens`; this budget includes both reasoning and answer tokens. |

## Continue the Conversation
Send prior turns in `messages` to preserve context. Use `system` for model instructions, `user` for input, `assistant` for previous responses, and `tool` for function results. See [Function Calling](https://developers.telnyx.com/docs/inference/functions) to connect the model to application code.

## What Next?

| I want to... | Go to |
|:-------------|:------|
| Build a voice assistant | [Voice Assistant Quickstart](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant) |
| Call custom code from the model | [Function Calling](https://developers.telnyx.com/docs/inference/functions) / [Streaming Functions](https://developers.telnyx.com/docs/inference/streaming-functions) |
| Ground responses in documents | [Embeddings](https://developers.telnyx.com/docs/inference/embeddings) |
| Identify themes in data | [Clusters](https://developers.telnyx.com/docs/inference/clusters) |
| Browse all models | [Available Models](https://developers.telnyx.com/docs/inference/models) |
| Check costs and limits | [Inference Pricing](https://developers.telnyx.com/docs/inference/models/pricing) / [Spending Limits](https://developers.telnyx.com/docs/inference/spending-limits) |

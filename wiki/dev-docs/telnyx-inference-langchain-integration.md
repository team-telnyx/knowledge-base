---
title: Telnyx Inference LangChain Integration
summary: Integrate LangChain with the Telnyx Inference API by configuring LangChain's
  OpenAI-compatible ChatOpenAI with the Telnyx base URL and API key. The examples
  cover installation, streaming chat, tool/function calling, and message-based streaming.
sources:
- url: https://developers.telnyx.com/docs/inference/langchain-integration
updated_at: 2026-12-15T16:10:21Z
---

# Telnyx Inference LangChain Integration

Integrate LangChain with the Telnyx Inference API by configuring LangChain's OpenAI-compatible ChatOpenAI with the Telnyx base URL and API key. The examples cover installation, streaming chat, tool/function calling, and message-based streaming.

The Telnyx Inference API is OpenAI-compatible. Use LangChain's `ChatOpenAI` by setting the Telnyx `base_url` (`https://api.telnyx.com/v2/ai/openai`) and a Telnyx API key (`TELNYX_API_KEY`). The `model` parameter accepts inference model identifiers such as `zai-org/GLM-5.3-Flash`, and `reasoning_effort` can be passed to control reasoning depth. See the [Telnyx Inference docs](https://developers.telnyx.com/docs/inference/langchain-integration) for reference.

## Setup

Install the required LangChain package:

```shell
pip install langchain-openai
```

## Basic Usage

Authenticate with LangChain's `ChatOpenAI`, pointing it at the Telnyx endpoint, then stream chat completions:

```python
import os
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="https://api.telnyx.com/v2/ai/openai",
    api_key=os.getenv("TELNYX_API_KEY"),
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
)

for chunk in llm.stream("Help me plan my vacation"):
    print(chunk.content, end="", flush=True)
```

## Function Calling

Bind tools with LangChain's `tool` decorator and `bind_tools`, then invoke the LLM to trigger tool calls:

```python
import os
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

@tool
def get_weather(location: str) -> str:
    """Get the current weather for a location."""
    return f"The weather in {location} is sunny and 72°F."

llm_with_tools = ChatOpenAI(
    base_url="https://api.telnyx.com/v2/ai/openai",
    api_key=os.getenv("TELNYX_API_KEY"),
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
).bind_tools([get_weather])

result = llm_with_tools.invoke("What's the weather in Chicago?")
print(result.tool_calls)
```

## Streaming

Stream responses using LangChain message objects instead of plain strings:

```python
from langchain_core.messages import HumanMessage

messages = [HumanMessage(content="Explain quantum computing in 3 sentences")]
for chunk in llm.stream(messages):
    print(chunk.content, end="", flush=True)
```

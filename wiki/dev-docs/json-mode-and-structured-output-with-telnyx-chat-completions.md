---
title: JSON Mode and Structured Output with Telnyx Chat Completions
summary: How to guarantee structured JSON output from the Telnyx OpenAI-compatible
  chat completions API using json_schema (with or without Pydantic), schema-less json_object
  mode, enums, additionalProperties:false, and how reasoning model output is separated
  from the parsed JSON.
sources:
- url: https://developers.telnyx.com/docs/inference/json-mode
updated_at: 2026-12-15T16:10:23Z
---

# JSON Mode and Structured Output with Telnyx Chat Completions

How to guarantee structured JSON output from the Telnyx OpenAI-compatible chat completions API using json_schema (with or without Pydantic), schema-less json_object mode, enums, additionalProperties:false, and how reasoning model output is separated from the parsed JSON.

The Telnyx [chat completions API](https://developers.telnyx.com/docs/api-reference/openai-chat/create-a-chat-completion-openai-compatible) supports the OpenAI `response_format` parameter so you can force the model to return JSON that matches a schema you control. For Telnyx-hosted models, use `response_format` with `"type": "json_schema"` (or the schema-less `"type": "json_object"`). Note that the vLLM/SGLang compatibility fields `guided_json`, `guided_choice`, and `guided_regex` are accepted but **not enforced** for Telnyx-hosted models today — a request carrying them is served as a plain chat completion, so the model may return free text that ignores the schema. Prefer `response_format`.

## Configuring the Client

Set the `TELNYX_API_KEY` environment variable and point the OpenAI SDK at the Telnyx endpoint:

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("TELNYX_API_KEY"),
    base_url="https://api.telnyx.com/v2/ai/openai",
)
```

The examples below use `zai-org/GLM-5.3-Flash`, a reasoning model. The model's chain-of-thought is returned separately in `choices[0].message.reasoning_content` and never appears inside `choices[0].message.content`, so your parsed JSON stays clean. Read the reasoning alongside the structured output:

```python
message = chat_completion.choices[0].message
if getattr(message, "reasoning_content", None):
    print("reasoning:", message.reasoning_content)
print(message.content)  # the structured output
```

## Sentiment Analysis with an Enum Schema

One of the simplest forms of structured output is multiple choice. The schema below pins the classification to a single value, so the response is always `{"sentiment": "positive"}` or `{"sentiment": "negative"}`:

```python
chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
    messages=[
        {"role": "system", "content": "Classify the sentiment of this review as positive or negative."},
        {"role": "user", "content": "The staff went above and beyond! I had a great stay."}
    ],
    temperature=0.0,
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "sentiment",
            "schema": {
                "type": "object",
                "properties": {
                    "sentiment": {
                        "type": "string",
                        "enum": ["positive", "negative"]
                    }
                },
                "required": ["sentiment"],
                "additionalProperties": False
            }
        }
    }
)
print(chat_completion.choices[0].message.content)
```

```
{"sentiment": "positive"}
```

## Constraining the Full Response Shape

To capture an explanation as well, declare both properties. The `"additionalProperties": false` on the object schema forbids extra keys — without it, JSON Schema permits any additional property, so listing `sentiment` and `explanation` does not by itself forbid a third key:

```python
chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
    messages=[
        {"role": "system", "content": "First describe the sentiment of the following review and then use that to classify the sentiment as positive or negative."},
        {"role": "user", "content": "The staff went above and beyond! I had a great stay."}
    ],
    temperature=0.0,
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "sentiment_analysis",
            "schema": {
                "type": "object",
                "properties": {
                    "sentiment": {
                        "type": "string",
                        "enum": ["positive", "negative"]
                    },
                    "explanation": {"type": "string"}
                },
                "required": ["sentiment", "explanation"],
                "additionalProperties": False
            }
        }
    }
)
print(chat_completion.choices[0].message.content)
```

```
{
  "sentiment": "positive",
  "explanation": "The review mentions that the staff went above and beyond and the user had a great stay, which indicates a positive sentiment."
}
```

## Using Pydantic Models

For practical use, generate the JSON Schema from a Pydantic model rather than writing it by hand. `extra='forbid'` makes the model equivalent to `additionalProperties: false`:

```python
from enum import Enum
from pydantic import BaseModel, ConfigDict

class Sentiment(str, Enum):
    positive = 'positive'
    negative = 'negative'

class SentimentAnalysis(BaseModel):
    model_config = ConfigDict(extra='forbid')
    explanation: str
    sentiment: Sentiment

chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
    messages=[
        {"role": "system", "content": "First describe the sentiment of the following review and then use that to classify the sentiment as positive or negative."},
        {"role": "user", "content": "The staff went above and beyond! I had a great stay."}
    ],
    temperature=0.0,
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "SentimentAnalysis",
            "schema": SentimentAnalysis.model_json_schema()
        }
    }
)
print(chat_completion.choices[0].message.content)
```

## Schema-less JSON Mode

When you do not need a strict schema, use the schema-less JSON object mode. Include an instruction to respond in JSON and set `temperature=0.0` for deterministic output:

```python
chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    reasoning_effort="high",
    messages=[
        {"role": "system", "content": "First describe the sentiment of the following review and then use that to classify the sentiment as positive or negative. Please respond using a JSON object."},
        {"role": "user", "content": "The staff went above and beyond! I had a great stay."}
    ],
    temperature=0.0,
    response_format={"type": "json_object"}
)
print(chat_completion.choices[0].message.content)
```

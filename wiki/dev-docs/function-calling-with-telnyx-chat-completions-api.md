---
title: Function Calling with Telnyx Chat Completions API
summary: Guides connecting LLMs to external tools via the chat completions API using
  the tools field, covering function definition, model selection, execution, and result
  integration with Python examples.
sources:
- url: https://developers.telnyx.com/docs/inference/functions
updated_at: 2026-12-15T16:10:09Z
---

# Function Calling with Telnyx Chat Completions API

Guides connecting LLMs to external tools via the chat completions API using the tools field, covering function definition, model selection, execution, and result integration with Python examples.

## Introduction

Using the `tools` field in the [chat completions API](https://api.telnyx.com/v2/ai/openai), you can enable a language model to choose functions to call. The API does not call the function itself—it returns the arguments needed for you to execute the function. Of the open-source language models hosted on Telnyx, `zai-org/GLM-5.3-Flash` is especially good at calling functions. Every model in the API supports the `tools` interface.

## Tool Choice Options

The `tool_choice` parameter controls how the model handles tool selection:
- `required`: forces the model to choose a tool
- `none`: prevents the model from choosing a tool
- `auto`: lets the model decide to call a function or not

## Defining a Function

Functions are passed via the `tools` array, where each tool describes its type, name, description, and parameters using JSON Schema. The example below defines a `get_current_weather` function and sends it to the model.

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("TELNYX_API_KEY"),
    base_url="https://api.telnyx.com/v2/ai/openai",
)

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_current_weather",
            "description": "Get the current weather",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "The city and state, e.g. San Francisco, CA",
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "The temperature unit to use",
                    },
                },
                "required": ["location", "unit"],
            },
        }
    }
]

messages = [
    {"role": "user", "content": "How is the weather in Chicago?"}
]

chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    messages=messages,
    reasoning_effort="high",
    tools=tools,
    tool_choice="auto"
)
print(chat_completion.choices[0].message)
```

A successful function call returns a message with a populated `tool_calls` field containing the function name and arguments.

## Defining Functions Programmatically

Instead of manually writing JSON schema, you can generate tool definitions from executable Python functions using a helper like `func_to_tool`, which inspects function signatures and docstrings.

```python
import inspect
import json
from typing import Literal

from openai import OpenAI
from pydantic import create_model

def func_to_tool(f):
    kw = {
        n: (o.annotation, ... if o.default==inspect.Parameter.empty else o.default)
        for n, o in inspect.signature(f).parameters.items()
    }
    s = create_model(f.__name__, **kw).model_json_schema()
    tool_json = {
        "type": "function",
        "function": {
            "name": s["title"],
            "description": inspect.getdoc(f),
            "parameters": s
        }
    }
    return tool_json

temp_unit = Literal["celsius", "fahrenheit"]

def get_current_weather(location: str, unit: temp_unit = "fahrenheit"):
    """Get the current weather in a given location"""
    if "tokyo" in location.lower():
        return json.dumps({"location": "Tokyo", "temperature": "10", "unit": unit})
    elif "san francisco" in location.lower():
        return json.dumps({"location": "San Francisco", "temperature": "72", "unit": unit})
    elif "chicago" in location.lower():
        return json.dumps({"location": "Chicago", "temperature": "22", "unit": unit})
    else:
        return json.dumps({"location": location, "temperature": "unknown"})

tools = [func_to_tool(get_current_weather)]
messages = [
    {"role": "user", "content": "How is the weather in Chicago?"}
]
chat_completion = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    messages=messages,
    reasoning_effort="high",
    tools=tools,
    tool_choice="auto"
)
print(chat_completion.choices[0].message)
```

## Executing Functions

After the model returns a tool call, execute it locally and append both the assistant message and the tool result to the conversation before sending the next request.

```python
assistant_message = chat_completion.choices[0].message
tool_calls = assistant_message.tool_calls
content = assistant_message.content
if tool_calls:
    messages.append(assistant_message)
    available_functions = {"get_current_weather": get_current_weather}
    for tool_call in tool_calls:
        function_name = tool_call.function.name
        function_to_call = available_functions[function_name]
        function_args = json.loads(tool_call.function.arguments)
        function_response = function_to_call(**function_args)
        messages.append(
            {
                "tool_call_id": tool_call.id,
                "role": "tool",
                "name": function_name,
                "content": function_response,
            }
        )
    second_chat_completion = client.chat.completions.create(
        model="zai-org/GLM-5.3-Flash",
        messages=messages,
        reasoning_effort="high",
    )
    print(second_chat_completion.choices[0].message.content)
else:
    print(content)
```

This final request returns the model's answer incorporating the function output:

```
It's 22°F in Chicago.
```

For full API details, see the [Telnyx Chat Completions documentation](https://developers.telnyx.com/docs/inference/functions).

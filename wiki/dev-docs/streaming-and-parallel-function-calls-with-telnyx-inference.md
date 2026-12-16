---
title: Streaming and Parallel Function Calls with Telnyx Inference
summary: Learn how to stream tool calls and execute multiple function calls in parallel
  using the Telnyx Inference API. This guide builds on basic function calling by showing
  how to handle streaming responses, manage concurrent tool execution, and integrate
  results back into a conversation flow.
sources:
- url: https://developers.telnyx.com/docs/inference/streaming-functions
updated_at: 2026-12-15T16:11:15Z
---

# Streaming and Parallel Function Calls with Telnyx Inference

Learn how to stream tool calls and execute multiple function calls in parallel using the Telnyx Inference API. This guide builds on basic function calling by showing how to handle streaming responses, manage concurrent tool execution, and integrate results back into a conversation flow.

## Overview

This tutorial extends [basic function calling] by demonstrating **streaming tool calls** and **parallel execution**. It uses the [Telnyx chat completions API] to run a `sleep` and a `dream` function concurrently—sleeping locally while making a parallel LLM request.

Set your `TELNYX_API_KEY` environment variable before running the code.

## Function Setup

Two async functions are defined for parallel execution:

- `sleep(seconds)` — waits for the given number of seconds using `asyncio`.
- `dream(subject)` — calls the Telnyx chat completions endpoint to generate a brief dream description.

The `func_to_tool` helper converts Python functions into the JSON schema expected by the `tools` field of the API:

```python
import os, inspect, json, asyncio
from openai import AsyncOpenAI
from pydantic import create_model

API_KEY = os.getenv("TELNYX_API_KEY")
BASE_URL = "https://api.telnyx.com/v2/ai/openai"
MODEL = "zai-org/GLM-5.3-Flash"
client = AsyncOpenAI(api_key=API_KEY, base_url=BASE_URL)

def func_to_tool(f):
    kw = {n: (o.annotation, ...) if o.default == inspect.Parameter.empty else (o.annotation, o.default)
          for n, o in inspect.signature(f).parameters.items()}
    schema = create_model(f.__name__, **kw).model_json_schema()
    return {"type": "function", "function": {"name": schema["title"], "description": inspect.getdoc(f), "parameters": schema}}
```

## Handling Streaming Tool Calls

The `handle_tool_calls` function processes streamed chunks from the chat completions response. Multiple tool calls are identified using the `index` attribute on each chunk. As arguments stream in, the function attempts to parse them as JSON. Once valid JSON is detected, it schedules an async task (only once per tool call ID).

> **Note:** Telnyx guarantees valid JSON for tool calls, eliminating the need for retries or fuzzy matching.

```python
async def handle_tool_calls(chat_completion, function_map):
    tool_calls = []
    tasks = []
    tasked_tool_ids = set()
    async for chunk in chat_completion:
        delta = chunk.choices[0].delta
        if delta and delta.tool_calls:
            for tcchunk in delta.tool_calls:
                index = tcchunk.index or 0
                if len(tool_calls) <= index:
                    tool_calls.append({"id": "", "type": "function", "function": {"name": "", "arguments": ""}})
                tc = tool_calls[index]
                if tcchunk.id:
                    tc["id"] += tcchunk.id
                if tcchunk.function.name:
                    tc["function"]["name"] += tcchunk.function.name
                if tcchunk.function.arguments:
                    tc["function"]["arguments"] += tcchunk.function.arguments
                    try:
                        kwargs = json.loads(tc["function"]["arguments"])
                    except json.JSONDecodeError:
                        continue
                    else:
                        if tc["id"] not in tasked_tool_ids:
                            func_name = tc["function"]["name"]
                            task = asyncio.create_task(func_wrapper(function_map[func_name], tc["id"], **kwargs))
                            tasks.append(task)
                            tasked_tool_ids.add(tc["id"])
    return tool_calls, tasks
```

## Executing Tasks in Parallel

The `execute_tasks` function runs all scheduled tasks concurrently using `asyncio.as_completed`, collecting results as they finish for early feedback:

```python
async def func_wrapper(func, tool_call_id, **kwargs):
    result = await func(**kwargs)
    return tool_call_id, func.__name__, result

async def execute_tasks(tasks):
    results = []
    for task in asyncio.as_completed(tasks):
        tool_call_id, func_name, result = await task
        results.append({"tool_call_id": tool_call_id, "role": "tool", "name": func_name, "content": result})
    return results
```

## Full Example

The `main` function ties it together: it sends a prompt, streams tool calls, executes them in parallel, then sends results back to the LLM for a final streamed response:

```python
async def main():
    prompt = "Take a quick 10 second power nap and dream about Telnyx. Then write a haiku about it!"
    messages = [{"role": "user", "content": prompt}]
    functions = [sleep, dream]
    function_map = {f.__name__: f for f in functions}
    tools = [func_to_tool(func) for func in functions]
    chat_completion = await client.chat.completions.create(
        model=MODEL, messages=messages, reasoning_effort="high",
        tools=tools, tool_choice="required", stream=True)
    tool_calls, tasks = await handle_tool_calls(chat_completion, function_map)
    messages.append({"role": "assistant", "tool_calls": tool_calls})
    task_results = await execute_tasks(tasks)
    messages.extend(task_results)
    second_chat_completion = await client.chat.completions.create(
        model=MODEL, messages=messages, reasoning_effort="high", stream=True)
    async for chunk in second_chat_completion:
        delta = chunk.choices[0].delta
        if getattr(delta, "reasoning_content", None):
            print(delta.reasoning_content, end="", flush=True)
        if delta.content:
            print(delta.content, end="", flush=True)
```

Sample output shows `sleep` was detected first but `dream` completed faster:

```
Detected function: sleep
Executing sleep with {'seconds': 10}
Detected function: dream
Executing dream with {'subject': 'Telnyx'}
Executed dream, results: In my dream, I was walking through a futuristic cityscape...
Executed sleep, results: I slept for 10 seconds!
Here is a haiku about Telnyx:
Telnyx city glows
Voices whisper through the air
Connected we stand
```

For full details and the complete source, see the [Telnyx documentation].

[basic function calling]: /docs/inference/functions
[Telnyx chat completions API]: /api-reference/openai-chat/create-a-chat-completion-openai-compatible
[Telnyx documentation]: https://developers.telnyx.com/docs/inference/streaming-functions

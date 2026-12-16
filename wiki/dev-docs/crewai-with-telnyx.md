---
title: CrewAI with Telnyx
summary: Guide to using Telnyx as an OpenAI-compatible LLM backend for CrewAI agents,
  covering installation, environment configuration, per-agent setup, and tool calling.
sources:
- url: https://developers.telnyx.com/docs/inference/crewai
updated_at: 2026-12-15T16:09:22Z
---

# CrewAI with Telnyx

Guide to using Telnyx as an OpenAI-compatible LLM backend for CrewAI agents, covering installation, environment configuration, per-agent setup, and tool calling.

## Install CrewAI

Install the CrewAI library via pip:

```shell
pip install crewai
```

## Configure Environment Variables

Set the following environment variables for global routing through Telnyx:

```shell
export TELNYX_API_KEY=your_telnyx_api_key
export OPENAI_BASE_URL=https://api.telnyx.com/v2/ai/openai
```

These variables allow CrewAI to communicate with Telnyx's OpenAI-compatible API endpoint. The `TELNYX_API_KEY` authenticates requests, while `OPENAI_BASE_URL` directs client calls to Telnyx's inference API.

## Configure Per-Agent

Alternatively, configure a Telnyx-backed LLM per agent using CrewAI's `LLM` class:

```python
import os
from crewai import Agent, Task, Crew, LLM

llm = LLM(
    model="zai-org/GLM-5.3-Flash",
    base_url="https://api.telnyx.com/v2/ai/openai",
    api_key=os.getenv("TELNYX_API_KEY"),
    reasoning_effort="high",
)

researcher = Agent(
    role="Research Analyst",
    goal="Find and analyze information",
    backstory="You are an experienced research analyst.",
    llm=llm,
)

writer = Agent(
    role="Technical Writer",
    goal="Write clear, accurate reports",
    backstory="You are a skilled technical writer.",
    llm=llm,
)

research_task = Task(
    description="Research the latest trends in AI infrastructure",
    agent=researcher,
)

write_task = Task(
    description="Write a summary report based on the research findings",
    agent=writer,
)

crew = Crew(agents=[researcher, writer], tasks=[research_task, write_task])
result = crew.kickoff()
print(result)
```

The `LLM` object specifies the Telnyx endpoint via `base_url`, authenticates with `api_key`, and uses `reasoning_effort` to control reasoning depth when supported by the selected model.

## Tool Calling

Define custom tools for agents using the `@tool` decorator:

```python
from crewai.tools import tool

@tool("Search the web")
def search_web(query: str) -> str:
    """Search the web for information."""
    return f"Results for: {query}"

researcher = Agent(
    role="Research Analyst",
    goal="Find and analyze information",
    backstory="You are an experienced research analyst.",
    llm=llm,
    tools=[search_web],
)
```

Tools can be attached to agents during creation by passing them in the `tools` list. See the [Telnyx documentation](https://developers.telnyx.com/docs/inference/crewai) for full usage details and updates.

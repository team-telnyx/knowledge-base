---
title: Telnyx Inference API Integrations
summary: The Telnyx Inference API is OpenAI-compatible, allowing SDK and framework
  configuration using the Telnyx base URL and API key. This enables integration with
  tools like OpenAI SDK, LangChain, LlamaIndex, CrewAI, and LiveKit.
sources:
- url: https://developers.telnyx.com/docs/inference/integrations
updated_at: 2026-12-15T16:10:10Z
---

# Telnyx Inference API Integrations

The Telnyx Inference API is OpenAI-compatible, allowing SDK and framework configuration using the Telnyx base URL and API key. This enables integration with tools like OpenAI SDK, LangChain, LlamaIndex, CrewAI, and LiveKit.

## Quick Reference

| Framework | Configuration | Guide |
|-----------|-------------|-------|
| OpenAI SDK | `base_url` in client constructor | Inference API Quickstart |
| LangChain | `base_url` in `ChatOpenAI` | LangChain |
| LlamaIndex | `api_base` in `OpenAILike` | LlamaIndex |
| CrewAI | `OPENAI_BASE_URL` env var or `base_url` in LLM | CrewAI |
| LiveKit | Telnyx as LLM provider | LiveKit |

## Environment Variables

Configure the OpenAI SDK for Telnyx Inference using environment variables:

```shell
export OPENAI_API_KEY=your_telnyx_api_key
export OPENAI_BASE_URL=https://api.telnyx.com/v2/ai/openai
```

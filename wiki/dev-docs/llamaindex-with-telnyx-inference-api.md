---
title: LlamaIndex with Telnyx Inference API
summary: Guide for using the Telnyx Inference API with LlamaIndex via the OpenAI-compatible
  OpenAILike class, including setup, chat usage, and RAG integration.
sources:
- url: https://developers.telnyx.com/docs/inference/llama-index
updated_at: 2026-12-15T16:10:23Z
---

# LlamaIndex with Telnyx Inference API

Guide for using the Telnyx Inference API with LlamaIndex via the OpenAI-compatible OpenAILike class, including setup, chat usage, and RAG integration.

## Overview

The Telnyx Inference API is OpenAI-compatible, allowing you to use it with LlamaIndex by configuring the `OpenAILike` class with the Telnyx `api_base` URL and API key. This enables access to models such as `zai-org/GLM-5.3-Flash` through LlamaIndex's abstractions.

## Setup

Install the required packages:

```shell
pip install llama-index-core llama-index-llms-openai-like
```

## Usage

Configure the `OpenAILike` instance with the Telnyx endpoint, your API key, and the desired model:

```python
import os
from llama_index.llms.openai_like import OpenAILike
from llama_index.core.llms import ChatMessage

llm = OpenAILike(
    api_base="https://api.telnyx.com/v2/ai/openai",
    api_key=os.getenv("TELNYX_API_KEY"),
    model="zai-org/GLM-5.3-Flash",
    additional_kwargs={"reasoning_effort": "high"},
    is_chat_model=True,
)

chat = llm.stream_chat([ChatMessage(role="user", content="Help me plan my vacation")])
for chunk in chat:
    print(chunk.delta, end="")
```

## RAG with Embeddings

For retrieval-augmented generation, combine the Telnyx Inference API with [Telnyx Embeddings](/docs/inference/embeddings). Refer to the [Embeddings guide](/docs/inference/embeddings) for details on document upload and indexing.

## References

- [Telnyx Inference API documentation](https://developers.telnyx.com/docs/inference)
- [Telnyx Embeddings documentation](/docs/inference/embeddings)

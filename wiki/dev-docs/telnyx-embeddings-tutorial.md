---
title: Telnyx Embeddings Tutorial
summary: A step-by-step guide to uploading documents to Telnyx Storage, transforming
  them into embeddings for language model retrieval, and chatting over embedded content
  using the Telnyx AI API.
sources:
- url: https://developers.telnyx.com/docs/inference/embeddings
updated_at: 2026-12-15T16:10:03Z
---

# Telnyx Embeddings Tutorial

A step-by-step guide to uploading documents to Telnyx Storage, transforming them into embeddings for language model retrieval, and chatting over embedded content using the Telnyx AI API.

## Overview

This tutorial walks through the process of:

- Uploading documents to [Telnyx Storage](https://telnyx.com/products/cloud-storage)
- Transforming those documents into embeddings, enabling a language model to retrieve relevant sections
- Providing the storage bucket as context for the language model

## Upload Your Documents

You can upload objects to Telnyx's S3-Compatible storage API using the [quickstart guide](https://developers.telnyx.com/docs/cloud-storage/quick-start) or via the [drag-and-drop interface in the portal](https://portal.telnyx.com/#/storage/buckets).

## Embed Your Documents

After uploading your documents, you can [embed them via API](https://developers.telnyx.com/api-reference/embeddings/embed-documents#embed-documents) or by clicking the "Embed for AI Use" button in the portal while viewing your storage bucket's contents.

Behind the scenes, your documents are processed into sections, and each section is embedded based on its contents. When a user asks a language model a question, the most relevant sections of documents from the bucket are automatically provided as context to help answer the question.

## Chat Over Your Documents

Once your documents are embedded, you can test the setup in the [AI Playground in the portal](https://portal.telnyx.com/#/ai/playground) by selecting your embedded bucket from the storage dropdown.

You can also interact with embeddings programmatically via the [chat completions API](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible). Below is a Python example:

Before running the code, ensure the `TELNYX_API_KEY` environment variable is set, and update the `question` and `bucket` variables accordingly.

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("TELNYX_API_KEY"),
    base_url="https://api.telnyx.com/v2/ai/openai",
)

question = "<ADD QUESTION HERE>"
bucket = "<ADD EMBEDDED BUCKET HERE>"
chat_completion = client.chat.completions.create(
  messages=[
    {
        "role": "user",
        "content": question
    }
  ],
  model="zai-org/GLM-5.3-Flash",
  reasoning_effort="high",
  stream=True,
  tools=[
    {
        "type": "retrieval",
        "retrieval": {
            "bucket_ids": [bucket]
        }
    }
  ]
)

for chunk in chat_completion:
  if chunk.choices[0].delta.content:
    print(chunk.choices[0].delta.content, end="", flush=True)
```

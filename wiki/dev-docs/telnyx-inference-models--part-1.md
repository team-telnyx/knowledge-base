---
title: Telnyx Inference Models
summary: Open-weight LLMs hosted on Telnyx GPU infrastructure. Chat models are accessible
  via the OpenAI-compatible Chat Completions API; embedding models via the embeddings
  endpoints. This page covers available chat and embedding models, pricing and service
  tiers, and regional routing and data residency.
sources:
- url: https://developers.telnyx.com/docs/inference/models
- url: https://developers.telnyx.com/docs/inference/models/pricing
- url: https://developers.telnyx.com/docs/inference/models/regions
updated_at: 2026-12-15T16:10:53Z
---

# Telnyx Inference Models

*Part 1 of 2 — see also: [Part 2](telnyx-inference-models--part-2.md)*

Open-weight LLMs hosted on Telnyx GPU infrastructure. Chat models are accessible via the OpenAI-compatible Chat Completions API; embedding models via the embeddings endpoints. This page covers available chat and embedding models, pricing and service tiers, and regional routing and data residency.

## Chat Models

All chat models are accessible via the [Chat Completions API](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible) (OpenAI-compatible). For supported service tiers, see Service Tiers. For per-model token rate limits, see Inference Token Rate Limits.

Not every model here is available to AI Assistants, and of the assistant models only a subset is verified for voice calls — see Voice AI Models and Choose Models for a Voice Assistant.

| Model ID | Parameters | Context Length | Best For | Voice AI |
|----------|:----------:|:--------------:|----------|:--------:|
| `zai-org/GLM-5.3-Flash` | 320B | 1M | Efficient multimodal coding and agentic workflows **(Recommended)** | Default for assistants |
| `zai-org/GLM-5.3` | 753.9B | 1M | Complex coding and long-horizon agent tasks | Not available for assistants |
| `moonshotai/Kimi-K3.1-Pro` | 2.8T | 1M | Coding, reasoning, and multimodal work | Not available for assistants |
| `moonshotai/Kimi-K3` | 2.8T | 1M | State-of-the-art open-weight intelligence for coding, reasoning, and multimodal work | Not available for assistants |
| `moonshotai/Kimi-K2.6` | 1.0T | 256K | Voice AI | Verified |
| `zai-org/GLM-5.2` | 753.9B | 1M | Coding, reasoning, tool-heavy voice assistants, 1M context window | Verified |
| `MiniMaxAI/MiniMax-M3-MXFP8` | 428B | 1M | Cheapest while maintaining high intelligence | Not available for assistants |
| `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 552B backbone | 1M | Low-latency multimodal inference | Not available for assistants |
| `Qwen/Qwen3.8-27B` | 27B | 256K | Multimodal coding and visual understanding across documents, diagrams, and video | Not supported |
| `google/gemma-4-31B-it` | 31.3B | 128K | Text generation, Voice AI | Verified |
| `google/gemma-4-26B-A4B-it` | 25.8B | 256K | Efficient text generation | Not verified for voice |

### Reasoning on chat models

Reasoning (thinking) behavior differs by surface. Reasoning models return their chain-of-thought in a separate `reasoning_content` field on chat completions (see Getting Started), but reasoning is always disabled on voice calls and cannot be enabled there — see Reasoning on Voice Calls.

Reasoning models accept a subset of the `reasoning_effort` vocabulary. The model list returns each model's accepted values as `supported_reasoning_efforts` (for example, `deepseek-ai/DeepSeek-V4.1-Flash` accepts `none`, `low`, `high`, and `max`); an unsupported value is rejected with a `400` error naming the value and the accepted set.

## Preview Chat Models

Preview models in the [model catalog](https://developers.telnyx.com/api-reference/openai-chat/get-available-models-openai-compatible) are available for use, but may not remain supported long term.

| Model ID | Parameters | Context Length | Best For | Voice AI |
|----------|:----------:|:--------------:|----------|:--------:|
| `openai/gpt-oss-120b` | 117B | 128K | Open-weight reasoning | Not available for assistants |

## Embedding Models

All three embedding models are available on the OpenAI-compatible [Create embeddings](https://developers.telnyx.com/api-reference/openai-embeddings/create-embeddings) endpoint (`POST /v2/ai/openai/embeddings`); [List embedding models](https://developers.telnyx.com/api-reference/openai-embeddings/list-embedding-models) returns the current list programmatically. See also Embeddings.

| Model ID | Dimensions | Context Length | Best For |
|----------|:----------:|:--------------:|----------|
| `Qwen/Qwen3-Embedding-8B` | 4096 | 8,192 tokens | Multilingual and code retrieval; supports custom output dimensions via the `dimensions` parameter |
| `thenlper/gte-large` | 1024 | 512 tokens | Text embeddings |
| `intfloat/multilingual-e5-large` | 1024 | 512 tokens | Multilingual text embeddings |

When you embed a Telnyx Storage bucket for AI use, the `embedding_model` field accepts `thenlper/gte-large` and `intfloat/multilingual-e5-large` only, and defaults to `intfloat/multilingual-e5-large`. `Qwen/Qwen3-Embedding-8B` is available on the OpenAI-compatible embeddings endpoint only.

Inputs longer than the model's context length are rejected with a `400` error on the OpenAI-compatible endpoint.

## Service Tiers

Pay-per-token. No minimums, no commitments. For current per-model pricing, see [telnyx.com/pricing/inference-api](https://telnyx.com/pricing/inference-api).

For standard Inference API requests, omitting `service_tier` uses `default`. Set `service_tier` to choose another tier supported by the model.

| Service tier | Request value | Pricing and workload |
|--------------|---------------|----------------------|
| Flex | flex | Lower-cost inference for workloads that can tolerate higher latency and variable availability |
| Default | default | Standard rates for general-purpose inference |
| Priority | priority | Priority rates for latency-sensitive workloads |

Flex and Priority are available for select models. Check the model's `service_tiers` field and use the corresponding tier's rates on the [pricing page](https://telnyx.com/pricing/inference-api). See Service Tiers for model availability, request examples, and guidance on choosing a tier.

## Billing Units

| Category | Basis | Notes |
|----------|-------|-------|
| Text generation | Per 1M tokens (input + output) | Input and output priced separately; cached input tokens at a discount |
| Audio transcription | Per second of audio | Varies by model |
| Text-to-speech | Per 1M characters | Varies by voice/model |
| Embeddings | Per 1M tokens | Single rate |

## Regional Routing

GPU infrastructure spans five regions on four continents. Inference processing is latency-based, influenced by the ingress domain you call, not by your account's Data Locality setting. Telnyx will endeavor to process in the preferred region, but does not guarantee it.

| Ingress domain | Preferred region |
|----------------|--------|
| `api.telnyx.com` | US |
| `api.telnyx.eu` | EU |
| `api.telnyx.com.au` | APAC |

Calling a regional ingress domain (for example, `api.telnyx.eu`) directs requests to the nearest GPU region for that domain under normal conditions. During failover or capacity events, requests are processed at the next-lowest-latency region rather than failing.

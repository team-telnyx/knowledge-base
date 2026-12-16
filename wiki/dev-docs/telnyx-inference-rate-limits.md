---
title: Telnyx Inference Rate Limits
summary: Telnyx Inference enforces tokens-per-minute (TPM) limits for total input,
  uncached input, and output, shared per organization per model per region. Default
  limits vary by tier (Small, Medium, Large) and apply alongside a 100 RPS cap on
  the Chat Completions endpoint. This page covers tier defaults, token counting rules,
  how to read capacity headers, handling 429 responses, and requesting higher limits.
sources:
- url: https://developers.telnyx.com/docs/inference/rate-limits
updated_at: 2026-12-15T16:11:10Z
---

# Telnyx Inference Rate Limits

Telnyx Inference enforces tokens-per-minute (TPM) limits for total input, uncached input, and output, shared per organization per model per region. Default limits vary by tier (Small, Medium, Large) and apply alongside a 100 RPS cap on the Chat Completions endpoint. This page covers tier defaults, token counting rules, how to read capacity headers, handling 429 responses, and requesting higher limits.

## Rate limit overview

Telnyx Inference enforces separate tokens-per-minute (TPM) limits for three token budgets: total input, uncached input, and output. Limits are shared by all requests from the same organization, including those authenticated with different API keys. Accounts without an organization use their own account-level limits.

In addition to TPM limits, the [Chat Completions](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible) endpoint has a default limit of **100 requests per second (RPS)**. This request-rate limit applies alongside the TPM limits.

All limits are applied **per organization, per model, per region** and use fixed UTC calendar minutes that reset at the next minute boundary. Each region counts independently.

## Default limits by tier

Current defaults as of October 12, 2026. Values are tokens per minute.

| Tier | Total input TPM | Uncached input TPM | Output TPM |
| --- | ---: | ---: | ---: |
| Small | 100,000,000 | 20,000,000 | 1,000,000 |
| Medium | 40,000,000 | 8,000,000 | 400,000 |
| Large | 20,000,000 | 4,000,000 | 200,000 |

### Models by tier

| Tier | Model IDs |
| --- | --- |
| Small | `zai-org/GLM-5.3-Flash`, `deepseek-ai/DeepSeek-V4.1-Flash-1017`, `google/gemma-4-26B-A4B-it`, `google/gemma-4-31B-it`, `MiniMaxAI/MiniMax-M3-MXFP8`, `Qwen/Qwen3.8-27B`, `openai/gpt-oss-120b` |
| Medium | `zai-org/GLM-5.3`, `zai-org/GLM-5.2`, `moonshotai/Kimi-K2.6` |
| Large | `moonshotai/Kimi-K3` |

Each model has its own token counters. Models in the same tier do not share a token pool. These groupings are separate from the Service Tiers. Organization-specific limits may differ from these defaults, and additional limits can apply at the organization or service-tier level — every applicable limit must have remaining capacity.

These tables describe token limits, not model availability or guaranteed throughput. Check the [Get available models](https://developers.telnyx.com/api-reference/openai-chat/get-available-models-openai-compatible) endpoint for the current catalog. A model omitted from this table may still have limits — contact [Telnyx Support](https://support.telnyx.com) for details.

## How tokens count

| Budget | Tokens counted |
| --- | --- |
| Total input | All prompt tokens, including cached prompt tokens |
| Uncached input | Prompt tokens minus cached prompt tokens |
| Output | Generated completion tokens |

The budgets are checked independently. Cached input still consumes the total input budget. Uncached input consumes both input budgets.

For example, a completed request with 10,000 prompt tokens (including 8,000 cached) and 1,000 completion tokens consumes 10,000 total input, 2,000 uncached input, and 1,000 output tokens. Streaming output appears in the counter after completion, so reported headroom can lag concurrent usage.

These TPM limits apply to billable public Chat Completions, [Responses](https://developers.telnyx.com/api-reference/openai-chat/create-an-openai-compatible-response), and Anthropic requests. They do not apply to AI Assistants' internal LLM requests, classification, embeddings, BYOK third-party requests, or customer-supplied model endpoints. TPM limits are separate from per-request context windows and from Spending Limits.

## Read remaining capacity

When token limits are enforced, response headers describe the applicable limits and remaining tokens:

```
x-ratelimit-limit-input-tokens: 40000000
x-ratelimit-remaining-input-tokens: 39990000
x-ratelimit-limit-uncached-input-tokens: 8000000
x-ratelimit-remaining-uncached-input-tokens: 7998000
x-ratelimit-limit-output-tokens: 400000
x-ratelimit-remaining-output-tokens: 399000
x-ratelimit-reset-tokens: 23s
```

Each `limit`/`remaining` pair reports the scope with the least remaining capacity for that token type. An organization-wide limit can appear instead of the model default. `x-ratelimit-reset-tokens` is a duration until the minute resets, not a timestamp. Headers are a snapshot at check time and are returned on streaming responses and token-limit rejections. A missing header does not indicate unlimited usage.

## Handle a token-limit response

When any token counter reaches its limit, new requests receive HTTP `429 Too Many Requests`. The response identifies the exceeded budget and scope. `Retry-After` gives seconds until reset (1–60); `x-ratelimit-reset-tokens` expresses the same delay as a duration. The Anthropic endpoint uses the `rate_limit_error` error type. Rejected requests do not run the model and are not billed.

1. Pause new requests within the scope identified (organization, model, service tier, or model plus service tier). Small/Medium/Large groupings do not share a token pool.
2. Wait at least `Retry-After` seconds before retrying. Add jitter to avoid synchronized retries and bound retry attempts.
3. Reduce concurrency, prompt size, or requested output as appropriate. Prompt caching reduces uncached input usage but still consumes total input capacity.

Other capacity limits can also return HTTP 429. Inspect the response detail and headers before treating every 429 as an exhausted TPM budget.

## Request higher limits

Contact [Telnyx Support](https://support.telnyx.com) with the organization ID, model IDs, regions, service tiers, desired total-input/uncached-input/output TPM, and expected sustained and peak traffic. Include recent rate-limit headers and request IDs when investigating throttling. Do not include API keys.

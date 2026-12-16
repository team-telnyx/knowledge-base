---
title: Telnyx AI Gateway Documentation
summary: AI Gateway provides scoped inference credentials, model management, budget
  enforcement, and usage reporting for applications, supporting both Telnyx-hosted
  and bring-your-own-key (BYOK) models through OpenAI and Anthropic compatible endpoints.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-gateway
- url: https://developers.telnyx.com/docs/inference/ai-gateway/byok
- url: https://developers.telnyx.com/docs/inference/ai-gateway/controls
- url: https://developers.telnyx.com/docs/inference/ai-gateway/errors
- url: https://developers.telnyx.com/docs/inference/ai-gateway/guardrails
- url: https://developers.telnyx.com/docs/inference/ai-gateway/inference-api
- url: https://developers.telnyx.com/docs/inference/ai-gateway/management-api
- url: https://developers.telnyx.com/docs/inference/ai-gateway/quickstart
- url: https://developers.telnyx.com/docs/inference/ai-gateway/usage
updated_at: 2026-12-15T16:09:17Z
---

# Telnyx AI Gateway Documentation

AI Gateway provides scoped inference credentials, model management, budget enforcement, and usage reporting for applications, supporting both Telnyx-hosted and bring-your-own-key (BYOK) models through OpenAI and Anthropic compatible endpoints.

## Overview
AI Gateway issues scoped inference credentials to prevent sharing account-level API keys with every service. Instead, applications use token keys (`ltg_sk_...`) tied to specific token groups, users, and budgets. The gateway enforces model allowlists, rate limits, and budget caps while maintaining a durable usage ledger. Applications interact with the gateway using official OpenAI or Anthropic SDKs by changing the base URL and API key, requiring no request rewriting.

The system operates on two planes: a **management plane** for provisioning and reporting, and an **inference plane** for model requests.

| Plane | Base URL | Credential |
| :--- | :--- | :--- |
| Management | `https://api.telnyx.com/v2/llm_token_gateway` | Telnyx Account API Key |
| OpenAI Inference | `https://llm.telnyx.com/v1` | AI Gateway Token Key |
| Anthropic Inference | `https://llm.telnyx.com` | AI Gateway Token Key |

## Models
Telnyx hosts a range of models billed to your account, including `Kimi-K3.1-Pro`, `GLM-5.3`, `DeepSeek-V4.1-Flash`, `Llama-3.3-70B-Instruct`, and others. Users can also use **Bring Your Own Key (BYOK)** models from OpenAI and Anthropic by attaching a provider key to a group. BYOK requests are billed by the provider, not Telnyx, but remain subject to gateway budgets and rate limits.

## Quickstart
1. **Create a Token Group**: Define `allowed_models`, budgets, and rate limits.
2. **Issue a Token Key**: Create a key within the group. The secret is returned only once on creation.
3. **Make Inference Requests**: Use the OpenAI or Anthropic SDK with the token key.
4. **Inspect Usage**: Query spend events or summaries via the management API.
5. **Revoke Key**: Delete the key when no longer needed.

Example OpenAI SDK configuration:
```python
client = OpenAI(
    api_key=os.environ["AI_GATEWAY_TOKEN_KEY"],
    base_url="https://llm.telnyx.com/v1",
    max_retries=0
)
```

## Controls and Enforcement
Admission checks evaluate the token key, user, group, and end-user together. 
- **Budgets**: Enforced independently at key, user, group, and end-user scopes. Budgets use a flat reference rate for enforcement (USD 5/M input, USD 15/M output tokens) and are not invoices.
- **Rate Limits**: `rpm_limit` and `tpm_limit` are evaluated over rolling 60-second windows.
- **Concurrency**: `max_parallel_requests` caps simultaneous cache misses per key or group.
- **Fallbacks and Retries**: Configurable on the group level. Retries are limited to specific failure types to prevent duplicate billing.

## Bring Your Own Key (BYOK)
To use your own provider account, store the provider secret via `POST /provider_keys` and attach the key ID to a token group. 
- The secret is write-only and never returned.
- Provider keys cannot be edited; rotate by creating a new key and updating the group.
- BYOK models do not fall back to Telnyx-hosted models if the provider key is missing or unavailable.

## Guardrails
Configure policies on token groups to flag or block secrets and sensitive data (DLP) in prompts and responses.
- **Actions**: `ignore`, `flag`, or `block`.
- **Streaming**: Requires `buffered` mode to block responses.
- **Findings**: Available via the management API; findings do not include matched text.

## Usage Reporting
Usage is tracked by group, user, key, and end-user.
- **Spend Events**: Request-level details including token counts and cost.
- **Spend Summary**: Aggregated totals grouped by a specific dimension.
- **Usage Summary**: Combined report including daily/model breakdowns and guardrail counts.
- **Export**: Durable, content-free export for external collectors.

Pagination uses snapshots to ensure consistency across pages. Unknown usage (e.g., interrupted streams) retains its monetary reservation and is reported as `cost: null`.

## Errors and Handling
- **403**: Budget exceeded or blocked. Do not retry.
- **429**: Rate limit or concurrency exceeded. Honor `Retry-After`.
- **502/504**: Upstream provider errors. Fail closed; do not assume the request failed if provider work may have occurred.
- **Idempotency**: Always use the same `Idempotency-Key` for retried management mutations to avoid duplicates.
- **ETags**: Required for `PATCH` and `DELETE` operations to prevent race conditions.

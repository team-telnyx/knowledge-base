---
title: 'Agent Gateway Traffic Management: Budgets, Rate Limits, Routing, and Fallbacks'
summary: Keys and teams in Telnyx Agent Gateway carry budgets and rate limits that
  control spend and throughput, while per-request routing settings let requests retry,
  time out, and fall back across models. The instance applies the stricter of a key's
  limit and its team's limit, and per-request settings override instance defaults
  for retries, timeouts, and fallback model ordering.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/traffic/budgets-and-rate-limits
- url: https://developers.telnyx.com/docs/agent-gateway/traffic/routing-and-fallbacks
updated_at: 2026-12-15T16:32:51Z
---

# Agent Gateway Traffic Management: Budgets, Rate Limits, Routing, and Fallbacks

Keys and teams in Telnyx Agent Gateway carry budgets and rate limits that control spend and throughput, while per-request routing settings let requests retry, time out, and fall back across models. The instance applies the stricter of a key's limit and its team's limit, and per-request settings override instance defaults for retries, timeouts, and fallback model ordering.

## Budgets and Rate Limits

Keys and teams each carry a budget and rate limits. The instance applies the stricter of a key's limit and its team's limit, and refuses a model request that would exceed either.

| Field | On | What It Limits |
| --- | --- | --- |
| `max_budget` | Keys, teams | What the key or team may spend, in USD, until the budget resets. |
| `budget_resets_every` | Keys, teams | How often spend resets, as a number and a unit (`s`, `m`, `h`, or `d`), such as `30d`. |
| `requests_per_minute` | Keys, teams | Requests per minute. |
| `tokens_per_minute` | Keys, teams | Tokens per minute. |
| `max_parallel_requests` | Keys | Requests in flight at once. |

A request past a budget is refused with `422` and the error type `budget_exceeded`. A request past a rate limit is refused with `429` and a `retry-after` header (in seconds). `GET {gateway_url}/v1/models` does not count toward the limits.

A request's spend and tokens count when it completes, so the request that crosses a budget finishes and the next one is refused. A request whose prompt and `max_tokens` would exceed the tokens left in the minute is refused before it runs.

A key's or team's `spend` and `budget_resets_at` show where it stands.

Budgets enforce on instances created since 2026-10-29. Instances created before that date price every request at `0`, so spend never reaches a budget and no request is refused for one.

## Setting and Changing Limits

Limits go in the body of [`POST /v2/agent_gateways/{id}/teams`](/api-reference/agent-gateway-teams/create-a-team) or [`POST /v2/agent_gateways/{id}/keys`](/api-reference/agent-gateway-keys/create-a-key):

```json
{
  "name": "support",
  "max_budget": 50,
  "budget_resets_every": "30d",
  "requests_per_minute": 120
}
```

[`PATCH /v2/agent_gateways/{id}/keys/{key_id}`](/api-reference/agent-gateway-keys/update-a-key) and [`PATCH /v2/agent_gateways/{id}/teams/{team_id}`](/api-reference/agent-gateway-teams/update-a-team) change limits without reissuing anything. A field left out stays as it is, and `null` removes a limit.

```json
{
  "max_budget": 100
}
```

## Routing, Retries, and Timeouts

An instance sets no routing of its own. A request retries a failed request only when the request sets `num_retries`; retries run before the request falls back. A model that keeps failing is taken out of rotation for 5 seconds, and requests for it return `429` meanwhile. Without `timeout`, a non-streamed attempt fails after 30 seconds.

## Fallbacks

When a request fails and its retries are spent, the gateway tries the request's fallbacks in order. When every fallback fails, the response is the first model's error. A fallback model must be on the key's [allow list](/docs/agent-gateway/authorization/allow-lists), or the gateway refuses the request.

## Per-Request Settings

A request can set its own routing in the request body:

| Field | What It Does |
| --- | --- |
| `fallbacks` | The models to try, in order, if this request fails. An entry can be a model name, or an object with `model` and parameters that replace the request's own for that model. |
| `disable_fallbacks` | `true` skips the request's fallbacks. |
| `num_retries` | How many times to retry the request. |
| `timeout` | How long each attempt may take, in seconds. Without it, a non-streamed attempt fails after 30 seconds. |
| `stream_timeout` | The same, for a streamed request. |

## Fallback Example

This request asks `GLM-5.3-Flash` for more output tokens than it allows. Its fallback, `Qwen3.8-27B-nothink`, replaces `max_tokens` with `8`:

```bash
curl "$GATEWAY_URL/v1/chat/completions" \
  -H "Authorization: Bearer $AGW_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "GLM-5.3-Flash",
    "max_tokens": 100000000,
    "messages": [{ "role": "user", "content": "Say hi" }],
    "fallbacks": [{ "model": "Qwen3.8-27B-nothink", "max_tokens": 8 }]
  }'
```

`GLM-5.3-Flash` refused the request with `422`, and the fallback answered. After a fallback, `model` holds the Telnyx inference model that answered:

```json
{
  "id": "chatcmpl-10acb933-e5c5-42aa-aea4-82549133320a",
  "model": "Qwen/Qwen3.8-27B",
  "object": "chat.completion",
  "choices": [
    {
      "finish_reason": "length",
      "message": { "content": "Hi! How can I help you today", "role": "assistant" },
      "index": 0
    }
  ],
  "usage": { "completion_tokens": 8, "prompt_tokens": 14, "total_tokens": 22 },
  "object": "chat.completion"
}
```

Without `fallbacks`, or with `"disable_fallbacks": true`, the same request returns the `422`.

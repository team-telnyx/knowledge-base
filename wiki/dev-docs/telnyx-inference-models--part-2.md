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

*Part 2 of 2 — see also: [Part 1](telnyx-inference-models--part-1.md)*

Open-weight LLMs hosted on Telnyx GPU infrastructure. Chat models are accessible via the OpenAI-compatible Chat Completions API; embedding models via the embeddings endpoints. This page covers available chat and embedding models, pricing and service tiers, and regional routing and data residency.

## Selecting a Region Per Request

Default routing is latency-based, as above. To ask for a specific region instead, send a `region` on the request, using the same vocabulary as your account's Data Locality setting.

| `region` | Serving location | Matching ingress domain |
|----------|------------------|-------------------------|
| `USA` | United States | `api.telnyx.com` |
| `EU` | Europe | `api.telnyx.eu` |
| `AUS` | Australia | `api.telnyx.com.au` |
| `UAE` | United Arab Emirates | `api.telnyx.me` |

The `mode` parameter controls how strictly the region is applied:

**Preferred (default)** — when `region` is set without `mode`, Telnyx tries that region first and falls back to another when the model cannot be served there, so a request that would otherwise have succeeded still succeeds.

```
curl https://api.telnyx.com/v2/ai/chat/completions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "moonshotai/Kimi-K2.6",
    "messages": [{"role": "user", "content": "Hello"}],
    "region": "EU"
  }'
```

**Strict** — the request is served from that region or it fails. It is never redirected to another region.

```
curl https://api.telnyx.eu/v2/ai/chat/completions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "moonshotai/Kimi-K2.6",
    "messages": [{"role": "user", "content": "Hello"}],
    "region": "EU",
    "mode": "strict"
  }'
```

A strict request that cannot be served in the region returns **422**, with one of two error details:

```json
{ "errors": [{ "detail": "The requested model does not exist in region EU." }] }
{ "errors": [{ "detail": "The requested model is currently unavailable in region EU." }] }
```

Additional rules:

- `mode` without `region` is a **400**, as are unknown values for either parameter.
- Supported for **Telnyx-hosted models only**. A request routed to an external provider (for example `openai/*` or `anthropic/*`) never passes through Telnyx model routing, so `region` cannot be enforced: `strict` returns a 400 rather than silently serving it from elsewhere, and `preferred` is ignored.
- Not every model is deployed in every region. Availability changes as capacity moves.

### Strict requires the matching domain

`region` controls where inference runs. The ingress domain you call is a separate hop — it is where the request is received and authenticated before it reaches a model. A strict pin must be received in the region it names, not merely served there. Sending one to another region's domain returns **422**:

```json
{ "errors": [{ "detail": "Requests pinned to region EU with mode strict must be received by a deployment in that region; this deployment serves USA." }] }
```
Call the matching domain from the routing table above. Matching domain and region also avoids a needless cross-region hop and is the lower-latency choice. `mode: "preferred"` and requests without a `region` are unaffected by which domain receives them.

Both `region` and `mode` parameters are accepted on the Chat Completions, Responses and Anthropic Messages endpoints.

## Data Residency

Processing location and storage location are controlled separately:

- **Processing in transit** is latency-based by default, influenced by the ingress domain you call. For a request that must not leave a region, send `region` with `mode: "strict"`, which fails the request rather than serving it elsewhere.
- **Storage at rest** depends on the endpoint. The chat completions endpoint does not store request or response data. The responses endpoint stores conversations, governed by your Data Locality setting (US, EU, APAC, or Middle East).

For a full cross-product breakdown (including Voice AI Assistants), see the Data Residency & Compliance FAQ.

## Roadmap

- Region selection API parameter
- Per-region model status and latency metrics
- Edge inference for sub-50ms response times

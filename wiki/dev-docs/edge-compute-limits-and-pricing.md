---
title: Edge Compute Limits and Pricing
summary: A comprehensive reference for Telnyx Edge Compute platform limits and pricing,
  covering execution, function, network, rate, account, and KV storage limits along
  with request and CPU billing meters and monthly free tiers.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/platform/limits
- url: https://developers.telnyx.com/docs/edge-compute/platform/pricing
updated_at: 2026-12-15T15:59:01Z
---

# Edge Compute Limits and Pricing

A comprehensive reference for Telnyx Edge Compute platform limits and pricing, covering execution, function, network, rate, account, and KV storage limits along with request and CPU billing meters and monthly free tiers.

## Execution Limits

| Limit | Default | Maximum |
|-------|---------|---------|
| Request timeout | 30 seconds | 60 seconds |
| Memory per container | 128 MB | 256 MB |
| Request body size | 10 MB | 10 MB |
| Response body size | 10 MB | 10 MB |

A function must respond within the timeout or the request is terminated with a `504 Gateway Timeout`. The timeout is not set in `func.toml` — there is no `timeout_seconds` field. Budget upstream calls below the platform limit (e.g., 25-second timeout on outbound requests) to return a real error instead of a `504`.

Each container has 128 MB of memory by default, with a maximum of 256 MB per function. Exceeding it terminates the container and the next request starts fresh (cold start). Stream large payloads instead of buffering, and keep in-memory caches bounded—memory is per-container and disappears on restart. For durable state, see Execution Model.

## Function Limits

| Limit | Value |
|-------|-------|
| Function code size | 50 MB (compressed) |
| Environment variables per function (and per actor type) | 50, after Environment Variables scope resolution |
| Environment variable name size | 255 characters |
| Environment variable value size | 10,000 bytes |
| Secrets per organization | 100 |
| Secret value size | 10 KB |

Code size includes dependencies after compression. If you hit the limit: remove unused dependencies, exclude development dependencies from the shipped directory, or split into multiple functions.

## Network Limits

| Limit | Value |
|-------|-------|
| Outbound connections per request | 100 |
| Outbound request timeout | Set by your code, bounded by the request timeout |
| DNS resolution timeout | 5 seconds |

The 100-connection limit covers HTTP/HTTPS requests, database connections, and TCP sockets. Since a container serves many requests over its lifetime, open clients and connection pools once at module scope and reuse them across invocations.

## Rate Limits

| Limit | Value |
|-------|-------|
| Deployments per hour | 60 |
| API requests per minute | 1,000 |
| Concurrent function invocations | No hard limit (auto-scales) |

Function creation is also rate limited: `telnyx-edge new-func` registers the function server-side at scaffold time, and rapid successive calls return `429`. Wait and retry.

There is no hard cap on concurrent invocations—the platform scales containers with traffic. Each new container pays a cold start, so sharply spiky traffic sees higher tail latency.

## Account Limits

| Limit | Value |
|-------|-------|
| Functions per organization | 100 |

Total requests and CPU time are usage-billed with a monthly free tier—see Pricing. For higher limits, contact support@telnyx.com.

## KV Storage Limits

| Limit | Value |
|-------|-------|
| Key length | 256 characters — over returns `400` |
| Key characters | `a-z` `A-Z` `0-9` `-` `_` `/` `=` `.` (no colons) |
| Value size | 1 MiB (1,048,576 bytes) — over returns `413` |
| TTL | Whole seconds, minimum 1 |

KV Best Practices is the authoritative KV limits page. For values over 1 MiB, store the object in [Cloud Storage](https://developers.telnyx.com/docs/cloud-storage/quick-start) and keep a reference in KV.

## Limit Exceeded Errors

| Error | Code | Meaning |
|-------|------|---------|
| Request Timeout | 504 | Function didn't respond in time |
| Memory Exceeded | 500 | Container terminated due to memory |
| Payload Too Large | 413 | Request/response body exceeded limit |
| Rate Limited | 429 | Too many requests or deployments |

## Pricing

Functions bill on two meters: **requests** (each HTTP request your function handles) and **CPU time** (metered in milliseconds). There is no charge for deploying, for the number of functions you keep, or for idle functions.

| Resource | Free tier | Paid |
|----------|-----------|------|
| Requests | 3.6M/month | $0.21/million |
| CPU time | 36M ms/month | $0.014/million ms |

## Storage Pricing

Storage is billed separately from function execution. KV bills per operation and per GB-month stored—see KV Pricing for operation and storage rates.

## Related

- Execution Model — container lifecycle and cold starts
- Environment Variables — scoped variables for actors
- KV Best Practices — full KV limits and guidance
- KV Pricing — operation and storage rates for KV

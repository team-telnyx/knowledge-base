---
title: Edge Compute Rate Limiting
summary: Learn to configure and use rate limiter bindings in Telnyx Edge Compute functions
  to enforce fixed-window request budgets.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/rate-limiting
- url: https://developers.telnyx.com/docs/edge-compute/rate-limiting/api-reference
- url: https://developers.telnyx.com/docs/edge-compute/rate-limiting/quick-start
updated_at: 2026-12-15T16:01:14Z
---

# Edge Compute Rate Limiting

Learn to configure and use rate limiter bindings in Telnyx Edge Compute functions to enforce fixed-window request budgets.

## Overview

Rate limiter bindings allow JavaScript and TypeScript functions to cap requests per key within a fixed window. The function chooses the key (e.g., user ID, tenant ID) and handles the response when the budget is exhausted. Counters are stored in platform-managed KV buckets, not your own KV namespaces.

- **Access:** `env.<NAME>` in `telnyx.toml` projects or `import { env } from "@telnyx/edge-runtime"` in `func.toml` projects.
- **Requirements:** `telnyx-edge` v0.4.0+ and `@telnyx/edge-runtime` 0.9.2+.
- **Behavior:** Fails open (returns `success: true` if the store is unreachable).

## Configuration

Add `ratelimits` blocks to `telnyx.toml`. Changes take effect after `telnyx-edge ship`.

| Field | Type | Description |
|---|---|---|
| `name` | string | Binding name (uppercased, hyphens to underscores). Must start with a letter/underscore. |
| `limit` | integer | Max successful checks per key/window. Must be > 0. |
| `period` | integer | Window duration in seconds. Supported: `10`, `60`. |
| `namespace_id` | string | Optional. Groups counters across functions. Requires identical `limit`/`period` in all functions. |

### Multiple Limiters

Multiple independent limiters can be declared in one function (e.g., different tiers):

```toml
ratelimits
name = "FREE_TIER"
limit = 100
period = 60
```

## API Usage

### Method

`await env.NAME.limit({ key: string })` returns `Promise<{ success: boolean }>`.

- **`success: true`**: Call accepted (consumes budget unless store is unreachable).
- **`success: false`**: Limit reached.

### Implementation

```ts
const { success } = await env.API_LIMIT.limit({ key: userId });
if (!success) {
  return Response.json(
    { error: "Rate limit exceeded" },
    { status: 429, headers: { "Retry-After": "10" } }
  );
}
```

The binding returns only the decision; the function must send the `429` response.

### Types

Run `telnyx-edge types` to generate the `RateLimiter` interface in `telnyx-env.d.ts`.

## Key Selection

Choose keys from trusted, authenticated state:
- **User ID:** Independent budget per user.
- **Tenant ID:** Shared budget per tenant.
- **Hashed API Key:** Limit credentials without exposing secrets.
- **Composite Key:** Separate budgets for routes/endpoints.

**Warning:** Do not use IP addresses (not propagated) or caller-controlled headers (allows bypass).

## Limitations

- **Fixed Windows:** Windows align to 10s/60s boundaries, allowing bursts up to 2x the limit.
- **Per-Site:** Counters are local to each Edge Compute site; no global enforcement.
- **Concurrency:** Not a strict concurrency barrier; initial checks for new keys may temporarily exceed limits.
- **No Sliding Window:** V0 supports fixed windows only.

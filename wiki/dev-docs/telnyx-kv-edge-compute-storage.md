---
title: Telnyx KV Edge Compute Storage
summary: Telnyx KV is a globally distributed key-value store for edge workloads, supporting
  opaque byte storage, server-side TTLs, and access via TypeScript bindings or a multi-language
  REST API.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/kv
- url: https://developers.telnyx.com/docs/edge-compute/kv/best-practices
- url: https://developers.telnyx.com/docs/edge-compute/kv/cli
- url: https://developers.telnyx.com/docs/edge-compute/kv/concepts/how-kv-works
- url: https://developers.telnyx.com/docs/edge-compute/kv/examples/api-response-caching
- url: https://developers.telnyx.com/docs/edge-compute/kv/examples/feature-flags
- url: https://developers.telnyx.com/docs/edge-compute/kv/examples/session-storage
- url: https://developers.telnyx.com/docs/edge-compute/kv/pricing
- url: https://developers.telnyx.com/docs/edge-compute/kv/quick-start
- url: https://developers.telnyx.com/docs/edge-compute/kv/reference
- url: https://developers.telnyx.com/docs/edge-compute/kv/reference/kv-namespace
- url: https://developers.telnyx.com/docs/edge-compute/kv/ttl-and-metadata
updated_at: 2026-12-15T15:58:24Z
---

# Telnyx KV Edge Compute Storage

Telnyx KV is a globally distributed key-value store for edge workloads, supporting opaque byte storage, server-side TTLs, and access via TypeScript bindings or a multi-language REST API.

## Overview

Telnyx KV is a globally distributed key-value store optimized for low-latency reads from edge functions. It is designed for read-heavy workloads such as session data, cached responses, and feature flags. Values are stored as **opaque bytes**; you choose the serialization format (text, JSON, binary), and KV returns them byte-for-byte without any envelope or base64 encoding.

## Access Methods

KV namespaces are accessible through two primary interfaces:

1. **`env` Binding (TypeScript Only):** A pre-authenticated wrapper injected by the runtime for TypeScript edge functions. Requires `@telnyx/edge-runtime` ≥ 0.2.2.
2. **REST API:** Accessible from any language or host using your `TELNYX_API_KEY` as a bearer token. Supported by official SDKs for Node, Python, PHP, Ruby, and Go.

Both methods access the same global store. Values written via the binding are immediately readable over REST, and vice versa.

## Key Concepts and Limits

- **Keys:** Path-like strings using `a-z`, `A-Z`, `0-9`, and `- _ / = .`. Colons are not allowed. Use `/` for grouping (e.g., `user/123`).
- **Values:** Capped at **1 MiB** (1,048,576 bytes). Writes exceeding this limit return a `413` error.
- **Key Length:** Maximum 256 characters.
- **Consistency:** KV is a single global store. Read-your-writes is reliable from the same location. Cross-location visibility is near-real-time. Concurrent writes are last-write-wins; do not use KV for counters or locks.
- **Metadata:** KV has **no per-key metadata**. The `metadata` option in the API is deprecated and ignored.

## Server-Side Expiration (TTL)

You can set a server-side TTL so keys expire automatically.

- **Binding:** Pass `expirationTtl` (seconds) in `put` options. Requires `@telnyx/edge-runtime` ≥ 0.2.2.
- **REST:** Use the `ttl_secs` query parameter.
- **CLI:** Use the `--ttl` flag (e.g., `--ttl 30s`).

Once a TTL elapses, the key is deleted, and reads return `null` or `404`. There is no way to read the remaining TTL. For inspectable expiration timestamps, implement an application-level envelope where you store an `expires_at` field within the value itself.

## Quick Start

### Create a Namespace

```bash
telnyx-edge storage kv create --name my-cache
```

The response includes a UUID `id` and initial `status: "pending"`. Wait for `status: "provision_ok"` before writing.

### TypeScript Binding Setup

1. Add `@telnyx/edge-runtime` to `package.json`.
2. Declare the binding in `func.toml`:
   ```toml
   [storage.kv.MY_KV]
   id = "<namespace-id>"
   ```
3. Run `telnyx-edge types` to generate `telnyx-env.d.ts`.

### Usage Example

```typescript
import { env } from "@telnyx/edge-runtime";

// Write with TTL
await env.MY_KV.put("session/abc", JSON.stringify({ userId: 42 }), { expirationTtl: 3600 });

// Read as JSON
const session = await env.MY_KV.get<{ userId: number }>("session/abc", { type: "json" });

// Delete (idempotent)
await env.MY_KV.delete("session/abc");
```

## CLI Management

Manage namespaces and keys via the `telnyx-edge` CLI:

- **List:** `telnyx-edge storage kv list`
- **Get Key:** `telnyx-edge storage kv key get <namespace-id> <key>`
- **Put Key:** `telnyx-edge storage kv key put <namespace-id> <key> "value" --ttl 30s`
- **Delete Key:** `telnyx-edge storage kv key delete <namespace-id> <key> --yes`

## Pricing

Egress is free. Pricing is based on operations and storage:

| Resource | Free Tier | Paid |
|----------|-----------|------|
| Reads | 10M/month | $0.35/million |
| Writes | 1M/month | $3.50/million |
| Deletes | 1M/month | $3.50/million |
| Lists | 1M/month | $3.50/million |
| Storage | 1 GB/month | $0.35/GB-month |

For detailed REST API schemas and SDK-specific implementation nuances, refer to the [Telnyx KV Documentation](https://developers.telnyx.com/docs/edge-compute/kv).

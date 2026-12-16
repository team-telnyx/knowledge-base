---
title: Edge Compute Best Practices
summary: Guidance for building reliable, secure, and performant Telnyx Edge Compute
  functions, covering configuration, performance, state management, reliability, security,
  and observability.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/best-practices
updated_at: 2026-12-15T16:43:55Z
---

# Edge Compute Best Practices

Guidance for building reliable, secure, and performant Telnyx Edge Compute functions, covering configuration, performance, state management, reliability, security, and observability.

## Configuration

### Keep Secrets Out of Code
Store credentials as secrets using the CLI:

```bash
telnyx-edge secrets add API_KEY "sk-..."
```

Secrets are injected as environment variables, readable in any language:

```ts
const apiKey = process.env.API_KEY;
```

TypeScript projects can also bind secrets via `func.toml` and access them via `env.SECRETS.get("<handle>")`.

### Budget for the Platform Timeout
The request timeout defaults to **30 seconds** and maxes at **60 seconds**; there is no `func.toml` field to raise it. Requests exceeding it are terminated with a `504`.

### Name Functions for Their URL
The function name becomes the hostname: `{func-name}-{func-id-prefix}.telnyxcompute.com`. Choose names at scaffold time:

```bash
# Good — the URL says what it serves
telnyx-edge new-func -l ts -n user-api
```

## Performance

### Initialize Once, at Module Scope
Module scope runs once per container; the request callback runs per request:

```ts
const client = new SomeApiClient({ timeout: 5000 });

const server = http.createServer(async (req, res) => {
  const data = await client.get("/data");
  res.writeHead(200);
  res.end(JSON.stringify(data));
});
```

### Keep Cold Starts Small
Minimize dependencies and lazy-load heavy libraries used only on rare paths.

### Cache Expensive Reads in KV

```toml
# func.toml
[storage.kv.CACHE]
id = "550e8400-e29b-41d4-a716-446655440000"
```

```ts
const cached = await env.CACHE.get<User>(`user/${userId}`, { type: "json" });
await env.CACHE.put(`user/${userId}`, JSON.stringify(user), { expirationTtl: 300 });
```

`expirationTtl` requires `@telnyx/edge-runtime` \u2265 0.2.2. Keys forbid colons — use `user/123`, not `user:123`.

## Put State Where It Belongs

| Data | Use | Why |
|------|-----|-----|
| Per-entity state, counters | Stateful Actors | One instance per name, one call at a time |
| Caches, config | KV | Small values, fast reads |
| Files and blobs | Storage Buckets | S3-compatible object storage |

Don't build counters, locks, or rate limiters on KV.

## Reliability

### Make Handlers Idempotent
Key side effects on a caller-supplied identifier (e.g., `Idempotency-Key`) and skip work already done.

### Keep the Health Endpoint Fast

```ts
if (req.url === "/health" || req.url?.startsWith("/health/")) {
  res.writeHead(200);
  res.end();
  return;
}
```

Never call a dependency from it.

### Catch Everything at the Top of the Handler
An unhandled exception crashes the process and drops all in-flight requests:

```ts
const server = http.createServer(async (req, res) => {
  try {
    // ... handle the request
  } catch (err) {
    res.writeHead(500);
    res.end(JSON.stringify({ error: "internal error" }));
  }
});
```

### Time Out and Retry Outbound Calls
Set explicit deadlines:

```ts
const response = await fetch("https://api.example.com/data", {
  signal: AbortSignal.timeout(5000),
});
```

Retry only network failures and `5xx` responses with exponential backoff.

## Security

- **Validate input** — check required fields and types, reject with `400`.
- **HTTPS only** for outbound calls.
- **Never log secret values** or full request bodies.
- **Authenticate anything that mutates state** — require a token or shared secret.

## Observability

- `telnyx-edge logs my-func` — stdout/stderr and invocation records.
- `telnyx-edge metrics my-func` — request counts, latency, CPU, memory.
- `telnyx-edge log-export set my-func --endpoint ...` — push logs to OTLP endpoints.

### Observability Habits
- Log metadata, not payloads.
- Propagate a request id via `X-Request-ID`.

## Next Steps

- Limits — exact numbers behind timeouts, memory, payloads.
- Observability — logs, metrics, log export.
- Execution Model — container lifecycle and cold starts.
- [Source Documentation](https://developers.telnyx.com/docs/edge-compute/best-practices)

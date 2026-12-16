---
title: Telnyx Edge Compute Runtime
summary: 'Edge Compute runs functions as real Linux containers with your language''s
  own runtime (Node.js, Go, Python, Java/Quarkus). The platform adds a small explicit
  layer: container execution, an HTTP-only entrypoint contract, and declared bindings.
  Everything else—HTTP servers, crypto, dependencies—comes from your language.'
sources:
- url: https://developers.telnyx.com/docs/edge-compute/runtime
- url: https://developers.telnyx.com/docs/edge-compute/runtime/bindings
- url: https://developers.telnyx.com/docs/edge-compute/runtime/bindings/network
- url: https://developers.telnyx.com/docs/edge-compute/runtime/execution-model
- url: https://developers.telnyx.com/docs/edge-compute/runtime/http-handler
updated_at: 2026-12-15T16:01:33Z
---

# Telnyx Edge Compute Runtime

Edge Compute runs functions as real Linux containers with your language's own runtime (Node.js, Go, Python, Java/Quarkus). The platform adds a small explicit layer: container execution, an HTTP-only entrypoint contract, and declared bindings. Everything else—HTTP servers, crypto, dependencies—comes from your language.

## Real Containers and Architecture

An Edge Compute function is a real Linux container running your language's own runtime rather than a sandbox. The platform adds a small, explicit layer on top—container lifecycle management, an HTTP-only entrypoint, and declared bindings—while HTTP parsing, crypto, file I/O, and every dependency you install behave exactly as on any Linux box.

- **Native runtimes** — Node.js, Go, Python, and Java (Quarkus) run as themselves
- **Any installable dependency** — npm packages, Go modules, PyPI packages, Maven artifacts
- **POSIX environment** — environment variables plus file I/O in the working directory and `/tmp`; the root filesystem is read-only and writes are ephemeral—persist real data in KV or Cloud Storage
- **Outbound network** — HTTP clients, TCP sockets, DNS resolution

The trade-off is container lifecycle: instances cold-start, stay warm between requests, and are recycled. See Execution Model.

## Entrypoint Contract

HTTP is the only trigger; requests arrive at `https://<func-name>-<id-prefix>.telnyxcompute.com`. The contract differs by language:

| Language | Entrypoint | Server owned by |
|---|---|---|
| TypeScript | `index.ts` — own node:http server on PORT env or 8080 | You |
| JavaScript | `index.js` — same as TypeScript | You |
| Go | `handler.go` — exported `Handle(w, r)` in package function | Platform |
| Python | `function/func.py` — ASGI `new()` factory | Platform |
| Java | Quarkus Funqy `@Funq` method | Quarkus |

`telnyx-edge new-func -l <language>` scaffolds a working entrypoint—start from it rather than a blank file.

In TypeScript and JavaScript you own the server: listen on `process.env.PORT || 8080` (fallback to 8080) and answer `/health` with a 200, which the platform's liveness and readiness probes hit. Request bodies arrive as Buffer chunks; for binary data, collect buffers and concatenate rather than toString-ing.

In Go, the platform binds the port and routes to your `Handle` function—no health route needed.

In Python, the contract is ASGI: `new()` returns an object with `handle(self, scope, receive, send)`. Optional `start(cfg)` runs at instance start and `stop()` at shutdown.

In Java, Quarkus Funqy takes typed JSON beans in and out. Configure the exported method in `application.properties`.

## Bindings

A binding maps a name in your project manifest to a platform resource. The platform injects credentials, so no keys or tokens appear in your code.

### Declaration

```toml
[telnyx]
binding = "MY_TELNYX"
```

Run `telnyx-edge types` to generate TypeScript declarations (`telnyx-env.d.ts`) from your manifest. The binding name becomes a property on `env`.

### Binding catalogue

| Resource | Declaration | On `env` |
|---|---|---|
| Telnyx API | `[telnyx]` | Pre-authenticated SDK client |
| Secrets | `secrets` | `env.SECRETS.get()` → Promise<string> |
| Rate limiting | `ratelimits` | `env.NAME.limit({ key })` |
| KV | `[storage.kv.<name>]` | `get`, `put`, `delete`, `list` |
| Object storage | `[storage.cloudstorage.<name>]` | `get`, `put`, `head`, `delete`, `list` |
| SQL Databases | `[storage.sqldb.<name>]` | `prepare`, `batch`, `exec` |
| Network | `[network.<name>]` | `env.NAME.fetch()` via WireGuard |
| Stateful Actors | `actors` | Actor namespace |

### Bindings from other languages

The typed `env` surface is TypeScript-only, but the credentials behind it are injected into all containers as environment variables or REST APIs:

- **Telnyx API** — `TELNYX_API_KEY` injected; any language calls the REST API as a bearer token
- **Secrets** — each secret available as a plain env var
- **KV** — REST API with the injected API key
- **Object storage** — S3-compatible API with your own access keys
- **SQL Databases** — query endpoint with bearer token (requires a `[telnyx]` block for the key, or supply your own secret)
- **Network** and **Stateful Actors** — TypeScript-only, no REST fallback today

A binding is a platform resource authenticated for you; a secret is a value you supply for your own third-party credentials.

## Execution Model

The platform starts containers on traffic, reuses them while warm, and reclaims them to zero when idle.

### Cold start

The first request to a new container pays for image startup, runtime boot, and module-level code. Put expensive setup—HTTP clients, connection pools, parsed config—at module scope so it runs once per container instead of per request.

### Warm reuse

Module state persists between requests on the same container—treat it as a per-container cache. Two concurrent requests may or may not share a container, and the platform gives you no way to control which.

### Recycling and scale to zero

Containers are reclaimed without notice: after idling, on new revision deployment, or by platform decisions. At zero traffic the function scales to zero; the next request pays a cold start. Only what you wrote to durable storage is real.

### Scaling

The platform scales container count automatically with concurrent load—no configuration needed. Spikes start new containers (cold starts), sustained traffic keeps them warm, falling traffic reclaims them gradually.

## Limits and Timeouts

A function must respond within **30 seconds** by default, **60 seconds** maximum; exceeding the budget returns a `504`. There is no manifest field to configure this. Budget outbound calls below the deadline:

```ts
const upstream = await fetch("https://api.example.com/data", {
  signal: AbortSignal.timeout(25_000),
});
```

## Triggers

HTTP is the only native trigger—there are no cron, queue, or event triggers. For periodic work, call the function URL from an external scheduler or use a Stateful Actors alarm.

## Where State Lives

| Data | Use |
|---|---|
| Per-entity state, counters, coordination | Stateful Actors |
| Cache, config, sessions | KV |
| Files, media, large objects | Cloud Storage |

Don't build counters on KV—concurrent read-modify-write races are what Stateful Actors solve.

## Next Steps

- HTTP Handler — per-language entrypoint contracts and scaffolds
- Bindings — typed env surface and declaration
- KV — distributed key-value storage
- Cloud Storage — object storage buckets
- Stateful Actors — per-entity state and coordination
- Secrets — add, rotate, and access secrets
- Rate Limiting — per-key request budgets

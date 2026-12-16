---
title: Telnyx Edge Compute Functions
summary: A function is the compute primitive of Telnyx Edge Compute — an HTTP server
  packaged as a container, deployed to Telnyx's global edge network, and served at
  a public URL. It runs on Telnyx's edge infrastructure and integrates with KV storage,
  durable state, object storage, and the Telnyx API through declared bindings.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/overview
updated_at: 2026-12-15T15:58:18Z
---

# Telnyx Edge Compute Functions

A function is the compute primitive of Telnyx Edge Compute — an HTTP server packaged as a container, deployed to Telnyx's global edge network, and served at a public URL. It runs on Telnyx's edge infrastructure and integrates with KV storage, durable state, object storage, and the Telnyx API through declared bindings.

## What Are Functions

A **function** is the compute primitive of Telnyx Edge Compute: an ordinary HTTP server, packaged as a container, deployed to Telnyx's global edge network, and served at its own public URL. You write a server that listens on `PORT`; one command builds and ships it.

On its own, a function just echoes HTTP. What makes it useful is the platform it plugs into — key-value storage, durable per-entity state, object storage, the Telnyx API, and private networking — each declared as a binding and reachable from your handler.

HTTP is the only trigger today — there are no cron triggers. For scheduled work, call the function's URL from an external scheduler, such as a GitHub Actions cron job.

## Writing and Deploying

`telnyx-edge new-func -l <language>` scaffolds a project. Install the CLI, scaffold a function, ship it, and curl the live URL — about five minutes. Below is a minimal TypeScript example:

```ts index.ts
import * as http from "node:http";

const server = http.createServer((req, res) => {
  if (req.url === "/health") { res.writeHead(200); res.end(); return; }
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "Hello from Telnyx Edge Compute!" }));
});

server.listen(process.env.PORT || 8080);
```

```bash
telnyx-edge ship
# 📡 Your function is live at:
#    https://demo-0198c2c5-8.telnyxcompute.com
```

## Bindings and Runtime

Declare a binding in `func.toml` and it surfaces on `env` at runtime in TypeScript, or as REST and injected environment variables in every other language. See [Bindings](https://developers.telnyx.com/docs/edge-compute/runtime/bindings) for the mechanics — these are the products worth reaching for.

The binding SDK (`@telnyx/edge-runtime`) provides a typed `env` exposing a pre-authenticated Telnyx client, secrets, and KV namespaces. It is TypeScript-only today; other runtimes use the same features over REST and injected environment variables.

## State and Storage

- **Globally distributed key-value storage** with server-side TTL — an `env` binding in TypeScript, REST everywhere else. For caches, sessions, and feature flags.
- **Durable per-entity state and coordination**: one instance per name, one call at a time. For counters, per-user state, and anything that needs a serialized owner.
- **S3-compatible buckets** for files and media — a separate product, reached over its S3 API from any language.

## Connecting to Telnyx

A pre-authenticated client for Voice, Messaging, and AI — or plain REST with the injected key. Answer calls, send messages, and run inference without managing credentials.

## Supported Languages

Each language uses its own standard server contract — `node:http`, Go's `http.Handler`, ASGI, Quarkus Funqy — documented in [HTTP handler](https://developers.telnyx.com/docs/edge-compute/runtime/http-handler).

| Language | Scaffold flag | Server contract |
|---|---|---|
| TypeScript | `ts` | `node:http` |
| JavaScript | `js` | `node:http` |
| Go | `go` | `http.Handler` |
| Python | `python` | ASGI |
| Java | `quarkus` | Quarkus Funqy |

## Where Your Code Runs

Functions run on the infrastructure that carries Telnyx voice and messaging traffic: edge sites inside carrier facilities, close to end users rather than in generic cloud availability zones. Each region is backed by multiple independent sites across different providers, with automatic failover if a site goes down.

## Additional Resources

- The entrypoint contract for each language
- Environment variables, secrets, routing, and versions
- Every `telnyx-edge` command and flag
- Request timeouts, payload sizes, and quotas
- Free tier plus usage-based rates for requests and CPU time
- Ask questions and share what you build

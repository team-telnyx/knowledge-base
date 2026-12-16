---
title: Telnyx Stateful Actors Guide
summary: A comprehensive guide to Telnyx Stateful Actors, covering architecture, durable
  storage (Key-Value and SQL), local development, observability, and WebSocket support
  for building isolated, stateful edge compute entities.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/key-value
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/sql
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/when-to-use
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/local-development
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/observability
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/observability/logs
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/observability/metrics
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/quick-start
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/shared-actors
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/websockets
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/websockets/lifecycle
updated_at: 2026-12-15T16:03:15Z
---

# Telnyx Stateful Actors Guide

A comprehensive guide to Telnyx Stateful Actors, covering architecture, durable storage (Key-Value and SQL), local development, observability, and WebSocket support for building isolated, stateful edge compute entities.

## Overview

Stateful Actors in Telnyx Edge Compute provide per-instance, durable, and strongly consistent state. Use them when an entity (e.g., a cart, chat room, or user account) requires coherent state mutation across many requests. Each actor instance is single-threaded, ensuring serialized execution without locks. Actor state is private to the instance; cross-actor communication or transactions require external databases or shared actor patterns.

## Storage Options

Actors expose two storage engines under `this.ctx.storage`:

### Key-Value Store

The default storage engine for simple keyed state. It is durable, private, and transactional.
- **Methods:** `get`, `put`, `delete`, `list`, and `transaction`.
- **Codec:** Supports JSON natives, `Date`, `Map`, `Set`, `ArrayBuffer`, `BigInt`, and `RegExp`.
- **Constraints:** Keys are strings. Keys starting with `__telnyx_` are reserved. Writes to reserved keys are rejected.
- **Usage:** Ideal for simple lookups and atomic multi-key updates. Use `list` with prefixes for grouped data.

### SQL Storage

An embedded SQLite database per actor instance, accessible via `this.ctx.storage.sql`. Use it for relational queries, aggregates, and secondary indexes within a single actor.
- **Sync Execution:** `exec` is synchronous (no network hop).
- **Transactions:** Use `transactionSync` for atomic writes. The callback must be synchronous.
- **Limits:** 1 GB per actor database, 2 MiB per bound value. Integers are returned as JavaScript `number` (throws if exceeds `Number.MAX_SAFE_INTEGER`).
- **Schema:** Create tables with `CREATE TABLE IF NOT EXISTS` inside methods. No manifest schema step required.

## Local Development

Use `telnyx-edge dev` to run actor projects locally in Docker. This command generates a stack under `.telnyx/dev` that includes the function runtime, actor runtimes, Dapr sidecars, and a Postgres state store.
- **Hot Reload:** Edits to source files trigger hot reloads. Actor state persists across reloads because it is stored in Postgres.
- **Prerequisites:** A `telnyx.toml` umbrella project with `actors` bindings. Docker must be running.
- **Note:** Ctrl-C stops the watcher but leaves the Docker stack running. Use `docker compose` to stop the stack completely.

## Observability

Use the CLI to inspect actor health and performance. Requires CLI v0.5.8 or newer.

### Logs

- **Runtime Logs:** Output from `console.log`/`console.error` in actor methods.
  ```bash
  telnyx-edge actors logs <Type> --type runtime
  ```
- **Invocation Logs:** Platform-generated records for each method call (instance, method, outcome, duration).
  ```bash
  telnyx-edge actors logs <Type> --type invocations
  ```
- **Live Tail:** Use `--tail` to stream logs in real-time. Note that live streams may drop lines during proxy disconnects; use history mode for completeness.

### Metrics

Summarizes request counts, latency (p50/p95/p99), resource usage (CPU/memory), and stored state size.
```bash
telnyx-edge actors metrics <Type> --since 24h
```

## Shared Actors

Enable multiple functions to interact with the same actor state by defining a **shared actor**. One function (the owner) ships the actor class. Other functions (references) declare the same `type` under a different `binding` but ship no class. This allows splitting read/write paths or allowing reporting functions to access data owned by payment functions. All functions must be on the same Telnyx account.

## WebSockets

Actors can terminate WebSocket connections by implementing a `webSocket(ws, req)` method.
- **Lifecycle:** The `fetch` handler runs once at the handshake to authenticate and route the connection to the actor. Afterward, the actor owns the socket.
- **Dispatch:** Inbound frames are dispatched as single-threaded method calls, serialized with RPCs and alarms.
- **Broadcasting:** Use `ctx.broadcast()` to send messages to all sockets on the instance. Use `ctx.count()` to get the active socket count.
- **Limits:**
  - 1 MiB per inbound frame.
  - 30-second budget per message handler.
  - 1-hour maximum connection duration (close code `1006`).
  - Event queue overflow closes the socket with code `1013`.
- **Reconnection:** Clients should implement reconnection logic with backoff. `idFromName` ensures the new socket routes to the same actor instance with intact `ctx.storage` state.

## Best Practices

- **Isolation:** Choose actor names carefully to spread load. Avoid a single "global" actor name for high-throughput workloads; shard across multiple names.
- **State Persistence:** Only `ctx.storage` is durable. Instance memory (variables, socket maps) is lost on restart. Re-sync state from storage upon reconnection.
- **Error Handling:** Catch errors in storage operations and message handlers. Unhandled errors in WebSocket handlers close the socket with code `1011`.

For detailed API signatures and codec rules, refer to the [Actor Storage Reference](https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/storage) and [CLI Reference](https://developers.telnyx.com/docs/edge-compute/reference/cli).

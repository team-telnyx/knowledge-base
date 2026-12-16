---
title: Telnyx Agent SDK Limits
summary: Overview of execution budgets, retry policies, storage capacities, WebSocket
  constraints, and actor identifier length limits within the Telnyx Agent SDK.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/limits
updated_at: 2026-12-15T16:36:32Z
---

# Telnyx Agent SDK Limits

Overview of execution budgets, retry policies, storage capacities, WebSocket constraints, and actor identifier length limits within the Telnyx Agent SDK.

## Execution Budgets
Inbound RPC methods, such as `receive()`, have a default wall-clock budget of 30 seconds. Exceeding this limit results in an `ActorMethodTimeoutError`. Queued or scheduled tasks, which run within the `alarm()` context, have larger budgets on the order of minutes. If a task exceeds its budget, the run is marked as failed and the task is retried. Developers are advised to perform LLM interactions and outbound API calls within tasks rather than inbound methods.

## Task Retries
Tasks that throw exceptions are retried up to their `maxRetries` limit, which defaults to 5, using exponential backoff. Once the limit is reached, the task is parked and stops retrying. Tasks scheduled with `every()` reset their attempt count after each successful run. The drain process catches exceptions so that task failures do not propagate out of the alarm handler. Note that `alarm()` returns normally after a task failure; the SDK manages the retry count independently of `info.retryCount`.

## Storage
Message history and state are stored in the actor's persistent storage and are subject to size caps. Message history is append-only, meaning writes accumulate indefinitely without a trim API. For relational or queryable data, the embedded SQL database is recommended, with a capacity of up to 1 GB per database and 2 MiB per bound value.

Since SDK version 0.13.0, message logs, state, progress events, and scheduled tasks are stored in the SQL database located at `this.ctx.storage.sql`. The SDK manages tables prefixed with `_a_`, which count toward the 1 GB limit. Existing instances migrate to this structure automatically on the first write after an upgrade. It is critical not to roll back to SDK versions prior to 0.13.0, as older versions cannot read the migrated data, rendering the instance's state invisible despite it still being stored.

## WebSockets
Agent WebSockets follow Stateful Actor WebSocket limits. Connections are capped at one hour from the handshake, after which they terminate with close code `1006`, prompting the client to reconnect. Frames received while a handler is running queue up to 256 events or 1 MiB; exceeding this limit closes the socket with code `1013`. Sends and broadcasts are dispatched immediately rather than waiting for the prompting write to commit, allowing clients to detect gaps using the message log's sequence number.

## Actor ID Length
An agent's name becomes its actor ID, which must fit within a 255-byte limit for the persistent state file path. This budget is calculated after URL-escaping, capping the ID at 225 escaped characters. This translates to 225 ASCII characters, 54 two-byte characters, 36 three-byte characters, or 27 four-byte characters (emoji), plus 6 bytes for each escaped sequence. Over-long IDs are not rejected upon initial use but will cause the instance to become unreachable after eviction and rehydration. Helper functions like `encodeAgentName()` and `mountAgents()` apply these rules automatically.

## SDK Features
The Agent SDK includes the `Agent` base class with message history, scheduled tasks, and merge-patch state. It supports WebSocket termination via `webSocket()` and provides a socket layer (SDK ≥ 0.10.0) featuring `AgentClient` for browser/Node clients with automatic reconnection and typed RPC, alongside `AgentSocketServer` on the agent side. The SDK also includes `BlobStore` for blob access and the mount front door (SDK ≥ 0.12.0) via `mountAgents()`, which routes agents served by a function on a single address shape.

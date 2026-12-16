---
title: Agent SDK Client SDK
summary: The `@telnyx/edge-runtime/client` package exports the `AgentClient` class,
  which connects browser and Node.js applications to Telnyx agent instances over the
  agent socket protocol. It manages connection lifecycle, state/message/event streams,
  RPC stubs, automatic reconnection, and attach-based authentication.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/claims
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/close
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/constructor
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/isConnected
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/onEvents
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/onMessages
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/onState
- url: https://developers.telnyx.com/docs/agent-sdk/client-sdk/stub
updated_at: 2026-12-15T16:34:23Z
---

# Agent SDK Client SDK

The `@telnyx/edge-runtime/client` package exports the `AgentClient` class, which connects browser and Node.js applications to Telnyx agent instances over the agent socket protocol. It manages connection lifecycle, state/message/event streams, RPC stubs, automatic reconnection, and attach-based authentication.

## Package Overview

The `@telnyx/edge-runtime/client` package exports the `AgentClient` class. It has no server dependencies and runs in a browser or in Node 22 and later. The client speaks the agent socket protocol to an instance's address; see The Address and Transports for detail.

The `AgentClient` interface is organized into three groups:

- **Connection** — Open a connection to an instance, read what it may do, and close it.
- **Streams** — Follow an instance's state, messages, and events.
- **RPC** — Call an instance's methods.

## Constructor and Type Parameters

`new AgentClient()` accepts type parameters:

| Parameter | Constraint | Default | Meaning |
|---|---|---|---|
| `TStub` | `extends Record<string, (...args: any[]) => Promise<any>>` | None | The agent's remote-callable methods, typed as `stub`. |
| `TState` | None | None | The shape of the agent's state, as `onState` listeners receive it. |

## The Address

The `url` is the address of one instance. mountAgents serves every instance it mounts at an address of this shape:

```text
wss://<host>/agents/<mount>/<name>
```

- `/agents` is the mount's default base path.
- `<mount>` is a key of the mount map.
- `<name>` is the instance's routing name.

Behind a hand-written front door, the address is the one that front door serves.

## Attach Mode

Attach mode opens every connection — reconnects included — with an `attach` frame carrying the token, the requested streams, and (with `resume`) the cursors. The server answers with the granted Claims and the accepted streams.

Without `token`, `subscribe`, or `resume`, the client speaks the plain protocol. Each connection opens with snapshots of the state and the messages, followed by `hello`. The plain protocol works with servers that speak nothing else.

## Reconnects

The client reconnects on its own whenever the link drops. Only close() stops it. A heartbeat detects a link that died without closing; the client replaces such a link as it does a dropped one. Backoff and heartbeat timing are controlled by options in AgentClientOptions.

## Connection State

`isConnected()` returns `false` from the moment the link drops until the next connection's `hello`. Claims belong to one connection — the list empties when the link drops and is refilled by the next connection's `attached` answer.

## State Streams — onState()

The client keeps a local copy of the agent's state. Every connection, reconnects included, starts the copy from a snapshot. Each setState arrives as an [RFC 7396](https://datatracker.ietf.org/doc/html/rfc7396) merge patch; each replaceState arrives as a new snapshot.

A listener receives the whole copy after every change. A listener added after the first snapshot is called at once with the current copy.

## Message Streams — onMessages()

Each item is one of the agent's Messages stored messages, typed as `unknown`. Every message the agent adds to messages arrives in `appended`.

A listener added after the first snapshot is called at once with the current log, as a `snapshot`.

## Event Streams — onEvents()

Each `this.events.emit` on the agent arrives as one `AgentEvent`. The first connection replays events the agent retains. Without `resume`, every reconnect replays them again, so a listener may receive earlier events more than once.

A listener receives only events that arrive after it is added. The client keeps no copy of past events.

## RPC Stubs

A call made while no connection is ready waits in a buffer. The client sends it once a connection is ready. When the link drops or a connection attempt fails, every call still waiting for an answer rejects — including buffered calls. The client does not resend a rejected call.

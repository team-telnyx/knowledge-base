---
title: Agent Socket Server, HTTP Server, and Mount
summary: The Telnyx Agent SDK exposes the server half of its socket protocol through
  AgentSocketServer, with AgentHttpServer as an HTTP-compatible encoder (SSE + RPC)
  over the same server, and mountAgents replacing hand-written routing so a single
  function can host many agents on a shared address shape.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/constructor
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/handleCall
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/watcherCount
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-http-server
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-mount
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-socket-server
updated_at: 2026-12-15T16:36:51Z
---

# Agent Socket Server, HTTP Server, and Mount

*Part 1 of 2 — see also: [Part 2](agent-socket-server-http-server-and-mount--part-2.md)*

The Telnyx Agent SDK exposes the server half of its socket protocol through AgentSocketServer, with AgentHttpServer as an HTTP-compatible encoder (SSE + RPC) over the same server, and mountAgents replacing hand-written routing so a single function can host many agents on a shared address shape.

## Overview

The Telnyx Agent SDK exposes the server half of its socket protocol through `AgentSocketServer` (from `@telnyx/edge-runtime/agent-socket`), with `AgentHttpServer` (from `@telnyx/edge-runtime/agent-http`) as a second, HTTP-compatible encoder over the same server. A `mountAgents` helper (from `@telnyx/edge-runtime/mount`) replaces hand-written routing so a single function can host many agents on a shared address shape.

## The Socket Server

`AgentSocketServer` drives every WebSocket an agent holds. Construct one per actor instance (usually as a private field) and delegate the actor's `webSocket(ws, req)` entry to `attach()`:

```ts
export class Conversation extends Agent<Env, ConvState> {
  private desk = new AgentSocketServer<ConvState>(this, {
    getState: () => this.getState(),
    getMessages: () => this.messages.all(),
    authorize: (token) => (token === undefined ? ["read"] : ["read", "rpc"]),
  });

  async webSocket(ws, req) { await this.desk.attach(ws, req); }
}
```

Once admitted, the server sends each connection a state snapshot followed by a `hello` frame, dispatches inbound RPC frames to the actor's `@rpc()`-decorated methods, and pushes incremental updates through the `broadcast*` methods as the agent's data changes.

## Constructor and Options

```
new AgentSocketServer<TState>(actor, opts)
```

- `actor` — the instance whose `@rpc()` methods inbound `call` frames dispatch to, usually `this`.
- `opts` (`AgentSocketServerOptions<TState>`) — how the server reads state and messages, and how it authorizes a connection.
- `TState` — the agent's persistent state shape, snapshotted and broadcast to clients.

The options object carries at least: `getState` (returns the current state snapshot), `getMessages` (returns the message log, e.g. `this.messages.all()`), and `authorize(token)` (maps a client's token to claims; `undefined` means an anonymous client — admit with limited claims or throw to reject). An RPC `call` frame requires the `"rpc"` claim, which is what lets read-only watchers and fully privileged operators share one socket endpoint.

## Attaching a Socket

`attach()` registers its listeners on the actor's socket before the entry's first `await`. Inbound frames are buffered before admission: up to `MAX_PENDING_INBOUND` (64 frames) queue up, and a connection sending more before being admitted is rejected with code `1013`. Each frame arrives serialized with the instance's other work, so it runs under the 30-second method budget.

## Broadcasts

Every `broadcast*` method loops over the sockets the server admitted, encoding the frame once and sending it immediately to each socket that subscribed to the frame's stream:

```ts
for (const ws of [...this.sockets]) {
  if (!deliver(this.sessions.get(ws))) continue;
  if (ws.readyState !== ws.OPEN) continue;
  ws.send(text); // sent immediately, not held until commit
}
```

`ctx.broadcast()` and `ctx.count()` (which cover every socket on the instance) are deliberately not used; the server keeps its own set so it can send to some sockets and not others. A single frame over the 1 MiB frame cap closes the connection with `1009`.

## The HTTP Server

`AgentHttpServer` (SDK ≥ 0.11.0) is the HTTP front door for an `AgentSocketServer`. It is a second encoder over the same server — same frames, same `authorize`/`onAttach` policy, same dispatch as the WebSocket path — so a plain page with an `EventSource` and `fetch()` needs no SDK.

Construct one over the socket server the actor's `webSocket` delegates to, and route the actor's `fetch` into `AgentHttpServer.fetch`:

```ts
export class Conversation extends Agent<Env> {
  private desk = new AgentSocketServer(...this, opts);
  private door = new AgentHttpServer(this.desk);

  async webSocket(ws, req) { await this.desk.attach(ws, req); }
  override fetch(req) { return this.door.fetch(req); }
}
```

On the SSE path the credential rides the `token` query parameter (an `EventSource` cannot set headers), and `subscribe` picks the streams (`subscribe=state,messages`; omitted = every stream the server offers). Each server frame becomes one SSE event, and the `id:` carries resume cursors so the browser's automatic reconnect replays only what it missed. On the RPC path the credential rides `Authorization: Bearer <token>` (preferred) or the same query parameter; the JSON-array request body is the argument list, and the response body is the same `result`/`error` frame a WebSocket caller would receive.

Batched on deployed functions: a streamed response cannot cross the actor boundary, so each SSE response carries the frames available when the handler returns (waiting up to 200 ms for the first) and ends with `retry: 1000`. The `EventSource` then reconnects and resumes from `Last-Event-ID`, polling about once a second. The RPC path over POST is unaffected, and SSE streams live in local development. The WebSocket path remains the live production transport on the same address.

## The Mount

`mountAgents` (at `@telnyx/edge-runtime/mount`) replaces the routing file a function would otherwise write by hand. The function keeps only its own policy. The entry must export an object carrying `fetch`, not the handler itself:

```ts
export default {
  fetch: mountAgents<Env>((env) => ({ conversation: env.CONVERSATION })),
};
```

A bare-function default export (`export default mountAgents(map)`) is refused by the function runtime at load time, producing a bundle that never starts rather than a `500` per request.

## Addressing and Transport Selection

Every mounted agent answers on `<base>/<mount>/<name>` where `<mount>` is a key of the map and `<name>` is the routing name of one instance. `base` defaults to `/agents`, so the map above serves `/agents/conversation/alice`. That is the URL the `AgentClient` examples connect to (`wss://my-func.telnyxcompute.com/agents/conversation/alice`).

The **request** selects the transport; the path is identical across all three:

| Request | Address | Serves |
|---|---|---|
| `Upgrade: websocket` | `<base>/<mount>/<name>` | the agent socket protocol |
| `GET` | `<base>/<mount>/<name>?subscribe=state` | Server-Sent Events |
| `POST` | `<base>/<mount>/<name>/rpc/<method>` | one RPC call |

A hand-written front door can serve any shape it likes; `mountAgents` is what makes this shape route. The forwarded request keeps its URL and query string, so `subscribe`, `Last-Event-ID` resume, and the `/rpc/<method>` segment all arrive as the caller wrote them.

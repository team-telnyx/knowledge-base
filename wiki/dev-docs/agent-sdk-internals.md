---
title: Agent SDK Internals
summary: 'The internal building blocks of the Telnyx Agent SDK: the socket and HTTP
  servers that share one authorization and dispatch policy, the SuperJSON frame protocol
  with its v1 and v2 wires, and the mount plus broadcast helpers that keep state,
  messages and events flowing between agents and clients.'
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/internals/http/constructor
- url: https://developers.telnyx.com/docs/agent-sdk/internals/http/fetch
- url: https://developers.telnyx.com/docs/agent-sdk/internals/http/handleRpc
- url: https://developers.telnyx.com/docs/agent-sdk/internals/http/handleSse
- url: https://developers.telnyx.com/docs/agent-sdk/internals/mount/decodeAgentName
- url: https://developers.telnyx.com/docs/agent-sdk/internals/mount/encodeAgentName
- url: https://developers.telnyx.com/docs/agent-sdk/internals/mount/mountAgents
- url: https://developers.telnyx.com/docs/agent-sdk/internals/protocol
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/attach
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/authorizeEnabled
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/broadcastEvent
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/broadcastMessages
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/broadcastPatch
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/broadcastSnapshot
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/close
updated_at: 2026-12-15T16:36:21Z
---

# Agent SDK Internals

The internal building blocks of the Telnyx Agent SDK: the socket and HTTP servers that share one authorization and dispatch policy, the SuperJSON frame protocol with its v1 and v2 wires, and the mount plus broadcast helpers that keep state, messages and events flowing between agents and clients.

## HTTP Transport

`new AgentHttpServer<TState>(server)` wraps an existing `AgentSocketServer<TState>` to expose RPC over `POST …/rpc/<method>` and Server-Sent Events (SSE) streams. Because the HTTP transport reuses the socket server's authorization and dispatch, a single policy covers both transports.

```ts
import { Agent, type Env } from "@telnyx/edge-runtime";
import { AgentSocketServer } from "@telnyx/edge-runtime/agent-socket";
import { AgentHttpServer } from "@telnyx/edge-runtime/agent-http";

export class Conversation extends Agent<Env> {
  private desk = new AgentSocketServer<Record<string, unknown>>(this, {
    getState: () => this.getState(),
    authorize: (token) => (token === undefined ? ["read"] : ["read", "rpc"]),
  });
  private door = new AgentHttpServer(this.desk);

  override fetch(req: Request): Promise<Response> {
    return this.door.fetch(req);
  }
}
```

The `server` parameter is the agent's `AgentSocketServer<TState>` instance and `TState` (defaulting to `Record<string, unknown>`) is the persistent state shape. The actor's `fetch(req)` override on the class delegates to `AgentHttpServer.fetch(req)`. `handleRpc()` serves the `POST …/rpc/<method>` routing and `handleSse()` serves the SSE streams; their dispatch is shared with the socket server.

## Socket Server

The actor's `webSocket(ws, req)` entry calls `attach()` once per accepted connection, registering the listeners the socket server uses. `authorizeEnabled` gates whether an `authorize` check runs. `close()` tears down a connection — the default close code is `1001`, the same code a client receives when an actor restarts or moves, so a client reconnecting promptly on `1001` follows the connection lifecycle described in the [Connection Lifecycle](https://developers.telnyx.com/docs/edge-compute/stateful-actors/websockets/lifecycle#how-connections-end) docs.

## Frame Protocol

The socket server, HTTP server and `AgentClient` speak one protocol of JSON frames encoded with SuperJSON, so a `Date`, `Map`, `Set` or `undefined` survives the wire. `@telnyx/edge-runtime/agent-socket` exports the frame functions/types for servers; `@telnyx/edge-runtime/client` exports the same set for clients plus `isFrame` and `applyMergePatch`.

### Protocol versions

| Constant | Value | Meaning |
|---|---|---|
| `PROTOCOL_V1` | `1` | The v1 wire spoken today. |
| `PROTOCOL_V2` | `2` | The v2 wire: `attach`, `attached`, `event`. |
| `PROTOCOL_VERSION` | `1` | Safe to stamp today; equals `PROTOCOL_V1` until both sides emit v2 frames. |

Every frame carries its version as `v` and its kind as `kind`.

### Frame functions

- `encodeFrame(frame)` — encodes a v1 or v2 frame to SuperJSON text (both packages).
- `parseFrame(text)` — parses a v1 text frame, throws on malformed input (both).
- `parseKnownFrame(text)` — parses v1 or v2, throws on malformed input (both).
- `isKnownFrame(value)` — true for v1 or v2 (both).
- `isFrame(value)` — true for the shipped v1 protocol (client only).
- `applyMergePatch(target, patch)` — RFC 7396 merge patch: `null` deletes a key, objects merge recursively, anything else replaces. The same function the server's `setState` uses (client only).

### v1 frames

`AnyFrame` is the union of every v1 frame. `ErrorCode` is `"method_not_found"`, `"method_private"`, `"method_error"`, `"protocol_error"` or `"version_mismatch"`.

| kind | Sent By | Fields | Meaning |
|---|---|---|---|
| `call` | Client | `id`, `method`, `args?` | Invoke an `@rpc()` method; answered with `result` or `error` of the same `id`. |
| `ping` | Client | — | Heartbeat, answered with `pong`. |
| `hello` | Server | — | Ends bootstrap: link usable, buffered calls flush. |
| `state` | Server | `snapshot?`, `patch?` | `snapshot` replaces client state; `patch` is a merge patch over it. A connect sends a snapshot, each `setState` a patch. |
| `messages` | Server | `snapshot?`, `appended?` | Full message log on connect, then newly appended messages. |
| `result` | Server | `id`, `value` | Return value of the `call` with that `id`. |
| `error` | Server | `id?`, `code`, `message` | With `id` rejects that call; without one it is connection-level and the client rebuilds the link. |
| `pong` | Server | — | Answer to `ping`. |

### v2 frames

`AnyFrameV2` is the union of the attach-mode frames, `AnyKnownFrame` the union of both versions, and `FrameKindV2` the v2 `kind` values. Each v2 frame is exported as its own type. `ErrorCodeV2` extends `ErrorCode` with `"unauthorized"` or `"subscription_denied"`.

| kind | Sent By | Fields | Meaning |
|---|---|---|---|
| `attach` | Client | `token?`, `subscribe?`, `cursors?` | Opens/reopens a session; `token` is the credential, `subscribe` the streams wanted, `cursors` per-stream resume positions (e.g. `{ events: 41 }`). |
| `attached` | Server | `grants`, `accepted` | The [claims](https://developers.telnyx.com/docs/agent-sdk/interface/authorize) the connection holds and the accepted subset of requested streams. |
| `event` | Server | `seq`, `type`, `payload`, `at` | One item of the agent's persistent event log in strict `seq` order; `seq` is also the resume cursor. |
| `error` | Server | `id?`, `code`, `message` | v2 error with an `ErrorCodeV2`. |

### Streams and claims

`Stream` is `"state"`, `"messages"` or `"events"` — the streams a v2 client subscribes to. `Claim` is `"read"`, `"rpc"` or any other string: a capability an [authorize](https://developers.telnyx.com/docs/agent-sdk/interface/authorize) grants a connection. With `authorize` configured, a `call` frame requires the `"rpc"` claim.

## Broadcast Functions

These helpers push data from the socket server to connected clients through the frame protocol: `broadcastEvent()` carries the v2 `event` frame, `broadcastMessages()` carries the `messages` frame, and `broadcastSnapshot()` / `broadcastPatch()` carry the `state` frame's `snapshot` / `patch`. The sources only expose their names, so consult the Frame Protocol section for the frames they emit.

## Mount Functions

`mountAgents()` mounts one agent under another's namespace and accepts the sub-types `AgentMountMap`, `MountOptions`, `MountRoute`, `MountTransport`, `MountCorsOptions`, `MountAuthorizeResult` and `MountHeadersInit`. `decodeAgentName()` and `encodeAgentName()` convert between an agent's mounted path and its internal name; both sources provide only their titles, so see the mount reference for argument and return details.

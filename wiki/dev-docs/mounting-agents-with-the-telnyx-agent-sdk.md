---
title: Mounting Agents with the Telnyx Agent SDK
summary: The mountAgents helper in the Telnyx Agent SDK provides the shared front
  door for deploying stateful agents, handling URL parsing, credential encoding, transport
  routing (WebSocket, SSE, and RPC), authorization composition, and name encoding
  so applications only need to supply a routing table and optional policy.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/mounting-agents
updated_at: 2026-12-15T16:36:15Z
---

# Mounting Agents with the Telnyx Agent SDK

The mountAgents helper in the Telnyx Agent SDK provides the shared front door for deploying stateful agents, handling URL parsing, credential encoding, transport routing (WebSocket, SSE, and RPC), authorization composition, and name encoding so applications only need to supply a routing table and optional policy.

## Overview

`mountAgents` (SDK ≥ 0.12.0) is the standardized front door for Telnyx Agent SDK functions. Instead of each project hand-writing its own request handler for URL parsing, credential handling, and transport selection, the user supplies a routing table (a map of mount keys to `ActorNamespace` bindings) and optional mount-level configuration; the mount handles the rest. The default export must be an object exposing a `fetch` handler produced by `mountAgents`, as the runtime requires `export default { fetch: mountAgents<Env>((env) => ({})) }`.

## One Address, Three Transports

Each mounted agent answers on `<base>/<mount>/<name>`, where `<base>` defaults to `/agents`, `<mount>` is a key in the routing map, and `<name>` is the decoded routing name of an agent instance. The same address supports three transports depending on the request shape, not the path:

| The client sends | Address | It gets |
|---|---|---|
| `Upgrade: websocket` | `/agents/conversation/alice` | the agent socket protocol |
| `GET` with `?subscribe=state` | `/agents/conversation/alice?subscribe=state` | Server-Sent Events |
| `POST` | `/agents/conversation/alice/rpc/humanReply` | one RPC call |

The WebSocket transport is the live production path. SSE streams are batched on deployed functions and cannot cross the actor boundary; the `EventSource` reconnects and resumes from `Last-Event-ID`. RPC POST bodies are JSON argument lists; only methods decorated with `@rpc()` are callable, and the response uses the same `result`/`error` framing as WebSocket callers.

## Authorization Composes — It Does Not Replace

The mount adds no policy of its own — it routes and runs a single optional `authorize(req, route)` callback. This mount-level callback runs at the edge after the address resolves but before any actor is touched, on every transport. It receives the unmodified request and the resolved route (mount key, decoded name, actor id, transport, and RPC method). It may return a `Response` to reject, a headers object to admit and stamp, or nothing to admit as-is.

The actor binding's own `authorize(token, req)` still runs inside the agent, using the caller's credential forwarded untouched (`?token=` or `Authorization` header). Stamped headers overwrite any caller-supplied headers of the same name, so a forged identity header cannot slip through. A throw from the mount's `authorize` propagates and prevents the request from reaching an actor. Body reading is safe because the actor receives an independent copy of the body.

## Names Customers Already Use

Actor ids are limited to ASCII letters, digits, `-`, `_`, and `.`. Application route names are not so constrained (¶ phone numbers, emails, composite keys, names with accents or emoji). The mount decodes the name segment and re-encodes it with `encodeAgentName`, which maps any name reversibly onto the addressable set, e.g. `encodeAgentName("+15550100")` yields `":2b:15550100"`. `decodeAgentName` renders an id back for human display.

Rules: the mapping is frozen per actor identity, so always call `encodeAgentName` from any front door addressing the same instances; case is significant, so normalize names intended to reach one actor before routing; encode the raw name exactly once to avoid escaping `:` signs and addressing a different empty instance.

### Name Length Limits

The cap is on the URL-escaped actor id — `MAX_ESCAPED_ACTOR_ID_LENGTH`, 225 characters — because the id names the file holding the instance's persistent state (capped at 255 bytes). Escape cost depends on the character:

| Name type | Cost per char | One run fits |
|---|---|---|
| ASCII letters, digits, `-`, `_`, `.` | 1 | 225 |
| Accented Latin, Greek, Cyrillic (2 bytes) | 4 | 54 |
| Most CJK and symbols like `☕` (3 bytes) | 6 | 36 |
| Emoji and astral characters (4 bytes) | 8 | 27 |

Each separate escaped run also spends 6 characters on the `:` bracketing pair, and mixed names fit less than any single row suggests. Names producing an over-long id are refused with `400 malformed_name` before any actor wakes; `encodeAgentName` itself throws rather than returning an unusable id.

## What the Mount Answers Itself

No actor is woken for any of these responses:

| Request | Answer |
|---|---|
| `/health/liveness`, `/health/readiness` | `200 ok` — no actor woken, no mount info in body |
| A path outside `base` | the `fallback` handler, or `404` |
| Unknown mount key, malformed address, empty name | `404` with one shared body |
| A name with no faithful actor id | `400`, naming the problem |
| A shape matching no transport (e.g. `PUT`, `GET` on an RPC address, spurious upgrade) | `405` with an `Allow` header |

Refusals from the mount carry a JSON body with an `error` of `not_found`, `method_not_allowed`, or `malformed_name`; answers from the agent are relayed unchanged. Set `health: false` when the surrounding function owns its own health routes.

## Composing with Other Routes

A mount does not need to own the whole function. The `fallback` option receives every request whose path is not under `base`, so the function's own handler keeps its routes while agent addresses never reach it:

```ts
export default {
  fetch: mountAgents<Env>((env) => ({ conversation: env.CONVERSATION }), {
    base: "/agents",
    fallback: myRouter.fetch,
    health: false,
  }),
};
```

## Cross-origin Browsers

Absent a `cors` option, the mount sends no CORS headers and answers `OPTIONS` with `405`, blocking pages from other origins. Enable it when a browser page served elsewhere must open an `EventSource` or fetch an RPC address. Note this is a passthrough only — it does not authenticate and never substitutes for `authorize`. Mount names are ordinary path segments, not secrets; they are part of the address every legitimate client already knows.

## See Next

- mountAgents reference
- AgentClient constructor
- AgentSocketServer and AgentHttpServer
- webSocket()

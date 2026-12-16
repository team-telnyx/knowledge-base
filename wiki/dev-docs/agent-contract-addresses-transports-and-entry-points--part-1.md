---
title: 'Agent Contract: Addresses, Transports, and Entry Points'
summary: A deployed agent exposes a single address, transport selection by request
  shape, and entry points inherited from Edge Compute's StatefulActor, governed by
  two authorization gates and a shared alarm-driven task scheduler.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/contract/address-and-transports
- url: https://developers.telnyx.com/docs/agent-sdk/contract/entry-points
updated_at: 2026-12-15T16:33:25Z
---

# Agent Contract: Addresses, Transports, and Entry Points

*Part 1 of 2 — see also: [Part 2](agent-contract-addresses-transports-and-entry-points--part-2.md)*

A deployed agent exposes a single address, transport selection by request shape, and entry points inherited from Edge Compute's StatefulActor, governed by two authorization gates and a shared alarm-driven task scheduler.

## The Agent Address

Every conversation of a deployed agent is reachable at a single address:

```text
https://<name>-<func-id-prefix>.telnyxcompute.com/agents/<name>/<conversation>
```

The host is the Edge Compute function's [public URL](/docs/edge-compute/configuration/routing#public-url-pattern). The path is the mount's.

## Transport Selection by Request Shape

The shape of the request selects the transport, not the path:

| The client sends | It gets | Use |
|---|---|---|
| `Upgrade: websocket` | The agent socket protocol: state and message sync, cursor-based resume | Clients, and the voice media stream |
| `GET …?subscribe=state` | Server-Sent Events | State and message streams in a browser |
| `POST …/rpc/<method>` | One RPC call, JSON in and out | Any HTTP client |

The upgrade reaches the instance's [`webSocket(ws, req)`](/docs/edge-compute/stateful-actors/api-reference/base#websocket-ws-req) entry. The `GET` and the `POST` reach its [`fetch(req)`](/docs/edge-compute/stateful-actors/api-reference/base#fetch-req) entry.

On a deployed function, Server-Sent Events arrive in batches about once a second rather than live. The WebSocket carries the same frames on the same address and is the live path. [AgentHttpServer](/docs/agent-sdk/internals/the-http-server) has the detail.

The [AgentClient](/docs/agent-sdk/client-sdk/constructor) wraps the socket, and any HTTP or WebSocket client can speak the wire. The mount routes and adds no policy of its own. Two gates decide who may call.

## Authorization Gates

The mount's `authorize` runs at the edge, and the agent's [`authorize`](/docs/agent-sdk/interface/authorize) runs inside the instance. [Mounting Agents](/docs/agent-sdk/mounting-agents) is the reference, and its [authorization section](/docs/agent-sdk/mounting-agents#authorization-composes-—-it-does-not-replace) covers both gates.

## Entry Points

The `Agent` class extends Edge Compute's [`StatefulActor`](/docs/edge-compute/stateful-actors/api-reference/base), and the platform calls it through the actor's entries:

| Entry point | Invoked by | Contract |
|---|---|---|
| [`fetch(req)`](/docs/edge-compute/stateful-actors/guides/project-structure#two-exports) on the function | Every request to the address | Answered by `mountAgents`, which resolves the instance and picks the transport. [The Address and Transports](/docs/agent-sdk/contract/address-and-transports) has the three. |
| Any method marked `@rpc` | `POST …/rpc/<method>` on the conversation's address, and the socket's RPC frames | One call, JSON in and out, within the [30-second budget](/docs/edge-compute/stateful-actors/api-reference/errors). Work that needs longer goes to a queued task. |
| A public method | A call through an [`ActorStub`](/docs/edge-compute/stateful-actors/api-reference/stub), from the function or from another instance | Actor RPC, under the [dispatch rules](/docs/edge-compute/stateful-actors/api-reference/base#dispatch-rules) of `StatefulActor`. `@rpc` does not apply to it. |
| [`webSocket(ws, req)`](/docs/edge-compute/stateful-actors/api-reference/base#websocket-ws-req) | A WebSocket upgrade on the conversation's address | The class owns the socket. The default runs the agent socket protocol, and the `voice()` mixin takes a call's media stream. The mixin is the `@telnyx/edge-runtime/voice` export of [The Agent Runtime SDK](/docs/agent-sdk/runtime-sdk). |
| `onTask(name, payload, ctx)` | The task scheduler, when a due task names no method on the class | Delivered at least once, inside the [alarm handler](/docs/edge-compute/stateful-actors/alarms), with a budget on the order of minutes. A task that names a method on the class is delivered to that method. [`queue()`](/docs/agent-sdk/interface/queue) creates a task. |
| `authorize(token, req)` | Every connection, once | Resolve the credential into claims. [`authorize`](/docs/agent-sdk/interface/authorize) is the reference, and [Mounting Agents](/docs/agent-sdk/mounting-agents#authorization-composes-—-it-does-not-replace) has both gates. |
| `onConnect(conn)`, `onAttach(att)` | A connection, as it is established and as it is admitted | Hooks. |
| [`alarm(info)`](/docs/edge-compute/stateful-actors/api-reference/base#alarm-alarminfo) | The platform's alarm | Reserved by the SDK, which drives the task scheduler with it. |

One instance runs one of these [at a time](/docs/edge-compute/stateful-actors/concepts/execution-model), so a handler never interleaves with another on the same conversation. [Execution Model](/docs/agents/model/execution-model) has the rest of the rules. A webhook is a request to `fetch` like any other, and what the function does with it is the function's own code.

## Activation and Constructor

The platform constructs the class on every activation. The constructor opens the instance's stores and re-arms the task scheduler before the instance takes a call:

```ts
// agent/agent.ts
constructor(ctx, env, options = {}) {
  super(ctx, env);
  // …
  this._tasks = new TaskScheduler(ctx.storage, () => randomUUID());
  this._state = new StateStore(ctx.storage, () => this.initialState());
  ctx.blockConcurrencyWhile(async () => {
    await beginActivation(ctx.storage);
    await this._tasks.rearm(this.now());
  });
}
```

- [`StatefulActor`](/docs/edge-compute/stateful-actors/api-reference/base#construction) receives `ctx` and `env` through `super(ctx, env)`. It keeps them as `this.ctx` and `this.env`.
- [`ctx.storage`](/docs/edge-compute/stateful-actors/api-reference/storage) backs the task scheduler and the state store. The message log and the event log are built on it too.
- [`ctx.blockConcurrencyWhile`](/docs/edge-compute/stateful-actors/api-reference/context#ctx-blockconcurrencywhile-fn) runs the store setup and the re-arm. Every other call waits until both finish. The callback has a 30-second budget.

## The Fetch Entry

The class does not override the actor's `fetch`. It inherits the default:

```ts
// stateful-actor.ts
async fetch(_req) {
  return new Response("Not Found", { status: 404 });
}
```

- [`fetch(req)`](/docs/edge-compute/stateful-actors/api-reference/base#fetch-req) receives every request to the instance that is not an upgrade. A class that serves the streams and RPC over HTTP overrides it and passes the request to an [`AgentHttpServer`](/docs/agent-sdk/internals/the-http-server).

## The WebSocket Entry

The class overrides the actor's `webSocket` and hands each socket to its [socket server](/docs/agent-sdk/internals/the-socket-server):

```ts
// agent/agent.ts
webSocket(ws, req) {
  if (!this._overridesSeam("authorize") &&
    !this._overridesSeam("onAttach") &&
    !this._overridesSeam("webSocket")) {
    throw new AgentSocketsNotEnabledError();
  }
  return this._socketServer().attach(ws, req);
}
```

- [`webSocket(ws, req)`](/docs/edge-compute/stateful-actors/api-reference/base#websocket-ws-req) receives the accepted socket and the handshake request. A class that overrides none of the three seams throws before it touches the socket, so the socket is refused.

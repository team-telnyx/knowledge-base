---
title: Telnyx Agent SDK Runtime Package
summary: Reference overview of the @telnyx/edge-runtime package, its subpath exports,
  the Agent class interface groups, and the internal serving layers on the Agent Runtime
  Platform.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/runtime-sdk
updated_at: 2026-12-15T16:36:18Z
---

# Telnyx Agent SDK Runtime Package

Reference overview of the @telnyx/edge-runtime package, its subpath exports, the Agent class interface groups, and the internal serving layers on the Agent Runtime Platform.

## Package Exports

The Agent class is hosted by the Agent Runtime Platform, which invokes it at its entry points. See Entry Points for detail.

- `@telnyx/edge-runtime` — The `Agent` class, the `StatefulActor` it extends, and the types of the environment and its bindings.
- `@telnyx/edge-runtime/client` — `AgentClient`, documented as The Agent Client SDK.
- `@telnyx/edge-runtime/mount` — `mountAgents`, the function entry that serves every instance at one address.
- `@telnyx/edge-runtime/agent-socket` — `AgentSocketServer`, the server half of the agent socket protocol.
- `@telnyx/edge-runtime/agent-http` — `AgentHttpServer`, the streams and RPC over HTTP.
- `@telnyx/edge-runtime/voice` — The `voice()` mixin, with Telnyx STT and TTS for calls.
- `@telnyx/edge-runtime/internal` — Seams for trusted adapters, such as the harness's. Not for application code.

## The Interface

The pages document the `Agent` class in two parts. The Interface is what is exposed to the layer above: the class and what an instance has.

- Lifecycle — Construct an instance with its options, and erase everything it holds.
- Values — Reach the message log, the event log, the bindings and the actor context.
- State — Read and write the instance's persistent state, and react to its changes.
- Tasks — Run work after the request returns, now, later or at an interval.
- Children — Create, list and end child instances.
- Connections — Decide who may connect, and receive the sockets and requests that arrive.
- RPC — Make a method callable over the address.

Bring Your Own Framework shows the glue code that runs any framework on the class.

## The Internals

The Internals describe how the class is served on the Agent Runtime Platform.

- Entry Points — The methods the platform invokes on the class.
- The Address and Transports — Where an instance answers, and over what.
- Mount — The function entry that serves every instance at one address.
- AgentSocketServer — The server half of the agent socket protocol.
- AgentHttpServer — The streams and RPC over HTTP.
- Limits — The budgets, retries, storage and name lengths an instance works within.

---

Source: [https://developers.telnyx.com/docs/agent-sdk/runtime-sdk](https://developers.telnyx.com/docs/agent-sdk/runtime-sdk)

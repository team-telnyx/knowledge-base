---
title: Telnyx Agent SDK Inside Reference
summary: A synthesized reference for the Telnyx Agent SDK internals, covering configuration
  fields in agent.json, the generated deployment code at .telnyx/, the harness that
  binds model and tools, and how inbound webhooks, RPC calls, and SSE streams flow
  through the managed agent to produce replies.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/channels
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/instructions
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/memory
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/model
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/phone
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/secrets
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/tools
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/voice
- url: https://developers.telnyx.com/docs/agent-sdk/inside/generated-code
- url: https://developers.telnyx.com/docs/agent-sdk/inside/harness
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/call-webhook
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/messaging-webhook
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/rpc-methods
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/streams
- url: https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/admit
updated_at: 2026-12-15T16:35:47Z
---

# Telnyx Agent SDK Inside Reference

*Part 2 of 2 — see also: [Part 1](telnyx-agent-sdk-inside-reference--part-1.md)*

A synthesized reference for the Telnyx Agent SDK internals, covering configuration fields in agent.json, the generated deployment code at .telnyx/, the harness that binds model and tools, and how inbound webhooks, RPC calls, and SSE streams flow through the managed agent to produce replies.

## The Harness

The harness is the apparatus the configuration plugs into — the model, tools, instructions, and step limit. `buildHarness()` in `managed/agent.ts` calls `createHarness()` from the harness SDK, built once per activation by `harness(card)`. It fills seven spec fields: `ports` (runtime ports via `createRuntimeAgentHarnessPorts`), `model` (host override or `chatLanguageModel`, wrapped with `observeModelErrors`), `tools` (from `specTools` with host tools merged on top), `activeTools`/`authorization` (approval policy), `instructions` (with memory card appended via `withCard` when memory is on), and `limits` (`{ steps }`, default 8). ([Harness](https://developers.telnyx.com/docs/agent-sdk/inside/harness))

`callHarness(card)` builds a second harness for calls when any tool is marked `ask`: calls can't wait for approval, so every `ask` becomes `deny` for that run. Without any `ask` tools, calls share the main harness instance. The host (second argument to `defineManagedAgent(spec, host)`) can supply tools, replace the model, provide `authorization`, and name `environmentKeys`. Approvals fail closed without the authorization port registered from the host's `authorization`.

## Request Handling

Three ingress paths feed the agent:

**Webhooks** arrive at `channelRoutes` in `.telnyx/index.ts`, signature-verified against the account public key. A messaging webhook (`POST /webhooks/messaging_profile/<id>`) extracts the sender's number as the conversation key and calls `receiveVia()` on the instance stub at `/agents/<name>/<number>`. A call webhook (`POST /webhooks/call_control_application/<id>`) answers the call, then opens a media WebSocket to `/agents/<name>/<call_control_id>?media=call` where the voice class's `webSocket()` starts the turn engine. ([Call Webhook](https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/call-webhook), [Messaging Webhook](https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/messaging-webhook))

**RPC methods** are reached via `telnyx-acp invoke` and `telnyx-acp rpc`. Only methods marked `@rpc` dispatch over the mount: `receive()` delivers text (the reply comes back on the state stream as `lastReply`), `approve`/`deny`/`inspectApproval`/`pendingApproval`/`run` manage approvals and run status. Each calls `ready()` first to recover interrupted runs. ([RPC Methods](https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/rpc-methods))

**Streams** via `fetch()` override: GET requests return Server-Sent Events, and POSTs to `…/rpc/<method>` make RPC calls. Both use `AgentHttpServer` over `connectionEngine`, so they share the same `authorize` checks. Without a host `authorize`, every caller gets read and RPC grants. ([Streams](https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/streams))

## Turn Taking

Every ingress path ends at `admit()` in `managed/agent.ts`:

```ts
async admit(text, from, key) {
  if (from !== undefined) await this.setState({ from });
  const harness = await this.ready();
  const accepted = await harness.accept(text, { key: key ?? randomUUID() });
  return { runId: accepted.runId, duplicate: accepted.duplicate };
}
```

Three things happen: the sender is written to state first (so the memory profile is known before the harness is built), `ready()` returns the harness (building it on first call and recovering interrupted runs), and `accept()` admits one run under the idempotency key. A redelivered message with the same key returns `duplicate: true` and admits nothing. ([Admit](https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/admit))

`ready()` builds the harness once per activation, reading the memory card at that time — not a live-updating view. `harness.recover()` queues every run still to be executed, including those interrupted by a restart; every entry point that touches the harness goes through `ready()`, so recovery runs once before new work. A call asks for `ready({ calls: true })`, which uses the call-specific harness that leaves out `ask` tools.

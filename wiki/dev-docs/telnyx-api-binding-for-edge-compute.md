---
title: Telnyx API Binding for Edge Compute
summary: The Telnyx API binding injects a ready-to-use, authenticated Telnyx client
  onto the `env` object inside Edge Compute functions, so you never handle API keys
  directly. Declare a `[telnyx]` block with a free-formed `binding` name in `func.toml`,
  run `telnyx-edge types` for editor autocomplete, then call resources like `env.MY_TELNYX.messages.send(...)`
  or `env.MY_TELNYX.balance.retrieve()`.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/telnyx-api
- url: https://developers.telnyx.com/docs/edge-compute/telnyx-api/api-reference
- url: https://developers.telnyx.com/docs/edge-compute/telnyx-api/handling-calls
- url: https://developers.telnyx.com/docs/edge-compute/telnyx-api/quick-start
- url: https://developers.telnyx.com/docs/edge-compute/telnyx-api/receiving-messages
updated_at: 2026-12-15T16:02:24Z
---

# Telnyx API Binding for Edge Compute

The Telnyx API binding injects a ready-to-use, authenticated Telnyx client onto the `env` object inside Edge Compute functions, so you never handle API keys directly. Declare a `[telnyx]` block with a free-formed `binding` name in `func.toml`, run `telnyx-edge types` for editor autocomplete, then call resources like `env.MY_TELNYX.messages.send(...)` or `env.MY_TELNYX.balance.retrieve()`.

## Overview

The Telnyx API binding exposes a pre-authenticated Telnyx client on `env`. Credentials are injected at the edge and never appear in your code, bundle, or logs. The binding name (`MY_TELNYX` in the examples) comes from the `binding` field in your `func.toml`.

```ts
import { env } from "@telnyx/edge-runtime";

await env.MY_TELNYX.messages.send({
  from: "+13125550100",
  to: "+13125550101",
  text: "Hello from Edge Compute",
});
```

- **Free-formed name** — set whatever name you want as `binding` in `func.toml`; it becomes the property on `env`.
- **Typed** — run `telnyx-edge types` to get full TypeScript types for `env.MY_TELNYX`.
- **One per organization** — every function in the org shares the same binding.

See Quick Start for the end-to-end walkthrough, and the [CLI reference](https://developers.telnyx.com/docs/edge-compute/reference/cli#bindings) for org-level credential management.

## Calling the API

Calls take the form `env.MY_TELNYX.<resource>.<method>(...)`, using camelCase resource names (`messages`, `calls`, `balance`, `availablePhoneNumbers`) and method names (`.send`, `.dial`, `.list`, `.retrieve`). The names don't always match raw HTTP endpoints — for example `messages.send` maps to `POST /messages` but `messages.cancelScheduled` maps to `DELETE /messages/{id}`.

Discover available resources and methods via:

- **Editor autocomplete** after running telnyx-edge types
- **[Client method reference (api.md)](https://github.com/team-telnyx/telnyx-node/blob/master/api.md)** — full list of `<resource>.<method>(...)` with endpoint mappings
- **[HTTP API reference](https://developers.telnyx.com/docs/api)** — endpoint parameters and behavior

```ts
await env.MY_TELNYX.messages.send({ from: "+13125550100", to: "+13125550101", text: "Hello" });
await env.MY_TELNYX.calls.dial({ connection_id: "2985…", from: "+13125550100", to: "+13125550101" });
await env.MY_TELNYX.availablePhoneNumbers.list({ filter: { country_code: "US" } });
await env.MY_TELNYX.balance.retrieve();
```

List and retrieve calls expose the payload on `.data`.

## Error Handling

API calls reject on errors. Catch and inspect the rejection object:

```ts
try {
  await env.MY_TELNYX.messages.send({ from: "+13125550100", to: "+13125550101", text: "Hello" });
} catch (err: any) {
  // err.status (e.g. 400), err.message, err.error (parsed body)
}
```

## Receiving Messages

Inbound SMS arrives as a `message.received` webhook. Parse it through the binding with `env.MY_TELNYX.webhooks`, then reply using `env.MY_TELNYX.messages.send(...)`. Replies to Telnyx numbers are on-net (no 10DLC campaign). See Receiving Messages for the full handler setup and a keyword auto-reply pattern.

## Handling Calls

Inbound voice uses Call Control webhooks. On `call.initiated` answer the call; on `call.answered` play audio. Use `env.MY_TELNYX.calls.actions.answer(id, {})` and `env.MY_TELNYX.calls.actions.startPlayback(id, { audio_url })`. Time-of-day routing is done by calling `calls.actions.transfer` on `call.initiated` instead. See Handling Calls for the complete example.

## Quick Start

1. Create a function: `telnyx-edge new-func --language ts --name my-func`
2. Add `[telnyx]` with `binding = "MY_TELNYX"` to `func.toml`
3. Generate types: `telnyx-edge types`
4. Write the handler using `env.MY_TELNYX`
5. Ship: `telnyx-edge ship`
6. Call the printed function URL

See Quick Start for a complete balance-check example.

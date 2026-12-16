---
title: Telnyx Agent Gateway Quick Start
summary: Creates an Agent Gateway on a Telnyx Network using a WireGuard interface,
  waits for the gateway to become ready, issues an authentication key, connects an
  Edge Compute agent through a network binding, and optionally deletes the gateway.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/quick-start
updated_at: 2026-12-15T16:32:41Z
---

# Telnyx Agent Gateway Quick Start

Creates an Agent Gateway on a Telnyx Network using a WireGuard interface, waits for the gateway to become ready, issues an authentication key, connects an Edge Compute agent through a network binding, and optionally deletes the gateway.

## Prerequisites

- A [WireGuard Interface](/docs/network/wireguard-interfaces/quick-start) on a [Network](/docs/network/overview). The interface used in this guide has the id `c788eb40-a4c0-4bf5-8f84-976027960f8e`.
- An Edge Compute function and the `telnyx-edge` CLI, as described in the [Edge Compute Quick Start](/docs/edge-compute/quickstart).

## Create the Agent Gateway

Send [POST /v2/agent_gateways](/api-reference/agent-gateways/create-an-agent-gateway) with the WireGuard Interface's `id`:

```json
{
  "name": "support-gw",
  "wireguard_interface_id": "c788eb40-a4c0-4bf5-8f84-976027960f8e"
}
```

The response returns the instance `pending`, with no `gateway_url` yet. The `network_id` is the WireGuard Interface's *Network*.

## Wait for the Gateway

Poll [GET /v2/agent_gateways/{id}](/api-reference/agent-gateways/retrieve-an-agent-gateway) until `status` is `ready`. The instance joins the WireGuard Interface as a peer named `agw-32ce035d-3165-4031-b1a7-a7c0c259590a`, which puts the interface in `provisioning` again. The instance is `ready` once the interface is `provisioned` and the instance answers through the tunnel — in this guide that took 172 seconds.

```json
{
  "data": {
    "id": "32ce035d-3165-4031-b1a7-a7c0c259590a",
    "status": "ready",
    "gateway_url": "http://172.27.0.4:4000"
  }
}
```

## Issue a Key

The instance refuses a request without a [key](/docs/agent-gateway/authentication/keys). Send [POST /v2/agent_gateways/{id}/keys](/api-reference/agent-gateway-keys/create-a-key) with a name for the agent that holds it:

```json
{
  "name": "support-agent"
}
```

The response carries the key's value in `key`, and no later response returns it.

## Connect an Agent

An agent on Edge Compute reaches the instance through a [network binding](/docs/edge-compute/runtime/bindings/network) to the instance's WireGuard Interface. In the function's `func.toml`, bind the interface and set the instance's `gateway_url`:

```toml
[network.PRIVATE_NET]
id = "c788eb40-a4c0-4bf5-8f84-976027960f8e"

[env_vars]
GATEWAY_URL = "http://172.27.0.4:4000"
```

Store the key from [Issue a Key](#issue-a-key) as a secret:

```bash
telnyx-edge secrets add AGENT_GATEWAY_KEY "$AGENT_GATEWAY_KEY"
```

The function sends a chat completion to `gateway_url` through the binding, with the key:

```ts
import * as http from "node:http";
import { env } from "@telnyx/edge-runtime";

const { GATEWAY_URL, AGENT_GATEWAY_KEY } = process.env;

const server = http.createServer(async (req, res) => {
  if (req.url === "/health" || req.url?.startsWith("/health/")) {
    res.writeHead(200); res.end(); return;
  }
  const response = await env.PRIVATE_NET.fetch(`${GATEWAY_URL}/v1/chat/completions`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${AGENT_GATEWAY_KEY}`
    },
    body: JSON.stringify({
      model: "GLM-5.3-Flash",
      messages: [{ role: "user", content: "Say hello in five words." }]
    })
  });
  const completion = await response.json();
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ answer: completion.choices[0].message.content }));
});

server.listen(process.env.PORT || 8080);
```

Generate the binding's types, and ship the function:

```bash
telnyx-edge types
telnyx-edge ship
```

Send the function a request:

```bash
curl https://acme-agent-6a01e98a-b.telnyxcompute.com
```

```json
{"answer":"Hello, nice to meet you!"}
```

The instance's [spend logs](/docs/agent-gateway/observability/spend-logs) list the request under the key `support-agent`.

## Delete the Agent Gateway

[DELETE /v2/agent_gateways/{id}](/api-reference/agent-gateways/delete-an-agent-gateway) returns the instance `deleting`. The gateway stops answering at once, and seconds later [GET /v2/agent_gateways/{id}](/api-reference/agent-gateways/retrieve-an-agent-gateway) returns a `404`.

```json
{
  "data": {
    "id": "32ce035d-3165-4031-b1a7-a7c0c259590a",
    "status": "deleting"
  }
}
```

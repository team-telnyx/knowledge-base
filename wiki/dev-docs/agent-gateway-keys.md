---
title: Agent Gateway Keys
summary: Keys are credentials for an Agent Gateway instance's API, issued to agents
  or teams and presented as bearer tokens on every request. Telnyx holds the master
  key and never displays it again after issuance.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/authentication/keys
updated_at: 2026-12-15T16:31:56Z
---

# Agent Gateway Keys

Keys are credentials for an Agent Gateway instance's API, issued to agents or teams and presented as bearer tokens on every request. Telnyx holds the master key and never displays it again after issuance.

## Issuance

Send [`POST /v2/agent_gateways/{id}/keys`](https://developers.telnyx.com/api-reference/agent-gateway-keys/create-a-key) to create a key. Every field is optional, and a key's `name` is unique within the instance.

A key created with a `team_id` belongs to that team and inherits the team's allow list, along with its budget and rate limits.

```json
{
  "name": "support-agent",
  "team_id": "d7b21324-a2bf-406c-ba49-c6ec4d23d476",
  "expires_in": "30d"
}
```

The response returns the key value in the `key` field only once. The `id` field is a hash of the key that the instance stores internally; subsequent operations reference the key by this `id`.

```json
{
  "data": {
    "id": "f739ad190d29e2a5e658c3a486111953e6c18d746fd04374962ab150aae17757",
    "key": "sk-EXAMPLE-KEY-VALUE",
    "name": "support-agent",
    "team_id": "d7b21324-a2bf-406c-ba49-c6ec4d23d476",
    "expires_at": "2026-11-25T16:05:09.835451Z",
    "blocked": false,
    "...
  }
}
```

## Presentation

The agent sends the key on every request as a bearer token in the `Authorization` header:

```
Authorization: Bearer <key>
```

The instance rejects any request lacking a valid key.

## Expiry

The `expires_in` field sets the key's lifetime as a number followed by a unit: `s` (seconds), `m` (minutes), `h` (hours), or `d` (days), such as `30d`. The response includes the computed `expires_at` timestamp.

Updating `expires_in` via [`PATCH /v2/agent_gateways/{id}/keys/{key_id}`](https://developers.telnyx.com/api-reference/agent-gateway-keys/update-a-key) resets the expiry clock from the moment of the update.

## Blocking and Revocation

Setting `"blocked": true` causes the instance to refuse the key while preserving its settings and spend history. Setting `"blocked": false` re-enables the key.

[`DELETE /v2/agent_gateways/{id}/keys/{key_id}`](https://developers.telnyx.com/api-reference/agent-gateway-keys/delete-a-key) permanently revokes the key. The response returns the key object without its value.

All key changes—including blocks and revocations—propagate to the instance within one minute.

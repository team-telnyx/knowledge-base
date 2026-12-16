---
title: Agent Gateway Authorization Controls
summary: Telnyx Agent Gateway lets you restrict model access via allow lists, filter
  requests and responses with guardrails, combine guardrails into reusable policies,
  and limit which MCP tools and servers each key or team can reach.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/allow-lists
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/guardrails
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/policies
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/tool-permissions
updated_at: 2026-12-15T16:32:50Z
---

# Agent Gateway Authorization Controls

*Part 2 of 2 — see also: [Part 1](agent-gateway-authorization-controls--part-1.md)*

Telnyx Agent Gateway lets you restrict model access via allow lists, filter requests and responses with guardrails, combine guardrails into reusable policies, and limit which MCP tools and servers each key or team can reach.

## Tool Permissions

Each [key](/docs/agent-gateway/authentication/keys) or [team](/docs/agent-gateway/authorization/allow-lists#teams) names the MCP servers and tools it may use. The gateway hides everything else from the agent and refuses requests for it.

### MCP Servers

A key reaches the [MCP servers and APIs](/docs/agent-gateway/targets/tools) granted to it or to its team, and the servers open to every key. When both the key and its team have a grant, the key reaches only the servers and tools in both. A key with no grant from either reaches only servers open to every key. `PUT /v2/agent_gateways/{id}/keys/{key_id}/tool_permissions` replaces a key's grant, and the same path under a team replaces the team's. Each entry names a server by its `id`.

```json
{
  "servers": [
    { "id": "88d5a97b-4080-4855-8bac-a39811b1dc24", "tools": ["get_order"] }
  ]
}
```

`tools: []` grants every tool the server exposes, and `servers: []` grants none. `tools/list` returns the tools of the servers the key reaches. A changed grant reaches the instance within a minute.

### Tools

Within a server, a grant can name some of its tools. A server can also expose only some of its tools to every key. The gateway refuses a `tools/call` request for a tool outside these limits, and the request never reaches the server. The agent gets an error result in place of the tool's result.

### Agents

A key or team can name the agents it may reach (Coming soon). A key reaches every agent on the instance until it or its team names some. When both name agents, the key reaches only the agents in both. The gateway refuses requests to any other agent.

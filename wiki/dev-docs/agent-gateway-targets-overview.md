---
title: Agent Gateway Targets Overview
summary: 'Targets grant an Agent Gateway instance its capabilities, each kind exposing
  its own endpoint: models share one OpenAI-compatible API at /v1, tools from every
  MCP server and REST API combine into one MCP server at /mcp, and agents (coming
  soon) have per-agent paths at /a2a/{agent}.'
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/targets
- url: https://developers.telnyx.com/docs/agent-gateway/targets/models
- url: https://developers.telnyx.com/docs/agent-gateway/targets/tools
updated_at: 2026-12-15T16:32:54Z
---

# Agent Gateway Targets Overview

Targets grant an Agent Gateway instance its capabilities, each kind exposing its own endpoint: models share one OpenAI-compatible API at /v1, tools from every MCP server and REST API combine into one MCP server at /mcp, and agents (coming soon) have per-agent paths at /a2a/{agent}.

## Targets Overview

Each Agent Gateway instance gains its capabilities through **targets**, with each target kind exposing a dedicated endpoint:

- **Models** share one OpenAI-compatible API at `{gateway_url}/v1`. The request's `model` field selects the model.
- **Tools** from every MCP server and REST API added to the instance are combined into a single MCP server at `{gateway_url}/mcp`.
- **Agents** (coming soon) each have a path at `{gateway_url}/a2a/{agent}`, operating over agent-to-agent (A2A), with the instance forwarding their requests.

The instance authenticates to each MCP server and API using the [outbound authentication](/docs/agent-gateway#outbound-authentication) method configured on it. Telnyx-hosted models require no credentials.

Allow lists limit the models a key may use, and tool permissions limit its tools and agents.

## Models

An Agent Gateway instance serves Telnyx-hosted models at its `gateway_url`, compatible with OpenAI or Anthropic clients without modification.

| Path | Description |
| --- | --- |
| `GET {gateway_url}/v1/models` | Lists the models the instance serves. |
| `POST {gateway_url}/v1/chat/completions` | Chat completions with streaming and tool use. |
| `POST {gateway_url}/v1/responses` | Responses in the OpenAI Responses API format. |
| `POST {gateway_url}/v1/messages` | Messages in the Anthropic Messages API format. |

Every instance serves these models, and models from other providers cannot be added:

| Model | Telnyx Inference Model | Reasoning |
| --- | --- | --- |
| `GLM-5.3` | `zai-org/GLM-5.3` | Yes |
| `GLM-5.3-Flash` | `zai-org/GLM-5.3-Flash` | Yes |
| `DeepSeek-V4.1-Flash` | `deepseek-ai/DeepSeek-V4.1-Flash` | No |
| `Qwen3.8-27B` | `Qwen/Qwen3.8-27B` | Yes, low effort |
| `Qwen3.8-27B-nothink` | `Qwen/Qwen3.8-27B` | No |

Models have no individual settings. Each key and team manages an allow list of usable models and a budget and rate limits for requests. Requests set their own retries, timeout, and fallbacks.

### Set Up

Instances serve [Telnyx Inference](/docs/inference/models) as soon as `ready`, with no setup required. `[GET /v2/agent_gateways/{id}/models](/api-reference/agent-gateways/list-an-agent-gateways-models)` lists them.

### Use

Requests originate from a host on the instance's Network, go to `gateway_url`, and carry a key as a bearer token.

```bash
# List models
curl "$GATEWAY_URL/v1/models" -H "Authorization: Bearer $AGW_KEY"

# Send a chat completion
curl "$GATEWAY_URL/v1/chat/completions" \
  -H "Authorization: Bearer $AGW_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "GLM-5.3-Flash", "messages": [{"role": "user", "content": "In one sentence, what does a gateway do?"}]}'
```

Models behave identically to [Telnyx Inference](/docs/inference/getting-started), including [reasoning](/docs/inference/getting-started), [streaming](/docs/inference/getting-started#streaming), and [function calling](/docs/inference/functions).

## Tools

An Agent Gateway instance combines tools from every Model Context Protocol (MCP) server and REST API into a single MCP server at `{gateway_url}/mcp`. The gateway routes each tool request to the owning server or API using that target's credentials, and also serves MCP prompts and resources.

### Set Up

**MCP Servers**: Add via [`POST /v2/agent_gateways/{id}/mcp_servers`](/api-reference/agent-gateway-mcp-servers/add-an-mcp-server) by MCP endpoint.

```json
{
  "name": "orders",
  "url": "http://172.27.0.3:9000/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" }
}
```

**APIs**: Add via [`POST /v2/agent_gateways/{id}/apis`](/api-reference/agent-gateway-apis/add-an-api) by OpenAPI description URL.

```json
{
  "name": "petstore",
  "spec_url": "https://petstore3.swagger.io/api/v3/openapi.json",
  "base_url": "https://petstore3.swagger.io/api/v3"
}
```

OpenAPI 3.0, 3.1, and Swagger 2.0 are supported. Without a `base_url`, the first `servers` entry is used.

### Outbound Authentication

Each MCP server and API holds its auth method and credentials in `auth`. Responses return only `auth.type`.

| `auth.type` | Method |
| --- | --- |
| `api_key`, `bearer_token`, `basic`, `token`, `authorization` | [API keys](/docs/agent-gateway/outbound/api-keys) |
| `oauth_client_credentials` | [OAuth client credentials](/docs/agent-gateway/outbound/oauth-client-credentials) |
| `passthrough` | [Token passthrough](/docs/agent-gateway/outbound/token-passthrough) |
| `aws_sigv4` | [AWS Signature Version 4](/docs/agent-gateway/outbound/aws-signature-v4) (MCP only) |
| `none` | No credential |

OAuth authorization code and token exchange are coming soon.

### Settings

| Field | Description |
| --- | --- |
| `name` | Prefixes tools; up to 100 letters/digits/_/; unique across targets. |
| `url` / `spec_url` | Address. `transport` for MCP: `http` (default) or `sse`. |
| `auth` | Outbound authentication method and credentials. |
| `tools` | Exposed tools by name; `[]` exposes all. |
| `static_headers` | Headers sent on every request. |
| `forwarded_headers` | Headers copied from the agent's request. |
| `open_to_every_key` | Opens to all keys; otherwise requires tool permissions. |

Only `name` and `url`/`spec_url` are required.

### Operations as Tools

Each `get`, `post`, `put`, `patch`, `delete` operation becomes a tool:

| Tool Part | Source |
| --- | --- |
| Name | `operationId` lowercased, spaces as underscores, prefixed by API name. |
| Description | `summary`, or `description`, or method+path. |
| Arguments | Path/query parameters + JSON body as `body`. |

Example: `findPetsByStatus` on API `petstore` becomes `petstore-findpetsbystatus`.

### Changes

Update via MCP servers#Update or APIs#Update PATCH endpoints. `DELETE` removes a server or API.

### Use

Any MCP client connects to `{gateway_url}/mcp` over [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#streamable-http), presenting a key as bearer token.

### Tool Names

Tools are prefixed with their server/API name. Example:

```json
{
  "tools": [
    { "name": "orders-create_ticket", "description": "Open a support ticket with a subject." },
    { "name": "orders-get_order", "description": "Look up an order by its ID." }
  ]
}
```

### Server Scoping

`{gateway_url}/mcp/{server}` serves only that server's tools, still prefixed. A comma-separated list `{gateway_url}/mcp/github,jira` serves several. The `x-mcp-servers` header narrows `{gateway_url}/mcp` similarly. Permissions still apply.

### Results

API tool results return the API's `2xx` response body. Other responses are errors:

```
Error: upstream returned HTTP 404
```

### Tool Search

With tool search enabled (coming soon), `tools/list` returns four search tools:

- `mcp_tool_search`: keyword/embedding search returning matching tools.
- `mcp_tool_call`: invokes a found tool.
- `agent_search`: finds agents by query.
- `skill_search`: finds skills by query.

Search covers only the key's permitted tools.

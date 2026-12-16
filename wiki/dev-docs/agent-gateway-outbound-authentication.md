---
title: Agent Gateway Outbound Authentication
summary: Agent Gateway instances authenticate to MCP servers and APIs using static
  credentials, AWS Signature Version 4, OAuth client credentials, or token passthrough.
  Each auth type is configured once on the server or API in the gateway's `auth` block,
  then applied to every request the gateway sends on behalf of agents.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/outbound/api-keys
- url: https://developers.telnyx.com/docs/agent-gateway/outbound/aws-signature-v4
- url: https://developers.telnyx.com/docs/agent-gateway/outbound/oauth-client-credentials
- url: https://developers.telnyx.com/docs/agent-gateway/outbound/token-passthrough
updated_at: 2026-12-15T16:32:40Z
---

# Agent Gateway Outbound Authentication

Agent Gateway instances authenticate to MCP servers and APIs using static credentials, AWS Signature Version 4, OAuth client credentials, or token passthrough. Each auth type is configured once on the server or API in the gateway's `auth` block, then applied to every request the gateway sends on behalf of agents.

## API Keys

An API key is a static credential that an Agent Gateway instance adds to every request it sends to an MCP server or API. It is set once on the server or API, and the agent never sends or receives it.

The server's `auth` sets the type, and `value` holds the key itself:

```json
{
  "type": "api_key",
  "value": "example-orders-key"
}
```

| Type | What the Server Receives |
| --- | --- |
| `api_key` | `X-API-Key: <key>` |
| `bearer_token` | `Authorization: Bearer <token>` |
| `basic` | `Authorization: Basic <base64 of user:password>`, from a `value` of `user:password` |
| `token` | `Authorization: token <token>` |
| `authorization` | `Authorization: <value>`, exactly as stored |

`header` sends the key in a header of another name in place of `Authorization` or `X-API-Key`. An [API added as tools](/docs/agent-gateway/targets/tools#apis) receives an `api_key` as both `X-API-Key: <key>` and `Authorization: ApiKey <key>`.

## AWS Signature Version 4

For an MCP server on AWS, such as one hosted on Amazon Bedrock AgentCore, an Agent Gateway instance signs each request with [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html). Signing applies to MCP servers, not to [APIs added as tools](/docs/agent-gateway/targets/tools#apis).

The server's `auth` names the region, and optionally the service and credentials:

```json
{
  "type": "aws_sigv4",
  "region": "us-east-1",
  "access_key_id": "AKIAIOSFODNN7EXAMPLE",
  "secret_access_key": "example-secret-access-key"
}
```

- `region` is the AWS region to sign for.
- `service` is the service to sign for, `bedrock-agentcore` unless set.
- `access_key_id` and `secret_access_key`, with an optional `session_token`, are AWS keys. `role_name` is the ARN of a role for the gateway to assume instead.

## OAuth Client Credentials

With OAuth client credentials, an Agent Gateway instance authenticates to an MCP server or API as itself. It gets an access token from the server's OAuth provider with the `client_credentials` grant, and sends it as `Authorization: Bearer <token>` on every request. Every agent reaches the server under that one identity.

The server's `auth` names the provider's token endpoint and the gateway's client:

```json
{
  "type": "oauth_client_credentials",
  "token_url": "https://auth.example.com/oauth/token",
  "client_id": "example-client",
  "client_secret": "example-client-secret",
  "scopes": ["orders.read"],
  "audience": "orders-api"
}
```

- `token_url` is the provider's token endpoint.
- `client_id` and `client_secret` identify the gateway. `credentials_in` sends them in the token request's body (`body`, the default) or as HTTP Basic authentication (`basic`).
- `scopes`, `audience`, and `resource` are optional, and go in the token request.

### Token Lifetime

The gateway keeps the token and gets a new one a minute before it expires. A token without an expiry is kept for 5 minutes. When the server answers `401`, the gateway gets a new token and retries the request once.

## Token Passthrough

With token passthrough, an Agent Gateway instance forwards the agent's `Authorization` header to an MCP server unchanged, and the server authenticates the end user itself. A passthrough server has an `auth` of `{"type": "passthrough"}`. The gateway does not inspect the token, and the server decides whether to accept it. When the server refuses the token, the agent gets an error result, `Error: upstream authentication required (HTTP 401)`, and `tools/list` leaves out the server's tools.

The agent names the passthrough servers in the `x-mcp-servers` header. The gateway does not authenticate a request whose servers are all passthrough servers, and leaves it out of spend and rate limits.

### Per-Request Headers

A request can carry a header for one server in `x-mcp-{server}-{header}`. The gateway sends it to that server as `{header}`, with the value as given. With a key, the agent authenticates to the gateway in `Authorization` and sends the server's token alongside:

```text
Authorization: Bearer <key>
x-mcp-github-authorization: Bearer <GitHub token>
```

The server `github` receives `Authorization: Bearer <GitHub token>`. A server can also take named headers from the agent's request as they are, in its `forwarded_headers`.

## Static Headers

Static headers go to the server on every request, alongside the key. A static header replaces any header of the same name from another source.

## Per-User Keys

A server can take one key per user Coming soon instead of one key for everyone. Each user stores a key once, and the gateway sends it on that user's requests in the server's key format, such as `Authorization: Bearer <key>`.

## Credential Storage

The gateway encrypts every credential it stores, including OAuth client secrets and users' tokens. No response returns them, including to the account that stored them, and a server shows only its `auth.type`.

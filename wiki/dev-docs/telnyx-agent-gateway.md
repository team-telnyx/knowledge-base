---
title: Telnyx Agent Gateway
summary: The Agent Gateway is the single instance through which AI agents reach models,
  tools, and other agents. It operates on the data plane (inline between agents and
  targets on the user's network) and the control plane (at api.telnyx.com for authorization,
  policy, traffic control, and observability).
sources:
- url: https://developers.telnyx.com/docs/agent-gateway
updated_at: 2026-12-15T16:32:32Z
---

# Telnyx Agent Gateway

The Agent Gateway is the single instance through which AI agents reach models, tools, and other agents. It operates on the data plane (inline between agents and targets on the user's network) and the control plane (at api.telnyx.com for authorization, policy, traffic control, and observability).

## Overview

The Agent Gateway is the single instance through which AI agents reach models, tools, and other agents. It operates on two planes:

**Data plane:** The instance sits inline between agents and their targets, on the user's Network. It authenticates to each target and authenticates every request an agent sends to its `gateway_url`.

**Control plane:** At `api.telnyx.com`, the user configures each agent's authorization and policy, controls its traffic, and audits its requests. Items marked "Coming soon" arrive in later releases.

## Targets

Agents reach three categories of targets through one Gateway instance:

| Target | What It Does | Availability |
| --- | --- | --- |
| Models | One OpenAI-compatible endpoint for every model an agent uses. | Available |
| Tools | Tools from MCP servers and REST APIs, served through one MCP endpoint with tool search. | Available |
| Agents | Requests to other agents over A2A. | Coming soon |

## Virtual Private Cloud

The Gateway runs on the user's Network via these components:

| Component | Where It Runs | Availability |
| --- | --- | --- |
| WireGuard peers | Hosts at the user's site that run targets and join the Network. | Available |
| Subnet routers | WireGuard peers that route target subnets. | Available |
| Tunnel hosts | Hosts running a Tunnel to Telnyx. | Available |
| DNS | The user's own DNS answering target hostnames; the Network forwards the zone to it. | Available |

## Outbound Authentication

Each MCP server and API holds its authentication method and credentials in its `auth` configuration. The Gateway supports:

| Method | How It Works | Availability |
| --- | --- | --- |
| API keys | Sends a static API key, bearer token, or password with every request. | Available |
| OAuth client credentials | Trades client ID/secret for a short-lived access token, renewed before expiry. | Available |
| OAuth authorization code | User authorizes once; gateway sends that user's token. | Coming soon |
| OAuth token exchange | Gateway exchanges the agent's token for a server-issued one on the user's behalf. | Coming soon |
| Token passthrough | Forwards the agent's own token unchanged. | Available |
| AWS Signature Version 4 | Signs AWS requests with stored AWS keys or an assumed role. | Available |

## Inbound Authentication

| Method | How It Works | Availability |
| --- | --- | --- |
| Keys | Gateway issues a key to each agent or team; presented on every request. | Available |
| Identity provider tokens | Agent authenticates via OIDC (e.g., Okta, Entra ID); gateway issues no keys. | Coming soon |

## Authorization and Policy

| Control | How It Works | Availability |
| --- | --- | --- |
| Allow lists | Each key or team names permitted models; others are refused. | Available |
| Tool permissions | Each key or team names permitted MCP servers, tools, and agents. | Available |
| Guardrails | Pre/post-request checks (e.g., masking personal data, blocking keywords). | Available |
| Policies | Named guardrail sets building on a base; apply globally, to models, or by name. | Available |

## Traffic Control

| Control | How It Works | Availability |
| --- | --- | --- |
| Budgets and rate limits | USD spend cap plus per-minute request/token limits per key/team. | Available |
| Routing and fallbacks | Retries, timeouts, and fallbacks to another model on failure. | Available |
| Caching | Repeated requests answered from cache. | Coming soon |

## Audit and Observability

| Record | What It Holds | Availability |
| --- | --- | --- |
| Spend logs | Every request with key, team, model, tokens, cost, status, and duration. | Available |
| Traces and metrics | OpenTelemetry traces and error/latency metrics per key, team, model. | Coming soon |
| Log export | Request logs to OpenTelemetry collectors, Langfuse, Datadog, or S3. | Coming soon |
| Audit logs | Who created, changed, or deleted a key, team, or model, and when. | Coming soon |

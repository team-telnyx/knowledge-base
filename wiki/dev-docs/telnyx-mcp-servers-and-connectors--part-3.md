---
title: Telnyx MCP Servers and Connectors
summary: Telnyx offers several Model Context Protocol (MCP) servers and connectors
  that let AI assistants interact with Telnyx's telephony, messaging, and AI assistant
  APIs. This page covers the AI Connector (anonymous API-reference search plus account
  tools over OAuth), the Remote and Local MCP servers (API-key authenticated actions
  via streamable HTTP), and how to add MCP servers to a Telnyx AI assistant through
  the Mission Control Portal.
sources:
- url: https://developers.telnyx.com/docs/development/mcp/ai-connector
- url: https://developers.telnyx.com/docs/development/mcp/assistant-mcp-servers
- url: https://developers.telnyx.com/docs/development/mcp/local-mcp
- url: https://developers.telnyx.com/docs/development/mcp/remote-mcp
updated_at: 2026-12-15T16:42:06Z
---

# Telnyx MCP Servers and Connectors

*Part 3 of 3 — see also: [Part 1](telnyx-mcp-servers-and-connectors--part-1.md), [Part 2](telnyx-mcp-servers-and-connectors--part-2.md)*

Telnyx offers several Model Context Protocol (MCP) servers and connectors that let AI assistants interact with Telnyx's telephony, messaging, and AI assistant APIs. This page covers the AI Connector (anonymous API-reference search plus account tools over OAuth), the Remote and Local MCP servers (API-key authenticated actions via streamable HTTP), and how to add MCP servers to a Telnyx AI assistant through the Mission Control Portal.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The server is configured but the assistant cannot use it | Confirm it is attached under the individual assistant's **Integrations → MCP Servers** section, then save the assistant. |
| The play-button connection test fails | Check the endpoint, HTTP/SSE transport, credential reference, and whether the MCP server is reachable. |
| The tool list is empty or incomplete | Check the tools exposed by the server, the credential's permissions, and allowed-tool selections. |
| A tool returns an authentication error | Confirm the selected secret contains the credential required by this MCP server. A demonstration value is not a valid API key. |
| The assistant does not call the tool | Confirm the tool is allowed and make the instructions explicit about when to use it. Supply any required information. |
| The assistant claims success without a result | Inspect the tool response and target system. Instruct the assistant to report success only after the operation succeeds. |

## Support

- Support: [support.telnyx.com](https://support.telnyx.com)
- Security reports: security@telnyx.com

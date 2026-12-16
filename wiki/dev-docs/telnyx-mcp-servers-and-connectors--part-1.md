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

*Part 1 of 3 — see also: [Part 2](telnyx-mcp-servers-and-connectors--part-2.md), [Part 3](telnyx-mcp-servers-and-connectors--part-3.md)*

Telnyx offers several Model Context Protocol (MCP) servers and connectors that let AI assistants interact with Telnyx's telephony, messaging, and AI assistant APIs. This page covers the AI Connector (anonymous API-reference search plus account tools over OAuth), the Remote and Local MCP servers (API-key authenticated actions via streamable HTTP), and how to add MCP servers to a Telnyx AI assistant through the Mission Control Portal.

## MCP endpoints at a glance

Telnyx exposes several MCP endpoints. Pick the one that matches your need:

| Endpoint | Name | Transport | Authentication | Best for |
|---|---|---|---|---|
| `https://api.telnyx.com/v2/ai/mcp` | AI Connector | Streamable HTTP | OAuth (per-user, short-lived) | Anonymous API-reference search; account tools after sign-in |
| `https://api.telnyx.com/v2/mcp` | Remote MCP Server | Streamable HTTP | Bearer API key | Running Telnyx API actions from any MCP client |
| `https://developers.telnyx.com/mcp` | Documentation Search Server | Streamable HTTP | None (read-only) | Searching the Telnyx developer documentation |
| Local `uvx` package | Local MCP Server | STDIO | API key env var | Claude Desktop, Cursor, Windsurf — runs locally |

## AI Connector

The AI Connector (`https://api.telnyx.com/v2/ai/mcp`) is a remote MCP server for AI providers and assistants that supports remote MCP servers.

- **Without signing in**, the assistant can search the public Telnyx API reference (1,336 documented operations) and help write code.
- **After you sign in** with your Telnyx account, it can build, test and publish Voice AI assistants, place and end AI calls, route numbers, send messages, set up conversation insights, and add content to knowledge bases. It can also read your conversations, numbers, apps, calls, recordings, and balance.

Calls, messages, and assistant chat use your Telnyx account and are billed at your normal rates.

### Add the connector

Add it as a custom or remote MCP connector in your AI assistant's settings using:

```
https://api.telnyx.com/v2/ai/mcp
```

- Transport: Streamable HTTP
- Authentication: OAuth. Leave client ID and secret fields empty; Telnyx registers the client automatically.
- Sign-in: documentation tools work right away. When you first request account data, your assistant asks you to sign in with Telnyx, then retries your request.
- Scopes requested: `voice.read`, `voice.write`, `ai.read`, `ai.write`, `numbers.read`, `numbers.write`, `billing.read`, `messaging.read`, `messaging.write`. Reconnect if you connected before these were added.

For assistants configured from a file or command line, add a remote MCP server named `telnyx` with the same URL, then run that tool's login/authenticate command when you want account tools.

### What you can ask

Searching the API reference needs no sign-in; everything else does. Examples:

- "Which Telnyx endpoint sends an SMS, and what does it take?"
- "List the voices and models I can use for an assistant."
- "Create a dental receptionist assistant, chat with it once, then publish it."
- "Roll my reception assistant back to its previous version."
- "Route my number +1 555 010 0000 to that assistant."
- "Call +1 555 010 0001 with my reception assistant, then hang up after a minute."
- "Show my latest conversations and the summary of the most recent call."
- "Send a test SMS from my number to my own phone and check whether it was delivered."
- "How much credit do I have left?"

### Tools

There are 48 tools. There is no general-purpose "call any endpoint" tool, and documenting an endpoint never makes it executable here. Each account tool calls one fixed Telnyx endpoint with only the inputs it names. Writes change your account; deletes, hang-ups, and routing changes are destructive.

**API reference (no sign-in):** `list_api_endpoints` (search the reference), `get_api_endpoint_schema` (full schema and the tool that can run it here, if any).

**Voice AI assistants:** `list_assistants`, `get_assistant`, `list_assistant_versions`, `get_assistant_version`, `create_assistant`, `update_assistant`, `clone_assistant`, `delete_assistant`, `promote_assistant_version`, `list_voices`, `list_models`, `create_chat_conversation`, `chat_with_assistant`.

**Assistant tests:** `list_assistant_tests`, `list_assistant_test_runs`, `create_assistant_test`, `delete_assistant_test` (running tests is not available through the connector).

**Conversations and insights:** `list_conversations`, `get_conversation`, `get_conversation_timeline`, `get_conversation_insights`, `list_insight_templates`, `create_insight_template`, `update_insight_template`, `assign_insight_template`.

**Calls:** `start_ai_call`, `get_call_status`, `list_call_events`, `hangup_call`, `search_recordings`.

**Numbers and apps:** `list_phone_numbers`, `assign_phone_number`, `list_call_control_apps`, `list_texml_apps`.

**Messaging:** `send_message`, `get_message`, `list_messaging_profiles`, `get_messaging_number`, `assign_messaging_profile`.

**Assistant resources and knowledge:** `list_agent_tools`, `list_mcp_servers`, `list_integrations`, `list_knowledge_bases`, `add_url_to_knowledge_base`, `embed_knowledge_base`.

**Account:** `get_account_balance` (balance, pending charges, credit limit, available credit).

### Authentication and privacy

- Documentation is anonymous. Searching the API reference and reading schemas use no account and touch no account data.
- Account access is per-user and short-lived. Signing in authorizes the connector for your account only. Each request uses a Telnyx credential that expires within minutes and is never stored; the connector keeps no long-lived end-user credential.
- Writes are one request each and never retried. If a write times out or fails upstream, the assistant is told to check current state rather than repeat it.
- Results are allowlisted: each tool returns only named fields; anything else is dropped.
- **Withheld from every result:** conversation message text and full transcripts (only generated summaries/insights returned), stored message text, recording audio, recording and media links, tool arguments, webhook/callback URLs, credential and API key references, port-out PINs, and payment/billing details. Secret-looking values are masked.
- Data handling: the connector calls Telnyx's own first-party API. No conversation data is collected by the connector. Logs contain only a request id, a route template, and a status class — no request bodies, headers, credentials, or account identifiers.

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

*Part 2 of 3 — see also: [Part 1](telnyx-mcp-servers-and-connectors--part-1.md), [Part 3](telnyx-mcp-servers-and-connectors--part-3.md)*

Telnyx offers several Model Context Protocol (MCP) servers and connectors that let AI assistants interact with Telnyx's telephony, messaging, and AI assistant APIs. This page covers the AI Connector (anonymous API-reference search plus account tools over OAuth), the Remote and Local MCP servers (API-key authenticated actions via streamable HTTP), and how to add MCP servers to a Telnyx AI assistant through the Mission Control Portal.

## Remote and Local MCP servers

### Remote MCP Server (`https://api.telnyx.com/v2/mcp`)

The canonical Telnyx API MCP endpoint is `https://api.telnyx.com/v2/mcp`. Use it for MCP clients or scanners that need Telnyx API actions. It uses streamable HTTP and Bearer authentication with `Authorization: Bearer <TELNYX_API_KEY>`.

- The [API action server card](https://telnyx.com/.well-known/mcp/server-card.json) describes this endpoint. Inspect the endpoint schema and obtain authorization before invoking billable or state-changing actions.
- For documentation search and retrieval, use `https://developers.telnyx.com/mcp` instead (read-only; its [documentation server card](https://developers.telnyx.com/.well-known/mcp/server-card.json) describes a separate service). Documentation retrieval does not execute Telnyx API actions.

**Quickstart with Claude Desktop** (requires a Claude plan with Custom Connectors): go to **Claude > Settings > Connectors**, add a custom connector for the MCP server, then grant access in the Telnyx Portal.

![Claude Desktop custom connector setup](/assets/images/claude-desktop-custom-connector.png)

![Claude Desktop portal grant](/assets/images/claude-desktop-portal-grant.png)

### Local MCP Server

The official Telnyx Local MCP Server runs locally for clients like Claude Desktop, Cursor, Windsurf, and OpenAI Agents, using `TELNYX_API_KEY` to authenticate.

**Quickstart with Claude Desktop:** generate or copy an API key in the [Telnyx Mission Control Portal](https://portal.telnyx.com/#/app/apikeys), install `uv` (`curl -LsSf https://astral.sh/uv/install.sh | sh` or `brew install uv`), then edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "Telnyx": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/team-telnyx/telnyx-mcp-server.git", "telnyx-mcp-server"],
      "env": {
        "TELNYX_API_KEY": "<insert-your-api-key-here>"
      }
    }
  }
}
```

On Windows, enable "Developer Mode" in Claude Desktop (Help > Enable Developer Mode). To run a cloned copy, point `--from` at the local folder path instead.

**Available tools** (grouped): Assistant management (create, list, get, update, delete assistants and TEXML configs); Call Control (outbound calls, hang up, transfer, play audio, DTMF, text-to-speech); Messaging (SMS/MMS send and details); WhatsApp (template and free-form messages, WABAs, templates, profiles); Phone Numbers (list, buy, update, search); Voice Connections (list and update); Cloud Storage (buckets and objects); Embeddings (scrape URLs, embed files); Secrets Manager (list, create, delete integration secrets).

Example asks: "Create an AI agent that can handle customer service for an e-commerce business"; "Send a text message to +5555551234 saying 'Your appointment is confirmed for tomorrow at 3pm'"; "Make a call to +5555551234 and transfer them to my support team"; "Find me a phone number in Chicago with area code 312"; "Upload /Volumes/Drive/contract.pdf to the 'legal-docs' bucket in Telnyx Cloud Storage"; "Embed the knowledge base at https://example.com/docs"; "Create an integration secret named openai-token with my OpenAI key XYZ".

## Adding an MCP server to a Telnyx AI assistant

Connect an MCP server to a Telnyx AI assistant via the Mission Control Portal so the assistant can use external tools during a conversation. Use a test assistant for your first integration, especially when tools can create, update, or delete records.

### Before you begin

You need: a Telnyx account with Portal access; an existing AI assistant (create one via the [Voice Assistant Quickstart](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant)); your MCP server's endpoint, transport, and auth requirements; and permission to access the tools/data the server exposes.

### 1. Store your API key as a secret reference

Skip if your server needs no API key. In **Integration Secrets**, select **Create New Integration Secret** and enter an Identifier (e.g., `my-assistant-mcp-api-key`) and Secret Value (the provider's key). The identifier is a reference, not the credential. You cannot retrieve a secret's value after storing it — keep the original in your approved secret manager and never put raw keys in assistant instructions or screenshots.

![Create an Integration Secret](/assets/images/assistant-mcp-guide/01-create-secret.png)

### 2–5. Configure, select, and save the server

Open **AI Assistants → Tools → MCP Servers** and select **Create MCP Server**. Enter a Name, Type (**HTTP** or **SSE** matching the provider), the MCP endpoint URL (not the provider's dashboard), and an optional Tool timeout (ms). For authenticated servers whose endpoint URL itself embeds a credential, use **+ Append integration secret** beneath the URL field.

![Configure the MCP server connection](/assets/images/assistant-mcp-guide/04-configure-server.png)

For an authenticated server, open the **API Key** selector, search for the identifier from step 1, and select it. For the public documentation endpoint (`https://developers.telnyx.com/mcp`), authentication is unnecessary and this field may stay empty.

![Allowed tools with only search_telnyx selected](/assets/images/assistant-mcp-guide/06-allowed-tools.png)

Once tools load, select only the tools this assistant needs (prefer a read-only tool first), then **Save**.

### 6. Attach the server to an assistant

Open the assistant in the editor, go to **Integrations**, scroll to **MCP Servers**, select **Add MCP server**, choose your configured server, and review its Allowed tools. Note: configuring a server at the account level does not auto-attach it to an assistant.

![Attach the MCP server under Integrations](/assets/images/assistant-mcp-guide/08-attach-server.png)

### 7. Explain when to use the tool, then save

In the assistant's **Agent** section, update **Instructions** to say when the assistant should call the tool, how to use the result, and what to do on failure. Use the actual tool names exposed by your server; for data-changing tools, require confirmation. Save and reopen to confirm settings remain.

![Instructions entered in the assistant editor](/assets/images/assistant-mcp-guide/09-instructions.png)

### 8. Test the connection

Click the **play** button next to the server entry in **Integrations → MCP Servers**. A successful test shows **MCP server connected successfully** and lists discovered tools. Connection/test discovery is not the same as executing a tool — a success doesn't prove the assistant can complete a task or that the credential has every permission needed.

### 9. Test the assistant's use of the tool

Open **Test assistant** (Inbound or Outbound call) and ask something that should trigger the tool. Confirm the assistant actually invokes it, review Conversation History, compare the answer with tool results, and check errors are reported honestly.

### Store tool results as dynamic variables

To reuse a result field (e.g., a customer email from a lookup) in the conversation, add a **Dynamic variable assignment** under the server's settings (`store_fields_as_variables` in the API). Each assignment names the tool, the variable, and a JSON path, e.g., `lookup_customer`, `customer_email`, `customer.email`. See [Set variables from MCP tool results](https://developers.telnyx.com/docs/inference/ai-assistants/dynamic-variables).

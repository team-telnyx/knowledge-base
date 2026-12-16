---
title: Telnyx ACP Agent Tools
summary: Declarative tools that can be added to a Telnyx ACP agent via the CLI, including
  Web Search, Browser, MCP Servers, Agent Gateway, and upcoming Sandbox and File System
  tools, with support for approvals, limits, and configuration in agent.json.
sources:
- url: https://developers.telnyx.com/docs/agents/tools
- url: https://developers.telnyx.com/docs/agents/tools/agent-browser
- url: https://developers.telnyx.com/docs/agents/tools/agent-gateway
- url: https://developers.telnyx.com/docs/agents/tools/agent-sandbox
- url: https://developers.telnyx.com/docs/agents/tools/file-system
- url: https://developers.telnyx.com/docs/agents/tools/mcp-servers
- url: https://developers.telnyx.com/docs/agents/tools/web-search
updated_at: 2026-12-15T16:38:17Z
---

# Telnyx ACP Agent Tools

Declarative tools that can be added to a Telnyx ACP agent via the CLI, including Web Search, Browser, MCP Servers, Agent Gateway, and upcoming Sandbox and File System tools, with support for approvals, limits, and configuration in agent.json.

## Available Tools

Telnyx ACP agents support declarative tools added with `telnyx-acp add tool`, written to `agent.json`, and managed by the platform for invocation, credentials, and results.

- **Web Search**: Search the live web, read a page, or research a question across sources. No key required.
- **Browser**: A real browser the agent drives: open a page, read it, click, fill a form, submit.
- **MCP Servers**: Connect to any remote [Model Context Protocol](https://modelcontextprotocol.io) server by URL.
- **Gateway**: Governed connectivity to models, APIs and MCP servers, with authentication, access control and policy.

Sandbox and File System tools are coming soon.

## Adding and Listing Tools

```bash
telnyx-acp add tool web_search
telnyx-acp add tool browser
telnyx-acp add tool mcp --url https://mcp.deepwiki.com/mcp
telnyx-acp add tool agent_gateway --id <instance id>
telnyx-acp tools
```

`telnyx-acp tools` lists the names the model sees. A call whose execution fails returns to the model as text it can act on; arguments that fail the tool's schema still fail the run. The list can live in its own file: `telnyx-acp tools --file tools.json` moves it out of `agent.json`.

## Web Search

Includes `web_search`, `fetch_page`, and `research` (with `--research`). Results are trimmed to 12,000 characters with `truncated: true` when exceeded. `--domains` limits results to bare hostnames (up to fifty), and `--freshness` filters to recent pages. Calls use the account's credential, so no key is needed.

## Browser

Provides seven tools: `browser_open`, `browser_click`, `browser_fill`, `browser_select`, `browser_press`, `browser_scroll`, and `browser_screenshot`. A page tree is capped at 20,000 characters and 300 refs to avoid flooding context. Sessions are isolated per run, with `lifetimeS` (60-1800, default 900) and `idleTimeoutS` (30 up to lifetime, default 300) controls.

## MCP Servers

Connects to remote MCP servers by URL. The model sees tools as `<name>__<tool>`. Credentials are stored as secrets. Supports `--url`, `--name`, `--secret`, `--header`, and `--allow` flags. Servers are refreshed with `telnyx-acp tools --refresh` and removed with `telnyx-acp remove tool <name>`.

## Agent Gateway

References a managed [Agent Gateway](/docs/agent-gateway) instance. Model requests go to the instance's endpoints, and the agent runs its model and tools through the instance. Authentication uses a gateway key stored as `AGENT_GATEWAY_KEY`. The agent joins the instance's Network via `deploy`. `dev` runs locally and lacks the gateway's tools.

## Approvals

Mark a tool `ask` to require human approval before execution: `telnyx-acp set approvals.fetch_page ask`. Approvals work in both `dev` and deployed agents. Use `telnyx-acp rpc` to `approve` or `deny` within a 15-minute TTL. An expired approval returns `HARNESS_APPROVAL_EXPIRED`. Use `telnyx-acp unset approvals.<tool>` to remove an approval entry. `deploy` warns when `agent.json` has an `ask` entry.

## Limits

`telnyx-acp set limits.steps <N>` caps model steps per run (default 8). `limits.browserActions` caps browser actions per run (default 40). Under voice calls, `ask` tools are excluded. See [Limits, Approvals, Tools](/docs/agents/reference/agent-json#limits-approvals-tools) for `agent.json` fields.

## On the Roadmap

- **Sandbox**: Sandboxed code execution for data analysis and computation.
- **File System**: View, create and edit files on a CloudFS mount.

Both are coming soon and not yet available.

## Removal

Use `telnyx-acp remove tool <name>` to remove tools. MCP servers are removed by name; gateways by instance id; web_search and browser by their tool name.

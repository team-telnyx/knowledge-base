---
title: agent.json Reference
summary: The `agent.json` file is the declarative configuration for a Telnyx Agent
  built with the `telnyx-acp` CLI. It defines the agent's identity, model, communication
  channels (phone, email, web), voice settings, memory, tool set, secrets, and limits.
  Each field has conventions enforced by `validate`, and `deploy` writes runtime state
  under the `deployed` key. See the source for full examples and default values.
sources:
- url: https://developers.telnyx.com/docs/agents/reference/agent-json
updated_at: 2026-12-15T16:38:09Z
---

# agent.json Reference

*Part 2 of 2 — see also: [Part 1](agent-json-reference--part-1.md)*

The `agent.json` file is the declarative configuration for a Telnyx Agent built with the `telnyx-acp` CLI. It defines the agent's identity, model, communication channels (phone, email, web), voice settings, memory, tool set, secrets, and limits. Each field has conventions enforced by `validate`, and `deploy` writes runtime state under the `deployed` key. See the source for full examples and default values.

## Memory

| Field | Meaning |
|---|---|
| `memory.type` | `agent_memory`. |
| `memory.namespace` | The Agent Memory namespace. `default` exists in every organization; others are created via the [namespaces API](https://developers.telnyx.com/docs/agent-memory/isolation). |
| `memory.profile` | The profile template. `{{conversation}}` is replaced by the conversation's key: the caller's number on a call or text, the sender's address on email, and the conversation's own name otherwise (`alice` for `invoke --conversation alice`, the `session-…` id of a `chat`, the `web-…` id of a browser visitor), unless `rpc … receive` gave the conversation a `from`, which then stays its key. A fixed string makes every conversation share one profile. |

`set memory '{ … }'` writes the block; `set memory.namespace <name>` changes one field; `unset memory` removes it. Without the block, nothing is read or written. See [Memory](https://developers.telnyx.com/docs/agents/memory) for behavior.

## Limits, Approvals, Tools

### Limits

| Field | Meaning |
|---|---|
| `limits.steps` | How many model steps one run may take; default 8. `set limits.steps <n>` changes it. |
| `limits.browserActions` | How many browser actions one run may take; default 40. `set limits.browserActions <n>` changes it. |

### Approvals

`approvals` keys are tool names as the model sees them (e.g. `fetch_page`, `deepwiki__read_wiki_structure`).

- `ask`: pauses the run until `telnyx-acp rpc … approve <id>` or `deny <id>` decides. On a call, an `ask` tool is left out (a call cannot wait).
- `allow` (default for unnamed tools): runs without asking.
- `deny`: hides the tool from the model.

Under `dev` and on deployed agents alike, an `ask` tool pauses the run. Decide a paused deployed run with `rpc` `approve`/`deny` within 15 minutes (expiry is enforced lazily; a mutating `approve` past expiry fails with `HARNESS_APPROVAL_EXPIRED`). `deploy` warns when `agent.json` has an `ask` entry. Today, approvals and decisions are reachable by anyone who holds the conversation URL unless a host `authorize` restricts callers. `set approvals.<tool> ask` writes an entry; `unset approvals.<tool>` removes it. `telnyx-acp tools` lists the names.

### Tools

`tools` holds one entry per `add tool`, or a path to a JSON file (e.g. `"tools": "tools.json"`, relative and inside the project, ending in `.json`). `telnyx-acp tools --file tools.json` moves the list out; `--inline` moves it back. Every verb reads and writes it where it lives.

The managed loop builds Web Search and MCP tools from these entries and offers them to the model beside any tool set a host supplies. With a gateway entry, the deployed agent sends its model requests and the instance's tools through the [Agent Gateway](https://developers.telnyx.com/docs/agents/tools/agent-gateway). `remove tool <key>` removes one by its key: the type for `web_search`, the name for `mcp`, the id for `agent_gateway`. A key listed twice fails `validate`.

### Tool Entries

**Web Search** — `{ "type": "web_search" }`

- `contents` (default `true`; `false` leaves out `fetch_page`)
- `research` (default `false`; `true` adds `research`)
- `domains` (up to 50 bare hostnames, lowercased)
- `freshness` (`day`, `week`, `month`, `year`)

**Browser** — `{ "type": "browser" }`

- `lifetimeS` (60–1800, default 900)
- `idleTimeoutS` (30 up to lifetime, default 300)

The seven browser tools are: `browser_open`, `browser_click`, `browser_fill`, `browser_select`, `browser_press`, `browser_scroll`, `browser_screenshot`. See [Browser](https://developers.telnyx.com/docs/agents/tools/agent-browser). No domain list — the agent may open any site.

**MCP** — `{ "type": "mcp" }`

- `name` (lowercase letters, digits, underscores, up to 32, starting with a letter; the tools' prefix)
- `url` (the Streamable HTTP endpoint, `http` or `https`)
- `secret` (a secret name, sent as a bearer token)
- `header` (the header the secret goes in instead)
- `allow` (the server's tool names to keep)
- `tools` (the server's list: `{ name, description?, inputSchema }` as `add tool mcp` wrote it; `tools --refresh` rewrites it)

A `secret` the project does not declare is a `validate` problem with the `add secret` fix.

**Agent Gateway** — `{ "type": "agent_gateway" }`

- `id` (the instance id)
- `secret` (the secret holding the gateway key; default `AGENT_GATEWAY_KEY`)

One per agent. Undeclared secrets cause a `validate` problem.

### Tool Call Behavior

A tool call whose execution fails answers the model with text (`{ "error": "<tool> failed: …" }`) and the run continues. Arguments failing the tool's schema still fail the run. An MCP server's own error result is passed through as text. Each call writes one `{"toolCall":"<tool>", …arguments, "ms":…, "ok":…}` line to the logs, with `error` when `ok` is false.

## Secrets

`secrets` lists names only. `telnyx-acp add secret <NAME>` prompts for the value (hidden; stdin when piped), stores it on the platform, and binds it — values never touch `agent.json` or a command line.

- `TELNYX_PUBLIC_KEY`: the account's webhook public key. A project with a phone number, email inbox, or channel needs it; webhook handlers verify every signature and answer 401 without it. `deploy` asks for it once on a terminal.
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `GROQ_API_KEY`: sent as the caller's key for `openai/*`, `anthropic/*`, `google/*`, `groq/*` models.

## What Deploy Writes

`deployed` is the CLI's record and is not edited by hand. It holds:

- `functionId`, `functionName` (what the platform knows the function as; the verbs address it by this, so renaming the agent does not lose it), `mountUrl`, and `actorType`
- `revision` (the active revision's id) and `revisions` (a note per revision this CLI shipped, keyed by id: the project's git short SHA, or `manual` outside a git repository)
- `phones[]` (per number the artifacts, whether `deploy` created them, and where the number was before)
- `email` (the inbox, its address and domain, the webhook, and whether `deploy` created each)
- `channels[]` (each artifact's previous webhook, so `delete` can restore it)

Full examples and exhaustive default tables are in the [source document](https://developers.telnyx.com/docs/agents/reference/agent-json).

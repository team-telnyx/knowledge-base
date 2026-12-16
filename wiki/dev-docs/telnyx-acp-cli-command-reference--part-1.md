---
title: Telnyx ACP CLI Command Reference
summary: Reference for the telnyx-acp CLI verbs that inspect agent state, send messages,
  manage tools, trace conversations, configure agent.json, and run standalone utilities.
  Covers status, versions, text, tools, traces, unset, and the numbers, models, login,
  validate, and update utilities.
sources:
- url: https://developers.telnyx.com/docs/agents/cli/status
- url: https://developers.telnyx.com/docs/agents/cli/text
- url: https://developers.telnyx.com/docs/agents/cli/tools
- url: https://developers.telnyx.com/docs/agents/cli/traces
- url: https://developers.telnyx.com/docs/agents/cli/unset
- url: https://developers.telnyx.com/docs/agents/cli/utilities
- url: https://developers.telnyx.com/docs/agents/cli/versions
updated_at: 2026-12-15T16:36:55Z
---

# Telnyx ACP CLI Command Reference

*Part 1 of 2 — see also: [Part 2](telnyx-acp-cli-command-reference--part-2.md)*

Reference for the telnyx-acp CLI verbs that inspect agent state, send messages, manage tools, trace conversations, configure agent.json, and run standalone utilities. Covers status, versions, text, tools, traces, unset, and the numbers, models, login, validate, and update utilities.

## Agent State and Deployment

### status

`telnyx-acp status` reports what is deployed and wired:

- The function's state and its active revision.
- The actor type.
- Each phone number and each webhook, whether the webhook still points at the agent, and what the number's texting cannot do (e.g. `domestic texts only: …`).
- The email inbox and the browser page, when set.
- The address.

Without a name, it reports the project's agent. A project that was never deployed or was deleted is reported as not deployed. `telnyx-acp status support-agent` targets a named agent. See Deploy and Operate for example output.

### versions

Every successful `deploy` is an immutable revision of the agent's function. `telnyx-acp versions support-agent` lists each revision with the active one marked, and the project's git short SHA at deploy time (when the project is a git repository). The note is that SHA, `manual` when the project was not in a git repository, `—` for a revision this CLI did not ship, and `(none)` for a ship the platform lists without a revision id. The BUILD and DEPLOY columns carry each revision's status. `agent.json` records the active revision under `deployed`, and status shows which one is serving.

The platform refuses rollback for every agent this CLI deploys, so the way back to an earlier revision is to check out its commit and `deploy` again. One project has one address; see Limitations for details.

## Messaging

### text

`telnyx-acp text support-agent "hi"` sends one SMS to the deployed agent's number from one of the account's own numbers and prints the reply. It reads `agent.json` for the number, and the name is optional inside the project directory: `telnyx-acp text "hi"`.

Both numbers are Telnyx numbers, so the message stays on-net and needs no 10DLC registration. The sender's number is the conversation and its memory profile. It exercises the Messaging webhook and Delivery without a handset.

| Flag | Meaning |
|---|---|
| `--from <number>` | The sender, a number of the account's on a messaging profile other than the agent's. By default, the first active one that qualifies. |
| `--to <number>` | Which of the agent's numbers to text. By default, its first. |

## Tool Management

### tools

`telnyx-acp tools` lists every tool entry of `agent.json` with the names the model sees (which are the names `approvals` and log lines use). Example output:

```text
3 tool entries:
  web_search     Telnyx Web Search
    web_search
    fetch_page
    research
  browser        Telnyx Agent Browser (any site)
    browser_open
    browser_click
    browser_fill
    browser_select
    browser_press
    browser_scroll
    browser_screenshot
  deepwiki       MCP https://mcp.deepwiki.com/mcp
    deepwiki__ask_wiki_question
    deepwiki__read_wiki_contents
    deepwiki__read_wiki_structure
```

`telnyx-acp tools --refresh` asks each MCP server again, reading its secret from `.env`, and rewrites the list where it changed. The next `deploy` ships the new list, and a running `dev` reloads it. A server that cannot be listed stops the verb with the reason, and `agent.json` is untouched.

### In Their Own File

An MCP server's entry carries every tool's schema, so the list can grow past what reads well inside `agent.json`. `--file <path>` moves the list into a JSON file of its own and leaves the reference behind:

```json
"tools": "tools.json"
```

The path is relative to the project, inside it, and ends in `.json`. From then on every verb reads and writes the list there: add tool, `remove tool`, `tools --refresh`, and `set`; `dev` watches the file as it watches `agent.json`. `--inline` moves the list back into `agent.json`.

`validate` flags a file that is missing, not valid JSON, not an array, or outside the project at `tools`:

```text
tools: "tools.json" does not exist — create it holding [] (telnyx-acp add tool … fills it), or point tools at a list
```

Under `--json`, the output is `{ tools: [{ key, type, names, url?, secret? }], refreshed, file? }`, with `file` present when the tools live in their own file. Tools describes each tool type in detail.

## Tracing

### traces

`telnyx-acp traces support-agent` shows what a conversation's runs did, step by step. It runs in the project directory and reads the agent named in `agent.json`.

With a conversation alone, it lists that conversation's newest runs, one line each:

```text
run run-7f3e…  invoke  completed  3.6 s  4,803 tok  1 tool call  2 m 05 s ago
run run-51aa…  sms  completed  1.2 s  1,904 tok  14 m 10 s ago
run run-0c9d…  invoke  failed  412 ms  HARNESS_PROVIDER_ERROR  31 m 40 s ago
```

With a run id too (`telnyx-acp traces support-agent run-1a2b3c`), it shows that run as a waterfall, each step's time from the run's start on the left:

```text
run run-7f3e…  invoke  completed  3.6 s  4,803 tok  1 tool call
├─     +6 ms  model  meta-llama/Llama-3.3-70B-Instruct  step 1  1.3 s  2,333 tok  tool-calls
├─    +1.3 s  tool  web_search                          ok  772 ms  408 B
├─    +2.1 s  model  meta-llama/Llama-3.3-70B-Instruct  step 2  1.5 s  2,470 tok  stop
└─    +3.6 s  deliver  invoke                           ok  0 ms
```

| Flag | Meaning |
|---|---|
| `--limit <n>` | How many of the newest runs to list, 20 by default, at most 50. |
| `--local` | Target the running `dev` instead of the deployed agent. |

`telnyx-acp invoke support-agent --conversation alice --trace "What's the weather in Paris?"` prints the same waterfall under the reply. The `/trace` command inside chat prints it for the last turn. `invoke` and `chat` print the conversation and run they used. A failed run is the one most worth reading: `invoke --trace` puts its trace on stderr ahead of the error. Against an agent deployed before traces existed, `invoke --trace` still prints the reply, with a warning in place of the trace.

### What a Trace Holds

Traces are metadata only — they never hold message text, a tool's arguments or its result, or an error's message. An error is recorded as its type, its code, and its HTTP status, because a provider's error body or a tool's thrown message can carry a secret, such as a URL with a token. So a `browser_fill` value or an MCP server's secret header never reaches a trace. Phone calls are not traced.

Traces are kept in the conversation's own store, next to its messages: the newest 50 runs, at most 200 steps each, the oldest going first. Recording is best effort; a step that cannot be written is dropped with one log line, and the run goes on.

Each span type records:

- **run** — How the run came in (`invoke`, `chat`, `web`, `sms`, `email`, `eval`), its status, the failure code when it failed, its duration, the total tokens and the number of tool calls.
- **model** — The model, the step number, input, output and total tokens, the finish reason, and for a streamed call the time to its first output.
- **tool** — The tool, `ok`, `error` or `denied`, the size in bytes of what it returned, the provider's tool call id, and the harness's step name for it (`tool:web_search:0`).
- **approval** — The tool waiting on the approval, `pending` while it waits, then the decision (`approved` or `denied`) and the time waited. An approval that expires or is canceled closes with the run.
- **deliver** — The channel the reply went out on, whether it was delivered, and the attempt when it took more than one.

Under `--json`, a run's trace is `data.trace`, `{ run, spans }`, each span with `id`, `parent`, `kind`, `name`, `start` (epoch milliseconds), `durationMs`, `status` and `attrs`. The list is `data.runs`. eval reads the same trace for its `tool` and `noTool` checks.

Traces live in the agent and are read through the CLI only; they are not exported to an OpenTelemetry collector or a tracing service yet.

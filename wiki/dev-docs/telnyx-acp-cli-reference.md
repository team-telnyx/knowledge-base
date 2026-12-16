---
title: Telnyx ACP CLI Reference
summary: A comprehensive reference for the Telnyx Agent Control Plane (ACP) CLI, covering
  project lifecycle, resource management, local development, deployment, and operational
  commands for building and managing AI agents.
sources:
- url: https://developers.telnyx.com/docs/agents/cli
- url: https://developers.telnyx.com/docs/agents/cli/add
- url: https://developers.telnyx.com/docs/agents/cli/chat
- url: https://developers.telnyx.com/docs/agents/cli/create
- url: https://developers.telnyx.com/docs/agents/cli/delete
- url: https://developers.telnyx.com/docs/agents/cli/deploy
- url: https://developers.telnyx.com/docs/agents/cli/dev
- url: https://developers.telnyx.com/docs/agents/cli/eval
- url: https://developers.telnyx.com/docs/agents/cli/export
- url: https://developers.telnyx.com/docs/agents/cli/invoke
- url: https://developers.telnyx.com/docs/agents/cli/logs
- url: https://developers.telnyx.com/docs/agents/cli/remove
- url: https://developers.telnyx.com/docs/agents/cli/rollback
- url: https://developers.telnyx.com/docs/agents/cli/rpc
- url: https://developers.telnyx.com/docs/agents/cli/set
updated_at: 2026-12-15T16:38:02Z
---

# Telnyx ACP CLI Reference

A comprehensive reference for the Telnyx Agent Control Plane (ACP) CLI, covering project lifecycle, resource management, local development, deployment, and operational commands for building and managing AI agents.

## Overview
The Telnyx Agent Control Plane CLI (`telnyx-acp`) is a command-line interface for scaffolding, developing, deploying, and operating AI agents on the Telnyx platform. Commands are grouped into lifecycle, resource, observation, and utility categories. Most commands support `--json` for stable, scriptable output. Commands acting on the platform require a session (`login`) or `TELNYX_API_KEY`, while project-level commands must be run in the directory containing `agent.json`.

## Project Lifecycle

### create
Scaffolds a new agent project. Without flags, it opens an interactive wizard. Non-interactive creation requires `--name`. It writes `agent.json`, `instructions.md`, `README.md`, and `AGENTS.md`. The `--kind code` flag scaffolds a TypeScript class instead of `instructions.md`.

```bash
telnyx-acp create --name support-agent --model zai-org/GLM-5.3-Flash
```

### dev
Runs the agent locally. On configuration projects, it runs a managed loop with hot-reloading. On code projects, it spins up a local Docker actor stack. Use `--local` with other commands to target this instance.

```bash
telnyx-acp dev --port 8790
```

### deploy
Generates deployment artifacts (`.telnyx/`), ships the code, sets up channels (phone, email, web), and prints addresses. It requires `TELNYX_PUBLIC_KEY` if using phone, email, or channels. `--dry-run` previews changes without shipping.

```bash
telnyx-acp deploy --dry-run
telnyx-acp deploy
```

### invoke
Sends a single turn to a deployed agent. `--conversation <id>` is required. `--stream` prints assistant messages as they arrive.

```bash
telnyx-acp invoke support-agent --conversation alice "hi"
```

### chat
An interactive terminal conversation with the agent. Keeps the session open until `/exit` or Ctrl-D. `--local` targets the `dev` instance.

```bash
telnyx-acp chat support-agent --conversation alice
```

### eval
Runs saved test cases from the `evals/` directory against the agent and scores replies. Supports LLM judging, regex, and tool-usage checks. `--ci` exits with code 1 on failure.

```bash
telnyx-acp eval --ci --out results.json
```

### export
Converts a configuration-based project to a code-based project by generating `src/agent.ts` and updating `agent.json`. The resulting class can be extended to customize behavior.

```bash
telnyx-acp export support-agent
```

### delete
Removes the agent from the platform, restoring webhooks and releasing resources. `--dry-run` previews the action.

```bash
telnyx-acp delete support-agent --dry-run
```

## Resource Management

### add
Adds resources to the project: phone numbers, email inboxes, web pages, channels, tools, or secrets. Edits `agent.json` immediately; changes apply on next `deploy` or `dev` reload.

```bash
telnyx-acp add phone +15550001234
telnyx-acp add tool web_search
telnyx-acp add secret OPENAI_API_KEY
```

### remove
Removes resources added via `add`. Secrets are deleted from the platform immediately.

```bash
telnyx-acp remove phone +15550001234
telnyx-acp remove tool web_search
```

### set
Changes specific fields in `agent.json` using dotted paths (e.g., `voice.greeting`, `model`). Values are parsed as JSON if possible.

```bash
telnyx-acp set model zai-org/GLM-5.3-Flash
telnyx-acp set voice.greeting "Hello"
```

### unset
Removes a field from `agent.json`, reverting it to the default.

### tools
Lists the tools available to the model. `--refresh` re-fetches tools from MCP servers.

## Observation & Debugging

### status
Shows deployment status, channels, and addresses.

### logs
Reads runtime or invocation logs. `--tail` streams live logs.

```bash
telnyx-acp logs --since 30m --type invocations
```

### traces
Inspects the steps of a specific run, including model calls, tool usage, and timings.

### versions
Lists immutable revisions of the agent.

### rollback
Attempts to point traffic to an earlier revision. Currently refused for agents deployed via this CLI.

## Exit Codes
| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Command executed but failed (platform error, etc.) |
| 2 | Usage error (unknown verb, missing option) |
| 3 | `telnyx-edge` missing or outdated |
| 4 | Not signed in or session expired |
| 5 | Verb reserved for a future stage |

## Reference
For exhaustive details on specific flags and examples, consult the official documentation:
- [CLI Overview](https://developers.telnyx.com/docs/agents/cli)
- [Create](https://developers.telnyx.com/docs/agents/cli/create)
- [Deploy](https://developers.telnyx.com/docs/agents/cli/deploy)
- [Add Resources](https://developers.telnyx.com/docs/agents/cli/add)

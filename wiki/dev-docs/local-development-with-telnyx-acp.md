---
title: Local Development with Telnyx ACP
summary: A guide to using the `telnyx-acp dev` command for local agent development,
  including what runs locally, how to interact with agents, and secret management.
sources:
- url: https://developers.telnyx.com/docs/agents/local-development
updated_at: 2026-12-15T16:37:28Z
---

# Local Development with Telnyx ACP

A guide to using the `telnyx-acp dev` command for local agent development, including what runs locally, how to interact with agents, and secret management.

## Overview

Local development allows you to run and test Telnyx agents without deploying them. The outbound calls are made by the model, the tools defined in `agent.json`, and Telnyx recognition and synthesis when the page's voice button is used.

To start a local development session, run:

```bash
telnyx-acp dev
```

Example output:

```text
✓ support-agent (configuration kind) running on this machine
  http://127.0.0.1:8787/agents/support-agent/<conversation>
  telnyx-acp invoke support-agent --conversation alice --local "hi"
  watching instructions.md and agent.json; Ctrl-C to stop
↻ instructions.md changed; the next reply uses it
```

## What Runs Where

The following table outlines the components that run locally under the `dev` command:

| Component | Location/Behavior |
|---|---|
| The loop (turns, message log, state) | Local, in the CLI's process. State is stored in a temporary directory and removed on stop. |
| The model | An API call to Telnyx inference using the user's own key. |
| Configuration files | `instructions.md`, `agent.json`, and the tools file are local and reloaded on save. `web`, `phone`, and `.env` are read as `dev` starts. |
| Conversations | Local, over loopback using `chat --local`, `invoke --local`, or `rpc --local`. |
| The browser page | Served at `http://127.0.0.1:8787/web` if `web` is set at startup. A `web` added later requires a restart. Includes a mic button if a number or `voice` block is present. |
| Scheduled tasks | Local, in-process, executed when due. |
| Memory | Not called. |
| Calls and texts | Not reachable (no webhook can reach localhost). |
| Secrets | Read from `.env` by `dev`. The platform's `add secret` is not used. |
| Logs | Output to the `dev` terminal. The platform's `telnyx-acp logs` is not used. |

## Local vs. Deployed Features

| Feature | Locally | Deployed |
|---|---|---|
| Turns with `chat`, `invoke`, `rpc` (with `--stream`) | Yes | Yes |
| Browser page at `/web` | Yes | Yes |
| Editing instructions/model | Applied on save | Requires `deploy` |
| Memory | No | Yes |
| Calls and texts | No | Yes |
| STT, TTS, `voice` block | Yes (via page mic button) | Yes (on calls) |
| Tools (Web Search, MCP) | Yes (on text turns) | Yes |
| Approvals (`ask`) | Yes | Yes (decide via `rpc` `approve`/`deny` within 15 minutes) |

Local development is primarily for testing instructions, model behavior, and conversation shape. Features requiring a number or profile (like calls, texts, or memory) require a `deploy`.

## Interacting with the Agent

There are two ways to interact with the running agent from a second terminal, both using `--local` to ensure turns go to `dev` instead of the deployed agent.

### Interactive Chat

`chat` is interactive, keeping one conversation open where each line typed is a new turn.

```bash
telnyx-acp chat --local
```

Example session:

```text
✔ chatting with support-agent (conversation session-b969, on this machine)
   /exit or Ctrl-C leaves, /new starts a fresh conversation
› my name is Alex
✔ support-agent is answering 2.0s
support-agent › Hi Alex! How can I help you today?
› what's my name?
✔ support-agent is answering 1.0s
support-agent › Your name is Alex.
› /exit
to continue this conversation:
$ telnyx-acp chat support-agent --conversation session-b969 --local
```

### Single-Turn Invokes

`invoke` handles one turn per command on a named conversation, allowing turns across conversations to interleave.

```bash
telnyx-acp invoke support-agent --conversation alice --local "hi"
telnyx-acp invoke support-agent --conversation bob --local --stream "hi"
```

## Secrets and Configuration

The `dev` command does not read platform secrets. Instead, it reads the project's `.env` file, merged with the shell environment. It reads three types of values from `.env`:

1.  `TELNYX_API_KEY` for the model, or the session key from `telnyx-acp login`, read before every call.
2.  Third-party provider keys under the same names `deploy` uses (e.g., `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `GROQ_API_KEY`).
3.  Secrets named by `mcp` tool entries.

`.env` is read once when `dev` starts, so any edits require a restart. `TELNYX_PUBLIC_KEY` does not apply locally as it is used for webhook verification, which does not happen on localhost.

The login session renews itself automatically. If the access token is expired or about to expire, the next turn renews it from the refresh token. If the platform refuses renewal, the turn fails with an error, and a new `login` in another terminal is picked up by the next turn.

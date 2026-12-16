---
title: Deploy Your First Telnyx Agent
summary: Step-by-step guide to creating, running locally, deploying, and managing
  a Telnyx agent using the telnyx-acp CLI — from project scaffolding through phone
  number wiring and teardown.
sources:
- url: https://developers.telnyx.com/docs/agents/get-started
updated_at: 2026-12-15T16:37:41Z
---

# Deploy Your First Telnyx Agent

Step-by-step guide to creating, running locally, deploying, and managing a Telnyx agent using the telnyx-acp CLI — from project scaffolding through phone number wiring and teardown.

## Prerequisites

- **Node.js 22.13+** and **telnyx-edge 0.5.7+** on your `PATH` (or set `TELNYX_EDGE_BIN`)
- The Telnyx ACP CLI installed and signed in:
  ```bash
  npm install -g @telnyx/acp
  telnyx-acp login
  telnyx-acp models
  ```
  Run `telnyx-acp update` to stay current. In CI, set `TELNYX_API_KEY` instead of OAuth login. See Utilities for update details.

The control plane has no API of its own yet. See Limitations for details.

## Creating an Agent Project

### Wizard (recommended)

`telnyx-acp create` with no flags opens an interactive wizard that asks one question at a time, validates each answer, and shows what it will write before writing. It prompts for:

1. Project name
2. Build method (configuration or code) and language
3. Model (from what the account can use; type to search)
4. Phone number (optional)
5. Email (optional)
6. Channel by artifact ID (optional)
7. Browser page (optional)
8. Call greeting (when a number was added)
9. Memory (enabled by default)
10. Step limit (defaults to 8)

![The wizard's Project prompt with support-agent typed](/assets/images/agents-wizard-01-project.png)

![How would you like to build your agent?](/assets/images/agents-wizard-02-how-to-build.png)

![The Model picker filtered by typing](/assets/images/agents-wizard-03-model.png)

![Add a phone number now? with No selected](/assets/images/agents-wizard-04-phone-later.png)

![Remember people with Agent Memory? with Yes selected](/assets/images/agents-wizard-05-memory.png)

![The summary of files create will write](/assets/images/agents-wizard-07-created.png)

### Flag form

Flags skip the wizard for scripts and second projects:

```bash
telnyx-acp create --name support-agent --model zai-org/GLM-5.3-Flash
cd support-agent
```

A missing or wrong flag produces a one-line error (e.g., `--phone` not in E.164, `--channel` without an ID). The flag form leaves memory off; the wizard turns it on by default.

### Project structure

```text
support-agent/
├── agent.json        # model, memory, limits, approvals, secrets (names only), channels
├── instructions.md   # system prompt
├── AGENTS.md         # notes for coding agents
├── README.md
└── .gitignore
```

`zai-org/GLM-5.3-Flash` is hosted by Telnyx, so no API key is needed. `telnyx-acp models` lists what else the account can use. See Models and Instructions for BYOK and system prompt customization. The `create` command writes a starter system prompt in `instructions.md`.

## Running Locally

```bash
telnyx-acp dev
```

Runs on `http://127.0.0.1:8787/agents/support-agent/<conversation>` and watches `instructions.md` and `agent.json` for changes.

In a second terminal, start a conversation:

```bash
telnyx-acp chat --local
```

For one-off turns (useful for scripts), use `invoke`:

```bash
telnyx-acp invoke support-agent --conversation alice --local "hi"
```

Conversations keep their own context. Use `--stream` to print each assistant message as it arrives. See Local Development for what differs from deployed mode.

## Deploying

```bash
telnyx-acp deploy --dry-run    # shows the plan; writes nothing
telnyx-acp deploy              # asks once, then ships; --yes in scripts
```

The first deploy registers and builds the agent (typically about one minute; deploy waits up to 25s). Every subsequent deploy creates a new revision. The agent comes up at its mount URL:

```
https://<function>.telnyxcompute.com/agents/support-agent/<conversation>
```

The CLI writes `.telnyx/` beside project files (excluded by `.gitignore`). After the first deploy, `agent.json` records the function ID, mount URL, actor type, and active revision under `deployed`.

## Invoking the Deployed Agent

```bash
telnyx-acp chat                                          # conversation with deployed agent
telnyx-acp invoke support-agent --conversation alice "hi"
telnyx-acp invoke support-agent --conversation alice --stream "what can you do?"
```

Monitor with:

```bash
telnyx-acp status
telnyx-acp logs --since 10m
telnyx-acp logs --since 10m --type invocations
telnyx-acp logs --tail
```

## Adding a Phone Number

### Prerequisites

1. A number in the account with voice and messaging enabled. List with `telnyx-acp numbers`; if there is none, buy one at [Mission Control → Numbers → Search & Buy](https://portal.telnyx.com/#/app/numbers/search-numbers).
2. The account's webhook public key from [Mission Control → Account → Keys & Credentials → Public Key](https://portal.telnyx.com/#/api-keys/public-key). Deploy reads it from the account and prompts only when that read fails.

### Wiring

```bash
telnyx-acp add phone +15550001234
telnyx-acp add secret TELNYX_PUBLIC_KEY    # prompts for value; reads stdin when piped
telnyx-acp deploy --dry-run                # checks the number is in the account
telnyx-acp deploy
```

```text
✓ support-agent deployed (revision a1b2c3d4e5f6)
  phone      +15550001234 calls via call_control_application <id>; texts via messaging_profile <id>
  https://support-agent-<function id>.telnyxcompute.com/agents/support-agent/<conversation>
```

Call the number. Test SMS with `telnyx-acp text "hi"`, which sends from one of your account numbers. Both numbers being Telnyx-owned means no 10DLC registration is needed for testing. A text from a personal phone reaches the agent, but a US handset only receives replies once 10DLC-registered, and non-US phones cannot reach a US long code. See Messaging for details.

## Iterating and Redeploying

Edit `instructions.md`, or change one field of `agent.json` with `telnyx-acp set`, then run `telnyx-acp deploy` again. Every deploy is a new revision; `telnyx-acp versions support-agent` lists them, with the git short SHA when the project is a git repository.

## Tearing Down

```bash
telnyx-acp remove phone +15550001234   # next deploy puts the number back
telnyx-acp delete support-agent        # webhooks restored, number released; --yes in scripts
```

`delete` removes the Telnyx resources `deploy` created and restores webhooks of pre-existing ones; local project files stay.

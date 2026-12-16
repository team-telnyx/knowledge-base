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

*Part 1 of 2 — see also: [Part 2](agent-json-reference--part-2.md)*

The `agent.json` file is the declarative configuration for a Telnyx Agent built with the `telnyx-acp` CLI. It defines the agent's identity, model, communication channels (phone, email, web), voice settings, memory, tool set, secrets, and limits. Each field has conventions enforced by `validate`, and `deploy` writes runtime state under the `deployed` key. See the source for full examples and default values.

## Overview

`agent.json` is the single declarative config file for a Telnyx Agent managed by the `telnyx-acp` CLI. The `validate` command reports every problem by naming the offending field and the fix. The CLI generates runtime code from this file (for `configuration` kind agents) or wraps the user's own code (for `code` kind agents). Below is a representative example:

```jsonc
{
  "name": "support-agent",
  "kind": "configuration",
  "model": "meta-llama/Llama-3.3-70B-Instruct",
  "instructions": "instructions.md",
  "channels": [{ "type": "messaging_profile", "id": "<id>" }],
  "phone": ["+15550001234"],
  "email": true,
  "tools": [
    { "type": "web_search", "research": true, "domains": ["acme.example"], "freshness": "week" },
    { "type": "mcp", "name": "deepwiki", "url": "https://mcp.deepwiki.com/mcp", "secret": "DEEPWIKI_TOKEN", "allow": ["read_wiki_structure"] },
    { "type": "browser" },
    { "type": "agent_gateway", "id": "<instance id>" }
  ],
  "memory": { "type": "agent_memory", "namespace": "default", "profile": "{{conversation}}" },
  "limits": { "steps": 8, "browserActions": 40 },
  "approvals": { "fetch_page": "ask" },
  "voice": {
    "greeting": "Hi, this is Acme support. How can I help?",
    "eager": true,
    "bargeIn": true,
    "filler": { "afterMs": 700, "phrases": ["One moment.", "Let me check that for you."], "maxPerCall": 0 },
    "stt": { "eotThreshold": 0.7, "eagerEotThreshold": 0.5, "eotTimeoutMs": 1500 },
    "tts": { "voice": "Telnyx.Ultra.00967b2f-88a6-4a31-8153-110a92134b9f" }
  },
  "web": true,
  "secrets": ["OPENAI_API_KEY", "TELNYX_PUBLIC_KEY"],
  "deployed": { "functionId": "...", "functionName": "...", "mountUrl": "..." }
}
```

## Identity and Model

| Field | Meaning |
|---|---|
| `name` | The function's and project's name. Letters, digits, dashes, 1–64 chars, starting with a letter, not ending with a dash. |
| `kind` | `configuration` (CLI generates runtime from this file) or `code` (user's own class under `entry`). Inferred when absent. |
| `model` | A Telnyx inference model id. `telnyx-acp models` lists available models. Hosted models need no key; `openai/*`, `anthropic/*`, `google/*`, `groq/*` models require a user-provided key in the matching provider secret. `set model <id>` changes it; `set model` alone opens the account's list. |
| `instructions` | The file with the system prompt, inlined at deploy. For configuration-based agents. On a voice call, keep it short and spoken. |
| `entry` | Code-based agents only: the TypeScript file exporting the agent class. |

## Phone, Email, Web and Channels

### Phone

`phone` is an array of E.164 numbers in the account the agent answers on. `deploy` looks each up before shipping — a missing or inactive number stops deploy (named error). Deploy puts each number on a Call Control application for calls and a messaging profile for texts, creating artifacts named `<agent> (telnyx-acp)` when the number is bare. `add phone` / `remove phone` edit the list.

### Email

`email` is `true` or `{ "address": "support@acme.example" }`. `true` creates an inbox on the account's shared inbound subdomain (Telnyx's domain, no DNS setup needed); `deploy` prints the address. An explicit address names an inbox on a domain the account owns, which must be verified with inbound enabled; `deploy` finds or creates the inbox and subscribes the domain to `email.received`. Commands: `add email [address]`, `set email.address <address>`, `remove email`.

### Web

`web` is `true` or `{ "title": ..., "greeting": ..., "suggestions": [...] }`. The function serves a chat page at `<mount>/web` and an embed script at `<mount>/web/embed.js`; `dev` serves the same. Without `web`, `/web` returns 404. The page is public once deployed.

- `title`: page title and launcher label (default: agent name with dashes/underscores as spaces). Max 200 chars.
- `greeting`: first line a visitor sees (default: `Hi! Ask me anything.`). Max 200 chars.
- `suggestions`: 1–4 short lines (max 80 chars each), shown as chips on an empty conversation.

Replies render as markdown (paragraphs, bold, italic, code, fenced code, one level of lists, headings, `http(s)` links which open in a new tab; raw HTML and other schemes come out as text). The visitor's own lines stay plain. When the agent has a number, the page shows the first as a `tel:` link. Under `dev` (with a number or `voice` block), a mic button is available; the deployed page does not yet offer this.

Commands: `add web [--title <title>]`, `set web.title`, `set web.greeting`, `set web.suggestions`, `remove web`.

### Channels

`channels` is the by-artifact form: `call_control_application`, `messaging_profile`, `texml_application`, or `email_domain` by id. `deploy` points the artifact's inbound webhook at the agent and never touches numbers. A TeXML application is wired similarly (its `voice_url`), but the agent answers its webhooks with 501 until the handler lands.

> **Note:** `texml_application` channels are not handled yet. See [Limitations](https://developers.telnyx.com/docs/agents/voice#limitations).

See [Voice](https://developers.telnyx.com/docs/agents/voice) and [Messaging](https://developers.telnyx.com/docs/agents/messaging) for deploy-time and runtime behavior.

## Voice

Every knob is optional. Unset, a call runs with the defaults below. `set voice.<knob> <value>` changes one; `unset voice.<knob>` restores the default.

| Field | Default | Meaning |
|---|---|---|
| `greeting` | "Hi, this is &lt;name&gt;. How can I help?" (name's dashes/underscores as spaces) | What the caller hears first. |
| `eager` | `true` | Start the reply on the STT model's first guess of end-of-turn, before confirmation; confirmed words are spoken, unconfirmed turn is discarded. Latency first. |
| `bargeIn` | `true` | Caller talking over the agent stops it after 2 words. `true` = `{ "minWords": 2 }`; `{ "minWords": 0 }` stops on any sound; `false` never stops. |
| `keypressInterrupts` | `false` | A keypad press stops the agent. |
| `harness` | `false` | Off: turn goes straight to the model with conversation in memory, written to the message log. On: harness runs per turn with tools, adding ~1s before the first word; a tool marked `ask` is left out. |
| `filler` | on | What a call says when the model is slow to start. `false` turns it off; the phrase is spoken, never written to logs or memory. |
| `filler.afterMs` | `700` | Milliseconds after caller is confirmed done before a phrase is said (100–5000). |
| `filler.phrases` | "One moment.", "Let me check that for you.", "Sure, just a second." | 1–10 short sentences, said in turn. |
| `filler.maxPerCall` | `0` | How many turns in one call may be filled; `0` = all. |
| `stt.eotThreshold` | platform's | STT model's confidence to confirm end-of-turn. Sent only when set. |
| `stt.eagerEotThreshold` | `0.5` | Confidence at which an eager turn starts. |
| `stt.eotTimeoutMs` | platform's | Silence after which the turn ends regardless. Sent only when set. |
| `tts.voice` | `Telnyx.Ultra.00967b2f-…` | The Telnyx voice id. `tts.voiceSettings` passes provider settings through. |

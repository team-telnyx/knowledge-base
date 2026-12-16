---
title: Telnyx Agent SDK Inside Reference
summary: A synthesized reference for the Telnyx Agent SDK internals, covering configuration
  fields in agent.json, the generated deployment code at .telnyx/, the harness that
  binds model and tools, and how inbound webhooks, RPC calls, and SSE streams flow
  through the managed agent to produce replies.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/channels
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/instructions
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/memory
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/model
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/phone
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/secrets
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/tools
- url: https://developers.telnyx.com/docs/agent-sdk/inside/configuration/voice
- url: https://developers.telnyx.com/docs/agent-sdk/inside/generated-code
- url: https://developers.telnyx.com/docs/agent-sdk/inside/harness
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/call-webhook
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/messaging-webhook
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/rpc-methods
- url: https://developers.telnyx.com/docs/agent-sdk/inside/request-handling/streams
- url: https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/admit
updated_at: 2026-12-15T16:35:47Z
---

# Telnyx Agent SDK Inside Reference

*Part 1 of 2 — see also: [Part 2](telnyx-agent-sdk-inside-reference--part-2.md)*

A synthesized reference for the Telnyx Agent SDK internals, covering configuration fields in agent.json, the generated deployment code at .telnyx/, the harness that binds model and tools, and how inbound webhooks, RPC calls, and SSE streams flow through the managed agent to produce replies.

## Configuration Overview

All agent configuration lives in `agent.json` and `instructions.md` at the project root. Three CLI verbs manage it: `telnyx-acp add <field>`, `telnyx-acp set <field>`, and `telnyx-acp remove <field>`. Changes apply at the next `telnyx-acp deploy`, which generates the `.telnyx/` directory. You never edit generated files. See Project Layout for the file structure.

## Channels and Phone

A **channel** attaches an existing Telnyx resource — a messaging profile, Call Control application, or email domain — to the agent so its webhooks reach the deployed function. `add channel` writes a reference (artifact) into `agent.json`; it does not create the resource or reassign a phone number. Supported types include `call_control_application` and `email_domain`; a `texml_application` is validated but its handler answers 501. At deploy, `wireChannels` in `channels/wire.ts` points each artifact's webhook at the function and remembers the previous value for restoration. The generated handler in `channels/index.ts` serves routes at `/webhooks/<type>/<id>` and verifies each webhook's signature against the account public key. ([Channels](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/channels))

`add phone <number>` appends a number to `agent.json`. Before deploy, `checkNumbers` in `channels/phone.ts` verifies each number in the account and stops deploy on a missing or inactive number. At deploy, `provisionPhones` puts the number on a Call Control application (calls) and a messaging profile (texts), named `<agent> (telnyx-acp)` when bare, and `wireChannels` wires their webhooks. Two wildcard routes per artifact type are registered, and the base class becomes `defineManagedVoiceAgent(spec)`. ([Phone](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/phone))

## Instructions, Memory, and Model

**Instructions** are the agent's system prompt, written and edited in `instructions.md` yourself. Deploy inlines the text into `spec.instructions` in `.telnyx/index.ts`. When Agent Memory is enabled, the SDK appends a **memory card** — the profile's precomputed summary — at activation via `withCard()` in `managed/memory.ts`. The card is bounded to 2,000 characters, fenced in `<memory>` markers, and explicitly labeled as remembered data, not instructions. You do not put memory-card text in `instructions.md`. ([Instructions](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/instructions))

Memory is configured in `agent.json`:

```bash
telnyx-acp set memory '{ "type": "agent_memory", "namespace": "default", "profile": "{{conversation}}" }'
```

The `{{conversation}}` template resolves to the caller's number on a call, or the sender of the last text/email. The memory card is read at activation (bounded by a one-second timeout) and the conversation is pushed at the end. The conversation key is undefined for instances not reached by voice or messaging — such as `invoke` or `chat` — and those conversations have no memory. ([Memory](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/memory))

**Model** is set with `telnyx-acp set model zai-org/GLM-5.3-Flash`. At deploy, `model` becomes `spec.model`, and `buildHarness()` builds the language model via `chatLanguageModel` over `telnyxChatCompletions`. A host can replace the model outright or supply a `completions` endpoint; third-party models use a stored secret as the API key. ([Model](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/model))

## Secrets and Tools

**Secrets** are stored by name and written into `.telnyx/telnyx.toml` as `secrets` entries. Each is read through `env.SECRETS.get(name)`. Provider key mapping:

| Provider | Secret |
|---|---|
| openai/* | OPENAI_API_KEY |
| anthropic/* | ANTHROPIC_API_KEY |
| google/* | GOOGLE_API_KEY |
| groq/* | GROQ_API_KEY |

A missing binding, missing secret, or failed read leaves the key out; the inference API answers with what it needs and the error is written to state as `lastError`. ([Secrets](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/secrets))

**Tools** are added with `telnyx-acp add tool web_search` and `telnyx-acp add tool mcp --url <url>`. `web_search` adds `web_search` plus `fetch_page` (unless `contents` is false) and `research` (when enabled). An `mcp` entry adds one tool per server tool, named `<name>__<tool>`, each calling the Streamable HTTP client with the secret read through `toolEnv().secret`. An `agent_gateway` entry is validated and deployed, but `specTools` builds nothing for it yet. ([Tools](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/tools))

**Approvals** are per-tool via `telnyx-acp set approvals.<tool> <policy>`:

| Policy | Effect |
|---|---|
| allow (default) | Offered as-is |
| ask | Pauses for approval; on calls becomes deny |
| deny | Left out of the set |

An `ask` tool on a call is logged as `{"voiceTools":"left out on calls","tools":[...]}` and the agent says the tool is unavailable. Approval TTL defaults to 15 minutes (harness bounds: 5 min to 24 h). **Limits** default to 8 steps; `telnyx-acp set limits.steps 12` overrides. A run that still calls a tool on its last step fails with `HARNESS_STEP_LIMIT`.

## Voice Settings

At deploy, `voice` becomes `spec.voice`, read by four functions in `managed/voice.ts`:

- `answerOptions(spec)` — `eager` (on by default; starts a turn on STT's first finished-utterance guess), `bargeIn`, `keypressInterrupts`
- `speechOptionsFor(spec)` — STT recognizer and TTS synthesizer options, handed to `telnyxSpeechProviders`
- `defaultGreeting(spec)` — spoken when the call is answered, defaults to "Hi, this is \<name\>. How can I help?"
- `harnessOnCalls(spec)` — selects the harness engine when `voice.harness` is true, else the direct engine in `managed/direct-turn.ts`

`fillerOptions` in `managed/filler.ts` reads `voice.filler` for short phrases spoken when the model is slow to start (defaults: 700ms, "One moment.", "Let me check that for you.", "Sure, just a second."). ([Voice](https://developers.telnyx.com/docs/agent-sdk/inside/configuration/voice))

## Generated Deployment Code

At `deploy`, the CLI generates `.telnyx/index.ts` from `agent.json`, inlining `instructions.md` so the deployed function reads no files:

```ts
const spec = { name: "support-agent", model: "...", instructions: "…" } as const;
export class SupportAgent extends defineManagedAgent(spec) {}
export default {
  fetch: mountAgents<Env>((env) => ({ "support-agent": env.SUPPORT_AGENT }), {
    fallback: channelRoutes([], { agent: "support-agent", binding: "SUPPORT_AGENT" }),
  }),
};
```

Three elements carry the agent: the class (one instance per conversation, the actor type the platform runs), `mountAgents` serving each conversation at `/agents/<name>/<conversation>`, and `channelRoutes` as the fallback for webhooks. With a phone number or Call Control channel, the base becomes `defineManagedVoiceAgent(spec)`. Deploy also writes `telnyx.toml`, `telnyx-env.d.ts`, and `package.json`, and links `@telnyx/acp` and `@telnyx/edge-runtime` into `.telnyx/node_modules`. ([Generated Code](https://developers.telnyx.com/docs/agent-sdk/inside/generated-code))

The package layout:

```text
@telnyx/acp/
├── managed/    index.ts, agent.ts, model.ts, memory.ts, tools.ts, mcp.ts, voice.ts, direct-turn.ts, filler.ts
├── channels/   index.ts, phone.ts, email.ts, web.ts, wire.ts
├── synth/      index.ts, code-entry.ts, vendor.ts
└── spec/       schema.ts, model.ts, phone.ts, project.ts, io.ts
```

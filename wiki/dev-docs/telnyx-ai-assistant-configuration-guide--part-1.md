---
title: Telnyx AI Assistant Configuration Guide
summary: Comprehensive guide to configuring Telnyx AI Assistants covering model selection,
  tools (webhook, async, client-side, A2A agents, MCP), delegation, agent handoff,
  dynamic variables, event streaming, avatars, conversation management, assistant
  lifecycle, and importing from external providers like Vapi, ElevenLabs, and Retell.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-assistants/a2a-agents
- url: https://developers.telnyx.com/docs/inference/ai-assistants/agent-handoff
- url: https://developers.telnyx.com/docs/inference/ai-assistants/assistant-deletion
- url: https://developers.telnyx.com/docs/inference/ai-assistants/async-tools
- url: https://developers.telnyx.com/docs/inference/ai-assistants/avatars
- url: https://developers.telnyx.com/docs/inference/ai-assistants/choosing-models
- url: https://developers.telnyx.com/docs/inference/ai-assistants/client-side-tools
- url: https://developers.telnyx.com/docs/inference/ai-assistants/conversation-event-stream
- url: https://developers.telnyx.com/docs/inference/ai-assistants/conversation-keying
- url: https://developers.telnyx.com/docs/inference/ai-assistants/custom-llm
- url: https://developers.telnyx.com/docs/inference/ai-assistants/delegation
- url: https://developers.telnyx.com/docs/inference/ai-assistants/dynamic-variables
- url: https://developers.telnyx.com/docs/inference/ai-assistants/filler-messages
- url: https://developers.telnyx.com/docs/inference/ai-assistants/gpt-live
- url: https://developers.telnyx.com/docs/inference/ai-assistants/importing
updated_at: 2026-12-15T16:06:17Z
---

# Telnyx AI Assistant Configuration Guide

*Part 1 of 2 — see also: [Part 2](telnyx-ai-assistant-configuration-guide--part-2.md)*

Comprehensive guide to configuring Telnyx AI Assistants covering model selection, tools (webhook, async, client-side, A2A agents, MCP), delegation, agent handoff, dynamic variables, event streaming, avatars, conversation management, assistant lifecycle, and importing from external providers like Vapi, ElevenLabs, and Retell.

## Assistant Lifecycle: Deletion and Restore

Deleting an AI assistant is a two-stage lifecycle. `DELETE /v2/ai/assistants/{assistant_id}` performs a soft delete by default: the assistant moves to the Recently Deleted list, where it stays restorable for 30 days and is then permanently deleted automatically. Pass `hard_delete=true` to skip the retention window and delete permanently in one request.

- **Soft delete**: The assistant no longer appears in the active list, but its versions and TeXML application are preserved so it can be restored intact.
- **Restore**: `POST /v2/ai/assistants/{assistant_id}/restore` brings the assistant back with everything as it was at deletion time.
- **Retention**: A soft-deleted assistant is kept for 30 days (`permanently_deleted_at` is `deleted_at + 30 days`). A background job running every 6 hours performs the permanent erasure, which can lag by up to 6 hours.
- **Hard delete**: Erases the assistant, all versions, and its TeXML application (unless phone numbers are still assigned). Does not erase conversations, recordings, shared tools, or knowledge-base files.

Deletion fails with `400` if another assistant depends on the one being deleted via a handoff tool or conversation-flow edge. A tool referenced only by soft-deleted assistants cannot be deleted until those assistants are permanently removed or restored and cleaned up — see Tools Library for details.

## Choosing Models

An AI Assistant has two independent model settings:

- `model` — the language model that decides what to say and which tools to call.
- `transcription.model` — the speech-to-text model that transcribes the caller and detects end-of-turn.

| | Latency option | Accuracy option |
|---|---|---|
| **Language (`model`)** | `zai-org/GLM-5.3-Flash` (default) | `zai-org/GLM-5.2` |
| **Transcription** | `deepgram/nova-3` | `deepgram/flux` (default) |

`GLM-5.3-Flash` is the recommended starting point — fast, capable, and served globally. Use `GLM-5.2` when tool-call accuracy across multi-step procedures is critical (identity verification, ordered steps, large tool sets). For transcription, `nova-3` gives the lowest latency on a clean line, while `flux` is more robust in IVRs, noisy environments, or when callers read out numbers. Both Deepgram models support `keyterm` boosting for proper nouns. See the [Choosing Models guide](https://developers.telnyx.com/docs/inference/ai-assistants/choosing-models) for the full recommended configurations.

## Configuring the GPT Live Speaking Model

GPT Live receives speech and generates speech in one model, giving a single speech-to-speech latency estimate rather than separate STT + LLM + TTS stages. Configure with:

- `model`: a GPT Live model ID like `openai/gpt-live-1`.
- `llm_api_key_ref`: an integration secret holding the OpenAI API key.
- `voice_settings.voice`: a matching `OpenAILive.` voice (e.g., `OpenAILive.marin`).
- `enabled_features`: include `"telephony"`.
- `delegation_settings`: GPT Live cannot call tools directly, so keep delegation enabled with `mode: "telnyx"` and a backend `model` for lookups and actions.

The model and voice must be paired — a mismatch is rejected at save time. The top-level `llm_api_key_ref` authenticates the speaking model; a separate key for the backend is configured under `delegation_settings.llm_api_key_ref` or `delegation_settings.external_llm.llm_api_key_ref`. GPT Live pairs with [Telnyx Avatars]] for visual conversations over WebRTC.

## Tools

Tools let the assistant act on behalf of the user. Telnyx supports several tool types:

### Webhook tools

Standard webhook tools make HTTP requests to your backend. They are synchronous by default, blocking the conversation until they complete. Use [Filler Messages]] to play scripted phrases during the wait for backends that respond in under ~30 seconds.

### Async Webhook Tools

Set `async: true` on a webhook tool to let the assistant continue the conversation while slow operations run in the background. Your backend receives the `x-telnyx-call-control-id` header and, when done, calls the [Add Messages API](https://developers.telnyx.com/api-reference/call-commands/add-messages-to-ai-assistant) to inject results back into the conversation. Combined workflow:

1. Assistant triggers the async webhook.
2. Assistant continues chatting.
3. Backend processes the request (5–30 seconds later).
4. Backend calls Add Messages API with a `system` role message.
5. Assistant naturally incorporates the new information.

Multiple async webhooks can fire in parallel; results drip into the conversation as each completes. The `async` flag belongs to webhook tools only — MCP tools cannot use it (see Async Tools & Deferred Context for the full guide).

### Client-Side Tools

Client-side tools execute JavaScript directly in the browser or client application via the Voice SDK Proxy WebSocket. They are available for WebRTC-based conversations using `@telnyx/ai-agent-lib` (v0.5.0+). Unlike webhook tools, they can access browser state, local data, and call APIs authenticated with the user's browser session. They are not available for SIP/phone-call conversations. See Client-Side Tools for setup.

### MCP Servers

Attach an MCP server via `mcp_servers` with `id` and `allowed_tools`. MCP tools cannot be configured as async or have per-tool timeouts — the assistant waits for `tools/call` to return. Filler Messages apply to MCP calls to narrate the wait.

### A2A Agents

The `a2a_agents` field lets an assistant delegate to a remote agent speaking the [Agent2Agent (A2A) protocol](https://a2a-protocol.org/). You register the agent's URL and headers once; its advertised skills become tools named `a2a_<name>_<skill_id>`. When the remote agent gains, renames, or drops a skill, the assistant follows on the next conversation after the 5-minute card cache expires. Authentication uses integration secrets via `{{#integration_secret}}identifier{{/integration_secret}}` headers. See the [A2A Agents guide](https://developers.telnyx.com/docs/inference/ai-assistants/a2a-agents) for full configuration.

## Delegation

Delegation splits a conversation between a frontend model that talks to the caller and a backend model that does the work — lookups, tool calls, and actions. This matters most for GPT Live, where the frontend model cannot call tools directly. Configure with `delegation_settings`:

| Field | Default | Description |
|-------|---------|-------------|
| `enabled` | `true` | Whether the assistant delegates work to a backend model. |
| `mode` | `"telnyx"` | Who answers — `telnyx` or `client`. |
| `model` | — | The backend model (required for `telnyx` mode). |
| `llm_api_key_ref` | — | Integration secret for the backend model's API key. |
| `instructions` | — | Extra instructions for the backend only. |
| `speak_results` | `true` | Whether the backend's answer is spoken to the caller. |
| `external_llm` | — | Run the backend on your own OpenAI-compatible endpoint. |

In `telnyx` mode, Telnyx runs the backend with the assistant's own tools, MCP servers, and observability. In `client` mode, delegations travel over the Conversation Event Stream WebSocket — your server receives `session.delegation.created` and responds with `session.delegation.completed`. Raw API keys are rejected; use `llm_api_key_ref` or `external_llm.llm_api_key_ref`. GPT Live's `session.delegation.created` event has a `null` request — build context from the streamed conversation events.

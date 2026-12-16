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

*Part 2 of 2 — see also: [Part 1](telnyx-ai-assistant-configuration-guide--part-1.md)*

Comprehensive guide to configuring Telnyx AI Assistants covering model selection, tools (webhook, async, client-side, A2A agents, MCP), delegation, agent handoff, dynamic variables, event streaming, avatars, conversation management, assistant lifecycle, and importing from external providers like Vapi, ElevenLabs, and Retell.

## Agent Handoff

Agent handoff transfers conversations between specialized assistants while preserving full context. Configured via the [Transfer Call API](https://developers.telnyx.com/api-reference/call-commands/transfer-call) or Portal, it supports two modes:

- **Unified** (default): All agents share the same voice; transitions are seamless. Use when you want a unified brand experience.
- **Distinct**: Each agent retains its own voice; users hear explicit introductions. Use when you want to highlight specialist expertise.

Handoff is model-agnostic — each agent can use a different model. Configure via the `tools` array with a `handoff` tool type and `voice_mode`. Avoid handoff loops by defining clear, mutually exclusive responsibility boundaries and tracking handoff history. During the private consult phase of a Warm Transfer, the event stream goes silent in both directions.

## Dynamic Variables

Dynamic variables let you template assistant configuration with `{{variable_name}}` placeholders, resolved per conversation. They can be used in instructions, greetings, and tools. Variables are resolved in this order of precedence:

1. Outbound API call (`AIAssistantDynamicVariables` parameter)
2. Custom SIP headers (`X-Variable-Name` → `{{variable_name}}`)
3. Dynamic variables webhook (signed, 1.5s default timeout)
4. Portal default values

Telnyx system variables include `{{telnyx_current_time}}`, `{{telnyx_conversation_channel}}`, `{{telnyx_agent_target}}`, `{{telnyx_end_user_target}}`, `{{telnyx_current_time_<IANA tz>}}`, and more. You can also format time with the `date` filter, e.g. `{{ telnyx_current_time | date: "%I:%M %p", "America/New_York" }}`. Variable resolution works across all channels and carries across handoffs. MCP tool results can also seed variables via `store_fields_as_variables`.

## Conversation Event Stream

Configure `websocket_settings` to open a per-conversation WebSocket streaming transcript, response, telephony, and delegation events. Your server can also push messages to inject turns. This is a side channel — it does not affect the call path, and socket failures never reach the caller.

| Field | Description |
|-------|-------------|
| `enabled` | Whether Telnyx opens a socket per conversation (default `false`). |
| `url` | The `ws://` or `wss://` endpoint (required when enabled). |
| `auth_ref` | Optional integration secret sent as `Authorization: Bearer <value>` on upgrade. |

Events include `session.created`, `session.ended`, `conversation.item.created`, `response.text.delta`, `response.created`, `telnyx.call.answered`, `telnyx.call.hangup`, `telnyx.call.dtmf.received`, `telnyx.assistant.handoff`, `session.delegation.created`, and `error`. New event types can appear at any time — ignore unknown types. During handoffs and private consults, the socket stays bound to the original assistant and goes silent. See the [Conversation Event Stream guide](https://developers.telnyx.com/docs/inference/ai-assistants/conversation-event-stream) for the full reference.

## Conversation Keying

Every interaction is stored as a conversation in the [AI Conversations API](https://developers.telnyx.com/api-reference/conversations/list-conversations). Conversations are keyed by channel and the two endpoints — the assistant's target and the end user's target. A single assistant can have several independent conversations with the same end user, one per channel:

| Channel | Granularity | Created by |
|---------|-------------|------------|
| `phone_call` | One per call | Platform at call setup |
| `sms_chat` | One per number pair | Platform at first text |
| `whatsapp_chat` | One per number pair | Platform |
| `web_chat` | One per `conversation_id` | Your application |
| `websocket_call` | One per connection | Platform |
| `web_call` | One per test run | Portal |

Metadata like `assistant_id`, `telnyx_conversation_channel`, `telnyx_agent_target`, and `telnyx_end_user_target` is available as dynamic variables and can be filtered on List Conversations requests using PostgREST-style parameters.

## Avatars

Add an avatar via `avatar_settings` to render a visual avatar alongside voice over WebRTC. Each conversation opts in by offering a video track. Avatars support Telnyx TTS and GPT Live speech-to-speech — ElevenLabs and other third-party TTS are not supported.

| Setting | Supported values |
|---------|------------------|
| `provider` | `"telnyx"` |
| `model` | `"foxtrot-1"` |
| `avatar_id` | A stock or organization custom avatar ID |
| `background_id` | `office`, `studio`, `reception`, `illustrated_workspace` |
| `background_color` | A solid `#RRGGBB` color |

Custom avatars are created via `POST /v2/ai/avatars` (JPEG/PNG/WebP, up to 10 MiB, 256–8192px per side). Pricing: included in AI Assistant call pricing through October 2026, then $0.08/min starting November 1, 2026. The `vision` tool can inspect user-supplied images over WebRTC — attach it and enable a vision-capable delegation model. See Avatars for details.

## Importing Assistants

Import voice assistants from Vapi, ElevenLabs, and Retell via the Portal or `POST /v2/ai/assistants/import`. Imported assistants bring over instructions, greetings, voices, dynamic variables, tools, MCP servers, knowledge bases (re-uploaded as Telnyx KBs with retrieval tools), and insights. ElevenLabs workflow agents and Retell multi-prompt agents map their graph onto Telnyx Workflow nodes and edges. Provider API keys are stored as placeholder integration secrets that you must resupply. Trial accounts are limited to 1 AI Assistant. See [Importing Assistants](https://developers.telnyx.com/docs/inference/ai-assistants/importing) for details.

## Best Practices

- **Avoid handoff loops**: Define clear, mutually exclusive responsibility boundaries for each agent and set maximum handoff limits.

- **Use integration secrets** for credentials in A2A agent headers, delegation backends, and custom LLM keys — they never appear in assistant configurations.

- **Use sync delegation with GPT Live**, client delegation with your own backend, and telnyx delegation with provider backends.

- **For read-out numbers and multi-part answers**, use `deepgram/flux` transcription to keep the turn open through pauses.

- **For quick exchanges on a clean line**, use `deepgram/nova-3` transcription and `GLM-5.3-Flash` for minimum latency.

- **Test custom avatars** in a conversation before production — accepted images are not guaranteed to animate well.

- **For GPT Live**, keep frontend instructions concise and put detailed business rules in `delegation_settings.instructions` for the backend model.

- **Treat the event stream as a live view**, not a system of record — read complete transcripts from the Conversations API after the conversation ends.

- **For vision**, GPT Live handles speech while the delegation model inspects frames; the client must capture and send camera or screen-share frames.

## API Reference

- [Create Assistant](https://developers.telnyx.com/api-reference/assistants/create-an-assistant)
- [Update Assistant](https://developers.telnyx.com/api-reference/assistants/update-an-assistant)
- [Delete Assistant](https://developers.telnyx.com/api-reference/assistants/delete-an-assistant)
- [Restore Assistant](https://developers.telnyx.com/api-reference/assistants/restore-an-assistant)
- [List Avatars](https://developers.telnyx.com/api-reference/avatars/list-avatars)
- [Conversation Event Stream](../api-reference/assistants/assistant-event-stream)
- [Conversations API](https://developers.telnyx.com/api-reference/conversations/list-conversations)
- [Add Messages API](https://developers.telnyx.com/api-reference/call-commands/add-messages-to-ai-assistant)
- [Transfer Call API](https://developers.telnyx.com/api-reference/call-commands/transfer-call)

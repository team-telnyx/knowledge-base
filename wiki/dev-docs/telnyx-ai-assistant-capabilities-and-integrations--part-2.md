---
title: Telnyx AI Assistant Capabilities and Integrations
summary: Telnyx AI Assistants support multiple conversation channels and advanced
  features including vision for live camera and screen sharing, text-only web chat,
  browser-based WebRTC connections, structured call transfers with voicemail detection
  and warm acceptance, and programmable conversation workflows. This guide summarizes
  configuration, key options, and integration paths for each capability, with links
  to source documentation for exhaustive details.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-assistants/vision
- url: https://developers.telnyx.com/docs/inference/ai-assistants/voicemail-detection-on-transfer
- url: https://developers.telnyx.com/docs/inference/ai-assistants/warm-transfer-acceptance
- url: https://developers.telnyx.com/docs/inference/ai-assistants/web-chat
- url: https://developers.telnyx.com/docs/inference/ai-assistants/webrtc-conversations
- url: https://developers.telnyx.com/docs/inference/ai-assistants/workflows
updated_at: 2026-12-15T16:08:01Z
---

# Telnyx AI Assistant Capabilities and Integrations

*Part 2 of 6 — see also: [Part 1](telnyx-ai-assistant-capabilities-and-integrations--part-1.md), [Part 3](telnyx-ai-assistant-capabilities-and-integrations--part-3.md), [Part 4](telnyx-ai-assistant-capabilities-and-integrations--part-4.md), [Part 5](telnyx-ai-assistant-capabilities-and-integrations--part-5.md), [Part 6](telnyx-ai-assistant-capabilities-and-integrations--part-6.md)*

Telnyx AI Assistants support multiple conversation channels and advanced features including vision for live camera and screen sharing, text-only web chat, browser-based WebRTC connections, structured call transfers with voicemail detection and warm acceptance, and programmable conversation workflows. This guide summarizes configuration, key options, and integration paths for each capability, with links to source documentation for exhaustive details.

## Web Chat and Custom Chat

Text-only web chat gives a website a conversation powered by the same assistant that handles calls, over WebSocket with no microphone prompt, no audio, no WebRTC session, and no voice minutes. Because no call is placed, there's no per-minute Voice AI charge — only LLM inference billing. The [No-Code Voice Assistant](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant) guide covers the broader widget features shared with voice.

### Embedded text-only widget

The `<telnyx-ai-agent>` web component ships as `@telnyx/ai-agent-widget`:

```html
<telnyx-ai-agent agent-id="assistant-xxx" text-only></telnyx-ai-agent>
<script async src="https://unpkg.com/@telnyx/ai-agent-widget"></script>
```

Or `npm install @telnyx/ai-agent-widget`. The widget opens directly into the transcript panel. The assistant must allow anonymous web visitors — enable **Supports unauthenticated web calls** in [Mission Control](https://portal.telnyx.com/#/ai/assistants) (`telephony_settings.supports_unauthenticated_web_calls`). No phone number is needed.

### Conversation keying and resumption

A session lives as a `web_chat` conversation keyed by `conversation_id`, alongside — never inside — any phone conversation for the same assistant. See [conversation keying](https://developers.telnyx.com/docs/inference/ai-assistants/conversation-keying). Resume across page loads with:

```html
<telnyx-ai-agent agent-id="assistant-xxx" text-only conversation-id="my-conversation-123"></telnyx-ai-agent>
```

### Events and DOM behavior

DOM events mirror the voice widget: `agent.connected` (detail carries `conversationId`), `agent.disconnected`, `agent.error`, and `transcript.updated` (whose `detail` is the complete current transcript — replace rather than append). The browser never holds a Telnyx API key — the connection is brokered server-side via anonymous trust.

### Custom chat backend

For a fully custom UI, the Assistant Chat API drives any frontend through your own backend, keeping the API key server-side. Three steps: [Create a conversation](https://developers.telnyx.com/api-reference/conversations/create-a-conversation), [send a message](https://developers.telnyx.com/api-reference/assistants/assistant-chat), read [messages](https://developers.telnyx.com/api-reference/conversations/get-conversation-messages). Assistant Chat records each turn against `conversation_id` automatically; [Create Message](https://developers.telnyx.com/api-reference/conversations/create-message) is only for importing existing transcripts. Send `stream: true` for Server-Sent Events — `delta` events carry fragments, `done` carries full text.

### Chat-specific behavior differences

Instructions, model, knowledge bases, and insights apply identically to calls and chat. Four things differ:

- Channel is `web_chat`; `{{telnyx_conversation_channel}}` resolves to `web_chat`.
- Voice and telephony settings are unused (no audio path).
- Client-side tools are unavailable — only server-side tools run, since the chat path is request/response.
- PII redaction (`privacy_settings.pii_redaction`) does not apply — turns are stored as-is. See [data residency](https://developers.telnyx.com/docs/inference/data-residency#what-does-the-pii-redaction-setting-control).

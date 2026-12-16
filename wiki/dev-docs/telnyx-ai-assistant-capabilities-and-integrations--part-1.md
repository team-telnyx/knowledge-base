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

*Part 1 of 6 — see also: [Part 2](telnyx-ai-assistant-capabilities-and-integrations--part-2.md), [Part 3](telnyx-ai-assistant-capabilities-and-integrations--part-3.md), [Part 4](telnyx-ai-assistant-capabilities-and-integrations--part-4.md), [Part 5](telnyx-ai-assistant-capabilities-and-integrations--part-5.md), [Part 6](telnyx-ai-assistant-capabilities-and-integrations--part-6.md)*

Telnyx AI Assistants support multiple conversation channels and advanced features including vision for live camera and screen sharing, text-only web chat, browser-based WebRTC connections, structured call transfers with voicemail detection and warm acceptance, and programmable conversation workflows. This guide summarizes configuration, key options, and integration paths for each capability, with links to source documentation for exhaustive details.

## Visual Context with Vision

AI Assistants use images as visual context through MMS, chat-widget messages, and live camera or screen-share snapshots. Each path requires a model that supports image input.

| Vision option | When to use | Setup |
|---|---|:---:|
| MMS images | Caller sends a photo during a voice call | Enable messaging and configure an image-capable model — [MMS integration](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant#mms-integration-during-voice-calls) |
| Chat-widget images | Website visitor shares an image in chat | Configure an image-capable model with the [embedded widget](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant#embeddable-widget) |
| Vision tool | Live camera or screen-share during conversation | Add the `vision` tool and connect a client that streams snapshots |

The vision tool suits changing visual context: a customer demonstrates a problem, shares a screen, or presents a document. The client sends periodic snapshots; the assistant inspects frames on demand via the `vision` function. Frames are buffered in memory. Setup requires both the assistant and the media source — configure the tool, then have your client capture and send snapshots through the [realtime conversation WebSocket](/docs/inference/ai-assistants/realtime-conversations), the Voice SDK, or the [assistant event stream](/docs/inference/ai-assistants/conversation-event-stream).

### Buffered frames protocol

1. **Client sends frames** via `conversation.item.create` with `"buffer": true` and `input_image` content. Telnyx buffers recent frames in memory only.
2. **No automatic response** — buffered frames never trigger a reply and are never added to conversation history, transcripts, or webhooks.
3. **On-demand inspection** — with the vision tool enabled, the assistant calls `vision` to retrieve frames.
4. **Stale frames ignored** — frames older than `max_frame_age_secs` (10s default) are not shown.

### Configuring the vision tool

Add a `vision` tool to the assistant — all settings optional:

```json
{ "tools": [{ "type": "vision", "vision": { "max_frame_age_secs": 10 } }] }
```

| Field | Default | Description |
|-------|---------|-------------|
| `max_frame_age_secs` | `10` | Frames older than this are hidden. Minimum `1`. |

`{ "type": "vision" }` alone is valid; at most one vision tool per assistant. Enable via [Portal](https://portal.telnyx.com/#/ai/assistants) → **Tools → Add Tool → Vision (BETA)**.

### What the model sees

The tool becomes a `vision` function with two optional arguments:

| Argument | Values | Effect |
|----------|--------|--------|
| `action` | `"look"` (default) or `"list"` | `"look"` shows a recent frame; `"list"` returns tags and freshness without an image. |
| `tag` | A tag string | `"look"` shows the most recent frame with that tag; without it, the most recent frame of any tag. |

Steer behavior through assistant instructions, referencing these names. Example:

```text
When the user asks about something they are showing, call the vision tool before answering.
Use tag "screenshare" for screen questions and "camera" for items they hold up.
Never describe what you see without calling vision first.
```

### Sending frames

A buffered item is a user message with `"buffer": true` and one or more `input_image` parts:

```json
{
  "type": "conversation.item.create",
  "item": {
    "type": "message",
    "role": "user",
    "buffer": true,
    "captured_at": "2026-10-12T14:03:12.120Z",
    "tags": ["oliver's camera"],
    "content": [{ "type": "input_image", "image_url": "data:image/jpeg;base64,/9j/4AAQ..." }]
  }
}
```

| Field | Required | Description |
|-------|:---:|-------------|
| `buffer` | required | Must be boolean `true`. Image items without it are not supported. |
| `content` | required | One or more `input_image` parts only. `image_url` accepts `data:image/jpeg`, `data:image/png`, `data:image/webp` base64 URLs, or `https` URLs. |
| `captured_at` | optional | ISO 8601 capture time. Freshness measured from Telnyx receipt, so clock skew doesn't matter. |
| `tags` | optional | Free-form labels, up to 5 per item, 64 chars each. `untagged` is reserved. |

If any part is invalid — text, unsupported image type, `http` URL, malformed `captured_at`, or invalid tag — the whole item is rejected. The 1 MiB WebSocket limit applies to the entire serialized message including base64 data. Downscale frames before sending (e.g., 640×480 JPEG) and aim for one frame every 1–5 seconds. One frame per second excludes four-fifths of pixels from the model; larger images are faster for interpretation but slower overall — see the [source document](https://developers.telnyx.com/docs/inference/ai-assistants/vision#send-frames) for transport-specific examples.

### Tagging frames

Tags are free-form labels identifying sources (e.g., `"camera"`, `"screenshare"`). Recent frames are buffered per tag, so a chatty tag doesn't crowd out a quiet one. Tag lookups are case-insensitive and ignore spaces and punctuation. Frames sent without `tags` group under the reserved name `untagged`. Freshness applies per frame — keep sending frames for static content like screen shares. Tags need no extra tool configuration.

### WebRTC camera integration

Over WebRTC, send camera on a `sendrecv` video m-line. Telnyx samples it every 2 seconds into a JPEG (max 1280px wide), tagged `camera`, buffered for the vision tool. The assistant needs the vision tool and a vision-capable model. For data-channel image events, reduce quality/dimensions to fit message limits. Send only while the data channel is open, monitor `bufferedAmount`, and handle `send()` exceptions.

### Model requirements

Vision works in voice-only and avatar conversations over the [conversation WebSocket](/docs/inference/ai-assistants/realtime-conversations) or [WebRTC](/docs/inference/ai-assistants/webrtc-conversations). An avatar is optional and doesn't affect image inspection. The vision tool requires image support from the assistant's base model or its enabled delegation model. A speech-to-speech (S2S) assistant can use a vision-capable delegation model even when its speaking model lacks image input.

For [Telnyx-managed delegation](https://developers.telnyx.com/docs/inference/ai-assistants/delegation), set `delegation_settings.enabled` to `true`, `delegation_settings.mode` to `"telnyx"`, and `delegation_settings.model` to an image-capable model, keeping the vision tool attached. The delegation model inspects buffered frames and returns results to the speaking model. Note: selecting a vision-capable model in disabled delegation settings does not enable vision, and client delegation (`mode: "client"`) is handled by the connected application without the Telnyx delegation model.

### Privacy

Buffered frames exist only in memory for the running conversation and are discarded when it ends. They never reach conversation history, transcripts, or webhooks — only the model sees them when the tool is invoked. This does not affect [Telnyx Meeting recordings](/docs/meeting/recording), which store visual content separately.

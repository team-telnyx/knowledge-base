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

*Part 4 of 6 — see also: [Part 1](telnyx-ai-assistant-capabilities-and-integrations--part-1.md), [Part 2](telnyx-ai-assistant-capabilities-and-integrations--part-2.md), [Part 3](telnyx-ai-assistant-capabilities-and-integrations--part-3.md), [Part 5](telnyx-ai-assistant-capabilities-and-integrations--part-5.md), [Part 6](telnyx-ai-assistant-capabilities-and-integrations--part-6.md)*

Telnyx AI Assistants support multiple conversation channels and advanced features including vision for live camera and screen sharing, text-only web chat, browser-based WebRTC connections, structured call transfers with voicemail detection and warm acceptance, and programmable conversation workflows. This guide summarizes configuration, key options, and integration paths for each capability, with links to source documentation for exhaustive details.

## Call Transfer Features

Voice AI Assistants transfer calls to human agents or destinations with advanced handling for voicemail, warm handoffs, and acceptance.

### Warm transfer acceptance

A standard warm transfer plays a recorded handoff message and bridges regardless of readiness. Warm transfer acceptance adds a live consult step: once the destination answers, the assistant joins them privately, delivers context, and asks whether they accept. Only an explicit acceptance bridges the caller. The caller hears ringback throughout and never hears the consult.

#### How it works

1. Assistant calls the transfer tool; Telnyx dials the target.
2. Destination answers; assistant joins a private leg.
3. Assistant delivers the warm message and asks for acceptance.
4. Assistant calls the built-in `complete_transfer` tool: **Accept** bridges and the assistant leaves; **Decline** hangs up the destination and returns to the caller.
5. If the destination hangs up or doesn't accept within `timeout_secs` (60s default), the leg is dropped and the assistant returns.

The `complete_transfer` tool is added automatically when acceptance is enabled. If your assistant already has a tool named `complete_transfer`, acceptance is disabled to avoid collision — pick a different name.

#### Configuration

Configured inside the transfer tool under `warm_transfer_acceptance`. A warm message must always be available: set `warm_transfer_instructions` on the tool, or a `message` on every target. Saving with neither returns a validation error; target `message` wins when both present.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Destination must accept before bridging. |
| `end_user_target_context_mode` | `private` \| `shared` | `private` | Whether the consult is kept out of conversation record. |
| `require_acceptance` | boolean | `false` | Fail closed when consult can't be set up. |
| `timeout_secs` | integer (10–600) | `60` | How long the destination has to accept, from consult start. |

#### Context modes

- **private**: The consult never reaches conversation history, webhooks, or insights; the caller only sees the transfer result. Use when handoff may contain sensitive notes.
- **shared**: The consult stays in conversation history, available in transcripts and webhooks.

#### Strict fail-closed

By default, a consult that can't be set up degrades to a regular warm transfer and bridges anyway. Set `require_acceptance: true` so a failed consult is treated as a decline — the destination is disconnected without asking and the assistant returns to the caller. This applies everywhere acceptance can't run: `gather_using_ai`, Conversation Relay, web calls, conferences, and multi-participant conversations. With the default, those fall back to warm transfer + bridge; with `require_acceptance: true`, they fail closed.

An always-on guard is not configurable: on every consult that does run, the destination must explicitly accept before bridge, and an `accept` sent before the destination answers the assistant's question is refused.

#### Timeout tuning

The timeout starts when the private consult begins (after the destination answers or after `warm_message_delay_ms`), not when dialed. Raise it for queue or IVR destinations that answer before a human picks up (e.g., 180s for a Genesys queue or ACD). Keep it as short as practical since the caller waits on ringback.

#### Requirements

Only for `ai_assistant_start` conversations — not for `gather_using_ai`, Conversation Relay, or web calls. Single-caller conversations only — conferences or more than one invited user participant fall back to a regular warm transfer with recorded playback. If the consult can't be set up and `require_acceptance` is unset or `false`, the warm transfer message plays and the calls bridge as a regular warm transfer.

#### Bridge beep

Set `bridge_beep.enabled` to `true` to play a short beep when calls are bridged. Default: only the destination hears it (`"target_legs": "self"`); set `"both"` to play it to the caller too. Works with or without warm transfer acceptance.

### Voicemail detection on transfer

When a transfer destination goes to voicemail, the caller hears dead air during the greeting. Voicemail detection identifies this and triggers a configured action automatically — the assistant stays on the line throughout, so there's never a gap.

#### How it works

1. Assistant initiates transfer via the transfer tool.
2. AMD (Answering Machine Detection) monitors the destination.
3. If voicemail is detected, the configured action triggers immediately.
4. Assistant returns to the caller and continues.

A human answer proceeds as a normal transfer.

#### Configuration

| Setting | Values | Description |
|---------|--------|-------------|
| `detection_mode` | `disabled` (default) \| `premium` | `premium` uses ML-based detection; recommended for production. |
| `on_voicemail_detected.action` | `stop_transfer` \| `leave_message_and_stop_transfer` | Cancel transfer, optionally after leaving a message. |
| `on_voicemail_detected.voicemail_message.type` | `message` \| `warm_transfer_instructions` | Message type when leaving a message. |
| `on_voicemail_detected.voicemail_message.message` | string | TTS text for `type: message`. |

#### Combining with warm acceptance

Acceptance and voicemail detection work together. When AMD is enabled, the consult starts only after the destination is identified as human. If voicemail is detected, no consult takes place — the configured voicemail action runs instead. Both `stop_transfer` and `leave_message_and_stop_transfer` end the transfer, so the assistant returns to the caller. Acceptance is unrelated to ring duration — `dial_timeout_secs` (30s default, 5–600 configurable) sets the ring window.

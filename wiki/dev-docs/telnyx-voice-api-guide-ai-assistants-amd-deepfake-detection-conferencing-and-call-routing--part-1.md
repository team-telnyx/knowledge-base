---
title: 'Telnyx Voice API Guide: AI Assistants, AMD, Deepfake Detection, Conferencing,
  and Call Routing'
summary: A consolidated reference for building voice applications with the Telnyx
  Voice API (Call Control and TeXML), covering AI assistant attachment, answering
  machine and deepfake detection, conversation relay, conferencing, IVRs, call tracking,
  command reliability, and account restrictions.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/ai-assistant-start
- url: https://developers.telnyx.com/docs/voice/programmable-voice/answering-machine-detection
- url: https://developers.telnyx.com/docs/voice/programmable-voice/call-center
- url: https://developers.telnyx.com/docs/voice/programmable-voice/call-tracking
- url: https://developers.telnyx.com/docs/voice/programmable-voice/command-retries
- url: https://developers.telnyx.com/docs/voice/programmable-voice/conferencing-demo
- url: https://developers.telnyx.com/docs/voice/programmable-voice/conversation-relay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/custom-voicemail-greeting
- url: https://developers.telnyx.com/docs/voice/programmable-voice/deepfake-detection
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dial-metrics
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dialogflow-es
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dials-per-second-limit
- url: https://developers.telnyx.com/docs/voice/programmable-voice/gather-using-ai
- url: https://developers.telnyx.com/docs/voice/programmable-voice/ivr-demo
- url: https://developers.telnyx.com/docs/voice/programmable-voice/l1-accounts-restirctions
updated_at: 2026-12-15T16:21:59Z
---

# Telnyx Voice API Guide: AI Assistants, AMD, Deepfake Detection, Conferencing, and Call Routing

*Part 1 of 2 — see also: [Part 2](telnyx-voice-api-guide-ai-assistants-amd-deepfake-detection-conferencing-and-call-routing--part-2.md)*

A consolidated reference for building voice applications with the Telnyx Voice API (Call Control and TeXML), covering AI assistant attachment, answering machine and deepfake detection, conversation relay, conferencing, IVRs, call tracking, command reliability, and account restrictions.

## AI Assistants on Calls

Attach a stored AI assistant (id format `assistant-xxxx-xxxx-xxxx-xxxx`) to a call at different lifecycle points:

- **Inbound pickup**: send `POST /v2/calls/{call_control_id}/actions/answer` with `assistant.id`. Telnyx warms up the assistant before answering, then starts it automatically on `call.answered`. Do not send a second `ai_assistant_start`.
- **Outbound dial**: send `POST /v2/calls` with `to`, `from`, `connection_id`, and `assistant.id`. Warm-up happens before the call is placed.
- **TeXML outbound**: use `POST /v2/texml/ai_calls/{connection_id}` with `AIAssistantId`; pass `AIAssistantDynamicVariables` and `AIAssistantVersion` as needed.
- **Already-answered calls**: use `POST /v2/calls/{call_control_id}/actions/ai_assistant_start`. This is for open-ended conversations; use Gather Using AI for structured data collection.

Per-call overrides (greeting, voice_settings, transcription, instructions, tools, dynamic_variables) can be supplied alongside `assistant.id`; omitted fields use stored values. A supplied `voice_settings` or `transcription` object replaces the entire stored object. Telnyx Ultra voice IDs are UUIDs copied from the voice library.

### Conversation IDs and Webhooks

The `conversation_id` is not returned in the answer/dial response. Handle the [call.conversation.created](https://developers.telnyx.com/api-reference/callbacks/call-conversation-created) webhook and store `data.payload.conversation_id` with `call_control_id`. If the assistant fails to start, [call.conversation.start_failed](https://developers.telnyx.com/api-reference/callbacks/call-conversation-start-failed) fires with `reason` of `invalid_request` or `service_error`; the call stays answered, so handle it to transfer or hang up.

Lifecycle webhooks: `call.conversation.created`, `call.conversation.start_failed`, `call.conversation.ended`, `call.conversation_insights.generated`.

### Ending, Joining, and Stop Behavior

Stop the assistant with `POST /v2/calls/{call_control_id}/actions/ai_assistant_stop`. On Call Control the call leg stays connected until you hang up, transfer, or it times out. On TeXML, stopping ends the `<Connect>` instruction and the call ends unless further TeXML instructions or a `<Connect> action` URL continues the flow — configure accordingly.

Add a participant mid-conversation with `POST /v2/calls/{call_control_id}/actions/ai_assistant_join` using a known `conversation_id` and `participant.id` (the new call's `call_control_id`). Only `role: "user"` is supported. Optional `name` and `on_hangup` (`continue_conversation` default or `end_conversation`).

### Reducing Pre-Greeting Silence

- Prefer `dial` with `assistant.id` over dial-then-start-on-answered (avoids webhook round-trip latency).
- Use a static `greeting` instead of model-generated first-speech greetings.
- Override the default 250 ms post-answer wait via `telephony_settings.greeting_delay_ms` (0–2000); 0 starts immediately, higher values help avoid truncated starts on WebRTC.
- Keep the assistant's dynamic-variables webhook fast — it runs during warm-up on every call.
- Measure from `call.answered` (not request time) to first audible greeting, and keep total request-to-greeting visible.

### Streaming Message History

By default transcriptions arrive only at conversation end. To receive `call.ai_gather.message_history_updated` after each change, set `send_message_history_updates: true` on the start command, or set `telephony_settings.send_message_history_updates` on the assistant to override per-call. Each webhook carries the full history. For TeXML, updates arrive as callbacks with `CallStatus=message_history_updated` and JSON in `MessageHistory`. For lighter, incremental updates, enable `telephony_settings.send_conversation_message_events`.

To include the full history (including tool calls and results) in `call.conversation.ended`, set `telephony_settings.conversation_ended_full_history: true`. Note instructions are never included and history is redacted if data retention is disabled.

## Answering Machine Detection (AMD)

Enable `answering_machine_detection` when creating an outbound call (Dial) or answering an inbound call (Answer). Values: `detect`, `detect_beep`, `detect_words`, `greeting_end`, and `premium` (recommended, uses advanced speech recognition with results `human_residence`, `human_business`, `machine`, `silence`, `fax_detected`, `not_sure`). `premium_ios_call_screening_detection` adds Apple Call Screening support.

Order of operations: create call → `call.initiated` → `call.answered` → `call.machine.detection.ended` (human/machine) → optional `call.machine.greeting.ended` (beep or timeout). Configure timing with `answering_machine_detection_config` (e.g. `total_analysis_time_millis`, `prompt_end_timeout_millis` for iOS, default 30000 ms).

## Deepfake Detection

Streams the remote party's audio in real time to classify human vs AI-generated voice, available on outbound Dial and inbound Answer. Configure the `deepfake_detection` object: `enabled` (default false), `timeout` (5–60 s, default 15), `rtp_timeout` (5–120 s, default 30). Detection runs in the background with no call latency impact.

Receive `call.deepfake_detection.result` with `result` (`real`, `fake`, `silence_timeout`), `score` (0.0–1.0 probability of AI), and `consistency` (0–100% confidence). Errors arrive via `call.deepfake_detection.error` (`detection_timeout`, `rtp_timeout`, `dfd_connection_error`, `dfd_stream_error`). Use `score` and `consistency` together for a strong signal; handle errors gracefully so detection failure never blocks the call.

## Conversation Relay

Connects a live Telnyx call to your WebSocket app over a single bidirectional connection. Telnyx handles speech-to-text and TTS; your app receives caller input and sends commands in real time.

Start via TeXML `<Connect><ConversationRelay url="wss://" greeting voice language transcriptionProvider dtmfDetection .../>` or via the [Start Conversation Relay](https://developers.telnyx.com/api-reference/call-commands/start-conversation-relay) command on an active Call Control call. The `action` attribute on `<Connect>` (not `<ConversationRelay>`) controls the post-session callback.

WebSocket frames: **Telnyx → app**: `setup` (session/call identity), `prompt` (transcript, `last` field), `eagerEndOfTurn`, `turnResumed`, `dtmf`, `interrupt`, `error`. **App → Telnyx**: `text` (TTS, supports streaming with `last`), `play` (audio URL), `sendDigits`, `language` (ttsLanguage/transcriptionLanguage), `end`. Telnyx does not auto-reconnect after a WebSocket close. After the relay ends, continue or hang up via subsequent TeXML instructions or the `action` callback.

## Conferencing

Create and manage conferences programmatically. The pattern: on `call.initiated`, answer and store the call; on `call.answered`, create a conference for the first caller or add subsequent callers (`Conference.create`/`Conference.join`). On `call.hangup`, remove the participant; tear down state when the room empties. Commands use `POST /v2/calls/{call_control_id}/actions/...` endpoints and support hold/unhold, mute/unmute, and per-leg recording. TeXML uses the `<Dial>` verb; see the [Conference commands reference](https://developers.telnyx.com/api-reference/conference-commands/conference-recording-start).

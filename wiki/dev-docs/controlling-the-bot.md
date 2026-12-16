---
title: Controlling the Bot
summary: 'While a meeting session is active, the Telnyx meeting bot can be driven
  with three actions: speak text aloud (and stop mid-utterance), post to the meeting
  chat, or hand the speaking role to an attached Telnyx AI Assistant. REST endpoints
  and an equivalent WebSocket stream are both supported, with acknowledged 202 responses
  and consistent error envelopes.'
sources:
- url: https://developers.telnyx.com/docs/meeting/control
- url: https://developers.telnyx.com/docs/meeting/control/chat
- url: https://developers.telnyx.com/docs/meeting/control/speak
updated_at: 2026-12-15T16:13:18Z
---

# Controlling the Bot

While a meeting session is active, the Telnyx meeting bot can be driven with three actions: speak text aloud (and stop mid-utterance), post to the meeting chat, or hand the speaking role to an attached Telnyx AI Assistant. REST endpoints and an equivalent WebSocket stream are both supported, with acknowledged 202 responses and consistent error envelopes.

## Bot Actions Overview

While the meeting is `active`, the bot supports three ways you choose how each is driven:

- **Speak** -- say text out loud, and stop mid-utterance.
- **Chat** -- post a message to the meeting chat.
- **Automate** -- attach a Telnyx AI Assistant to listen and answer on its own.

Use `speak` and `send_chat` for text your application supplies. Attach an assistant when it should converse independently; chat remains a separate action. See AI Assistants for assistant configuration and the sections below for speech/chat requirements.

Successful manual actions return `202 Accepted` with `data.accepted: true`. This acknowledges the request, not completion: speech can still be playing afterward, and for Google Meet and Teams chat success follows confirmation that the message was actually sent. Always consult each action's retry guidance before repeating a request.

## Sending Chat Messages

`POST /v2/meeting_sessions/{id}/actions/send_chat` posts a message to the meeting chat as the bot.

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../actions/send_chat \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "text": "I will send the summary after this call." }'
```

Chat is supported on Google Meet, Zoom, and Teams. The session must be `active`, text is limited to 4,000 characters, and on Google Meet and Teams it must also fit in 4,096 UTF-8 bytes, contain non-whitespace text, and contain no control characters except tabs and line breaks. CRLF line endings are normalized to LF. A session accepts at most 1,000 chat requests, including an entrance message.

### Responses and Retries

A successful request returns `202 Accepted` with `{"data":{"accepted":true}}`. For Google Meet and Teams, success follows confirmation that the message was sent; a timeout or failure can leave delivery uncertain:

| Response | Action |
| --- | --- |
| `502 chat_not_sent` | The message was not sent. Retry if it is still needed. |
| `502 chat_delivery_unknown` | Check the meeting chat and `chat.sent` events before retrying. The message may already have been delivered. |
| `409 invalid_state` | Check that the session is active and has not reached its chat request limit. |
| `400 invalid_request` | Correct the text length or content. |

Each new `send_chat` request is a brand-new message with no idempotency key; do not automatically repeat a request after a timeout or an uncertain response.

Chat is two-way: messages from other participants arrive as `chat.message` events, while the bot's own posts echo back as `chat.sent`. Read them live via the Live Transcript stream, or from stored Session Events. There is no chat webhook -- Webhooks carry session status, transcript completion, recordings, and artifacts only. The full request schema is on [Send chat in a meeting session](https://api.telnyx.com/api-reference/meeting-session-actions/send-chat-in-a-meeting-session). You can send chat while a AI Assistants is attached. To post automatically on join, see Announce the Bot on Arrival (`chat_on_enter`).

## Making the Bot Speak

`POST /v2/meeting_sessions/{id}/actions/speak` makes the bot speak text into the meeting. The session's `voice` is the default; override it per request.

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../actions/speak \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "text": "Here are the three decisions from this call.", "interrupt": false }'
```

Speech is queued unless `interrupt: true` is set to replace current and queued speech. Repeating a `speak` request can produce a second utterance. If `barge_in` was enabled on the session, participants can interrupt the bot with their own speech. Successful requests return `202 Accepted` with `{"data":{"accepted":true}}` -- this acknowledges the action, not completion.

An attached AI Assistants is intended to manage the conversation; wait for the assistant to be `connected` before sending manual speech. With a digital avatar (`assistant.avatar: true`), the avatar renders only the assistant's own speech, so `speak` and `stop_speaking` return `409 invalid_state`. The full request schema is on [Speak in a meeting session](https://api.telnyx.com/api-reference/meeting-session-actions/speak-in-a-meeting-session). To speak automatically on join, see Announce the Bot on Arrival (`speak_on_enter`).

## Stop Speaking

`POST /v2/meeting_sessions/{id}/actions/stop_speaking` stops the current utterance and flushes the queue.

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../actions/stop_speaking \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

## WebSocket Commands

The same actions can be sent as frames on the Live Transcript stream instead of over REST:

```json
{ "action": "speak", "text": "Let's recap what we agreed on.", "interrupt": false }
```

```json
{ "action": "send_chat", "text": "Noted. I will send the summary after the call." }
```

The stream is convenient for low-latency bots, but allows at most 8 commands in flight or queued and gives no per-command acknowledgement. Prefer REST actions when you need a durable, acknowledged response. The socket's own limits -- frame size, close codes, and cursor resumption on reconnect -- are covered in Live Transcript.

## Errors

Action requests fail with a non-2xx status and an error envelope, for example when the session is not `active`:

```json
{
  "error": {
    "code": "invalid_state",
    "message": "session must be active to perform this action (current status: ended)"
  }
}
```

Not every failure carries a body. A `502` from `speak` -- for instance when audio delivery fails -- can come back with no JSON, so branch on the status code before parsing the body. Every code the Meeting API returns is listed in Meeting API Errors.

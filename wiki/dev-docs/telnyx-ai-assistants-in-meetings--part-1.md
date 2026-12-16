---
title: Telnyx AI Assistants in Meetings
summary: Attach a Telnyx AI Assistant to a meeting bot to turn it from a recorder
  into a participant that hears the room, reasons with a configured model and tools,
  and responds in its own voice.
sources:
- url: https://developers.telnyx.com/docs/meeting/ai-assistants
updated_at: 2026-12-15T16:12:57Z
---

# Telnyx AI Assistants in Meetings

*Part 1 of 2 — see also: [Part 2](telnyx-ai-assistants-in-meetings--part-2.md)*

Attach a Telnyx AI Assistant to a meeting bot to turn it from a recorder into a participant that hears the room, reasons with a configured model and tools, and responds in its own voice.

## Attach an Assistant
Attach an assistant by passing the `assistant` parameter when creating a meeting session:

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "bot_name": "AI Assistant",
    "idempotency_key": "assistant-meeting-2026-11-10",
    "assistant": {
      "id": "assistant-6207ab25-b185-478f-b2ef-85159e226727",
      "audio_gate": "half_duplex"
    }
  }'
```
The Assistant must belong to the authenticated customer account.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | The AI Assistant to attach. 1-255 characters. |
| `audio_gate` | string | How meeting audio reaches the assistant: `half_duplex` or `full_duplex`. `full_duplex` allows interruption and costs significantly more. |
| `dynamic_variables` | object | Values for the dynamic variables in the Assistant's instructions, greeting, or tools. At most 63 entries. |
| `leave_on_end` | boolean | Leave the meeting when the Assistant's conversation ends or fails. `false` by default. |
| `avatar` | boolean | Show the configured avatar as the bot's camera. `false` by default. |

The Assistant listens to the meeting, runs its configured model and tools (webhooks, handoff, knowledge bases, MCP servers), and speaks in the voice configured on the Assistant itself. The session's `voice` applies only to manual speech and `speak_on_enter` greetings.

## Assistant Parameters
`audio_gate` defaults to `half_duplex`. Configure the assistant’s conversational voice in its own settings.

- **`id`** (Required): Supply the resource ID of an existing Telnyx AI Assistant in your account. The Assistant's instructions, model, voice, tools, transcription configuration, and other behavior all come from that Assistant resource.
  - Supply the resource ID, not the display name.
  - The Assistant must be owned by the authenticated customer account.
  - Test the Assistant on a normal Voice API call before using it in a meeting.
  - Do not include an Assistant API key; use the same Telnyx API key that authenticates the meeting request.

- **`audio_gate`** (Optional): Choose `half_duplex` to pause listening while the assistant speaks. Choose `full_duplex` to let participants interrupt it.
  - **`full_duplex` costs significantly more, and the increase scales with attendance.** One stream per participant means the per-minute cost is multiplied by the number of participants. Choose it when interruption genuinely matters, not as a default. Per-participant audio is metered separately and billed on top of flat per-minute rates.

- **`leave_on_end`** (Optional): When the conversation reaches a terminal state (`ended` or `failed`), the bot leaves:
  ```json
  {
    "assistant": {
      "id": "assistant-id",
      "leave_on_end": true
    }
  }
  ```
  Echoed back as `assistant.leave_on_end`, `false` when unset.

- **`dynamic_variables`** (Optional): One Assistant, many meetings, different facts each time. Supply values when creating the session:
  ```json
  {
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "assistant": {
      "id": "assistant-id",
      "dynamic_variables": {
        "candidate_name": "Ada Lovelace",
        "role": "Staff Engineer"
      }
    }
  }
  ```
  Variables are delivered before the Assistant's first utterance, so a greeting like `Hi {{candidate_name}}` is already filled in. Limits (each rejected with `400 invalid_request`):
  - At most 63 entries.
  - Keys 1-128 characters.
  - Values must be strings.
  - Aggregate up to 1,047,552 bytes (1023 KiB).
  - `streaming_audio`, `ai_assistant_streaming_audio`, and `meeting_session_id` are reserved.
  - Echoed back as `assistant.dynamic_variables`, `null` when none were supplied. Fixed for the session.

- **`avatar`** (Optional): Show the Assistant's avatar as the bot's camera, lip-synced to the Assistant's speech:
  ```json
  {
    "assistant": {
      "id": "assistant-id",
      "avatar": true
    }
  }
  ```
  The avatar is configured on the Assistant resource with `avatar_settings`. If none exists, the request is rejected with `400 invalid_request`. With an avatar, `speak_on_enter` is rejected and `speak`/`stop_speaking` return `409 invalid_state`. Not echoed back on `assistant`.

## Suggested Assistant Configuration
Settings on the Assistant resource itself (in the Portal or via the Assistants API). Nothing here is required to attach an Assistant to a meeting.

### For meetings with more than one participant
A one-to-one call has an obvious turn structure. A meeting does not. Add the `skip_turn` tool so the Assistant can choose to say nothing:

```json
{
  "type": "skip_turn",
  "skip_turn": {}
}
```

Then tell the Assistant when to use it:

```text
The call may include the main user and one or more additional participants. Pay close attention to who is speaking and who they are addressing.

If the participants are talking to each other and are not addressing you, use the Skip Turn tool and remain silent.

If someone addresses you directly, respond normally.
```

### Name the Assistant
There is no wake word. The Assistant's name (set on the Assistant resource) is what people address it by. Choose a name that carries over compressed audio (2-3 syllables preferred) and does not collide with ordinary meeting speech. Also name it in the instructions:

```text
You are in this meeting as Nyx. Participants will address you by that name.
```

### To let the Assistant end its own session
Add the `hangup` tool:

```json
{
  "type": "hangup",
  "hangup": {}
}
```
This composes with `leave_on_end`: the tool ends the Assistant's conversation, and `leave_on_end: true` turns that into the bot leaving the meeting. Set the tool alone and the Assistant stops talking while the bot stays; set both and the bot goes when the Assistant decides it is done.

## Authentication and Resource Ownership
For production requests:

- The request must pass through the authenticated production Gateway, which supplies an account and actor identity.
- The Assistant must belong to that customer.
- The Meeting service acts on the customer's behalf using short-lived delegated credentials resolved immediately before each command.
- API keys, bearer tokens, and webhook public keys must not be included in the `assistant` object.

Unknown fields are rejected:

```json
{
  "assistant": {
    "id": "assistant-id",
    "api_key": "***"
  }
}
```
Individual-session responses return `id`, `audio_gate`, `dynamic_variables`, and `leave_on_end` on `assistant`. Session list responses omit `dynamic_variables`. When `avatar` was set, the avatar is returned in the session's top-level `avatar` and `avatar_state` fields instead.

## Session Restrictions
Assistant-backed meeting sessions are currently:

- **Immediate-only** - `join_at` cannot be supplied.
- **Incompatible with `barge_in: true`** - the Telnyx AI Assistant owns interruption behavior. Use `audio_gate: "full_duplex"` to let participants interrupt.
- **Compatible with an avatar** - set `assistant.avatar: true`.

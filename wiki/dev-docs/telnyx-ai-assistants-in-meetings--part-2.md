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

*Part 2 of 2 — see also: [Part 1](telnyx-ai-assistants-in-meetings--part-1.md)*

Attach a Telnyx AI Assistant to a meeting bot to turn it from a recorder into a participant that hears the room, reasons with a configured model and tools, and responds in its own voice.

## Troubleshooting

| Symptom | Typical cause |
| --- | --- |
| `400 invalid_request` | `id` is empty or over 255 characters; `audio_gate` is not `half_duplex` or `full_duplex`; `dynamic_variables` exceeds 63 entries, has an invalid key/value, exceeds the byte budget, or uses a reserved key; `barge_in: true` or `join_at` was supplied; or an unknown field was included. |
| `400 invalid_request` with `assistant.avatar: true` | The message starts `assistant_avatar_not_configured:` or `assistant_not_found:`, or `speak_on_enter` was also supplied. |
| `409 invalid_state` on `speak` or `stop_speaking` | The session has an avatar. The message starts `avatar_requires_assistant_speech:`. |
| `503 assistant_lookup_unavailable` | The Assistant could not be read to check its avatar. No bot was created; retry. |
| `503 not_configured` | Assistant support is currently unavailable. |
| Assistant reaches `connected` but is silent | Test the Assistant on a normal Voice API call and confirm it has a voice configured. |
| A greeting still shows `{{a_variable}}` | No value was supplied for that key. Check the `dynamic_variables` echoed back on the session. |
| `assistant_state` becomes `failed` | Confirm the ID is correct and the Assistant belongs to this account. |
| The Assistant answers when people are talking to each other | Add the `skip_turn` tool and instructions. |
| The Assistant stopped but the bot is still in the meeting | Set `assistant.leave_on_end: true` or remove the bot yourself when you see the state change. |
| Assistant responds to itself | Use `half_duplex` to pause listening while the assistant speaks. |
| Participants cannot interrupt the Assistant | Expected on `half_duplex`. Set `audio_gate: "full_duplex"` (and read the cost note first). |

## Combine with a Digital Avatar

| `assistant.avatar` | Result |
| --- | --- |
| omitted or `false` | AI Assistant runs the conversation as a plain roster participant |
| `true` | AI Assistant runs the conversation, rendered as its speaking avatar |

## Related

- AI Assistants -- the underlying Assistant resources and configuration
- Meeting Control -- the manual alternative: speak and chat by hand
- Meeting Presence -- the bot's roster name and on-camera identity
- Digital Avatars -- render the bot as a speaking avatar on camera

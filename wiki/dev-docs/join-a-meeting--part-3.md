---
title: Join a Meeting
summary: The Telnyx Meeting bot joins your meetings as a visible participant and captures
  audio. Join via a meeting URL using the REST API, or connect Google Calendar or
  Microsoft Outlook once so the bot joins your meetings automatically. Each join produces
  a session whose status you poll until the bot is admitted.
sources:
- url: https://developers.telnyx.com/docs/meeting/join-meeting
- url: https://developers.telnyx.com/docs/meeting/join-meeting/calendar-auto-join
- url: https://developers.telnyx.com/docs/meeting/join-meeting/introductions
- url: https://developers.telnyx.com/docs/meeting/join-meeting/leave-policy
- url: https://developers.telnyx.com/docs/meeting/join-meeting/meeting-url
updated_at: 2026-12-15T16:13:51Z
---

# Join a Meeting

*Part 3 of 3 — see also: [Part 1](join-a-meeting--part-1.md), [Part 2](join-a-meeting--part-2.md)*

The Telnyx Meeting bot joins your meetings as a visible participant and captures audio. Join via a meeting URL using the REST API, or connect Google Calendar or Microsoft Outlook once so the bot joins your meetings automatically. Each join produces a session whose status you poll until the bot is admitted.

## Configure Automatic Departure

Set `leave_policy` on `POST /v2/meeting_sessions` or `join_meeting` (MCP) to customize automatic departure for Google Meet and Teams sessions. Zoom accepts a valid policy but ignores it and omits it from the response.

```json
{ "meeting_url": "https://meet.google.com/abc-defg-hij", "idempotency_key": "weekly-planning-2026-11-10", "leave_policy": { "alone_seconds": 300, "max_duration_seconds": 7200 } }
```

| Field | Default | Behavior |
| --- | --- | --- |
| `silence_seconds` | `600` | Leave after this much continuous audio inactivity once the grace period ends. |
| `silence_grace_seconds` | `1200` | Wait this long after joining before starting a fresh silence timer. |
| `alone_seconds` | `60` | Leave after being alone this long, after another participant has attended and left. Arriving before everyone else does not start this timer. |
| `host_wait_seconds` | `600` | Maximum wait for the host to start the meeting. |
| `lobby_wait_seconds` | `900` | Maximum wait for lobby admission. |
| `max_duration_seconds` | `null` | Maximum time after joining. `null` means no per-join limit; service safety limits still apply. |
| `bot_name_keywords` | `null` | Case-insensitive names or phrases identifying other bots to exclude when deciding whether this bot is alone. |

Durations must be whole seconds from 1 to 2,147,483,647. Zero does not disable a timer. Only `max_duration_seconds` and `bot_name_keywords` accept `null`; an empty keyword array disables name filtering. Supply at most 100 keywords, each 1-100 characters; name matching splits on spaces, hyphens, and underscores. The silence timers run consecutively, so the default 20-minute grace period followed by 10 minutes of silence allows roughly 30 minutes before silence-based departure. Omitted fields keep runtime defaults; an empty policy is equivalent to omission. The policy is fixed at creation, returned in `config.leave_policy`, and retained for scheduled joins. It cannot be changed with `PATCH`, and reusing an idempotency key with a different policy returns a conflict.

## Recording and Camera Tile

On the create request, set `recording_export` to record Google Meet or Teams meetings to your Storage bucket (Zoom meetings are recorded by default), `recording_view` and `recording_screenshare_participants` to choose a layout, and `recording_retention` to delete the recording automatically. See Recording and Export for defaults, supported platforms, and export responses. A session can show a static JPEG as the bot's camera tile, set with `camera_image`; the full contract -- sources, size limits, and how a digital avatar overrides it -- is on Still Images.

## Leave or Cancel a Session

`DELETE /v2/meeting_sessions/{id}` ends the bot's participation immediately, or cancels a scheduled join. It does not delete the session history, transcript, or artifacts:

```bash
curl -X DELETE https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f... \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

`assistant.leave_on_end: true` independently requests departure when the assistant conversation ends or fails. Follow `session.status_changed` and the session's `status_detail` for lifecycle outcomes -- a departure request may first put the session in `leaving`; wait for a terminal status, then wait separately for transcript finalization and recording export, as described in Collect Results.

## Errors

Failures return a non-2xx status with an error envelope:

```json
{ "error": { "code": "not_found", "message": "meeting session not found" } }
```

The full request schema for every field, constraint, and default lives on [Create a meeting session](https://api.telnyx.com/api-reference/meeting-sessions/create-a-meeting-session) in the API Reference, which also documents [Retrieve a meeting session](https://api.telnyx.com/api-reference/meeting-sessions/retrieve-a-meeting-session) and the Meeting API Errors guide.

## Related

- Live Transcript -- follow the transcript stream in real time
- Collect Results -- read the finalized transcript and summary
- Meeting Webhooks -- event delivery
- Meeting Presence -- how the bot appears in the meeting
- Still Images -- camera tile and avatar contract
- Telnyx AI Assistants -- what an attached assistant takes over
- Speak and Chat -- speak or post to chat during the meeting
- Meeting Events -- session event history

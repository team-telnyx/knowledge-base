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

*Part 1 of 3 — see also: [Part 2](join-a-meeting--part-2.md), [Part 3](join-a-meeting--part-3.md)*

The Telnyx Meeting bot joins your meetings as a visible participant and captures audio. Join via a meeting URL using the REST API, or connect Google Calendar or Microsoft Outlook once so the bot joins your meetings automatically. Each join produces a session whose status you poll until the bot is admitted.

## Choose a Join Method

The bot joins as a visible participant and starts capturing audio. Two approaches are available -- use whichever fits your workflow.

| | Meeting URL | Calendar auto-join |
| --- | --- | --- |
| Setup | Create a session pointing at a meeting URL | Connect Google Calendar or Microsoft Outlook once |
| Effort | Build it yourself with `POST /v2/meeting_sessions` | The bot joins automatically, nothing to build |
| Control | Full control over each join, including scheduling | Per-connection policy, session defaults, and per-meeting overrides |
| Best for | Custom apps and precise scheduling | Automatically capturing your own meetings |

## Create a Meeting Session

Create a session by pointing the bot at a direct HTTPS meeting URL:

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "bot_name": "Notetaker",
    "idempotency_key": "weekly-planning-2026-11-10",
    "summarize_on_end": true
  }'
```

Returns `201 Created` with the full session snapshot (see [Retrieve a meeting session](https://api.telnyx.com/api-reference/meeting-sessions/retrieve-a-meeting-session)). Supported meeting links:

| URL pattern | Platform |
| --- | --- |
| `meet.google.com/...` | `google_meet` |
| `*.zoom.us/...` | `zoom` |
| `teams.microsoft.com/...` | `teams` |
| `teams.live.com/...` | `teams` |

Supply an optional `idempotency_key` to make retries safe -- reuse the same key and request after a timeout; a successful replay returns `200 OK`, while changing the join configuration returns `409 invalid_state`. Choose a bot name that meets the Meeting Presence requirements for the target platform. Google Meet and Teams sessions are not recorded unless a Storage destination is supplied (see Recording and Export).

## Schedule or Update a Join

Set `join_at` to a future ISO-8601 timestamp with a timezone. Google Meet and Teams accept dates up to three years ahead; assistant sessions must join immediately. The scheduled session remains in `scheduled` until the join begins:

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "meeting_url": "https://zoom.us/j/1234567890",
    "join_at": "2026-12-05T16:00:00Z"
  }'
```

While a session is `scheduled`, update only `join_at` and `bot_name` via `PATCH`:

```bash
curl -X PATCH https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f... \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "join_at": "2026-12-05T17:00:00Z" }'
```

For Google Meet and Teams a `409 edit_in_progress` means a previous change is still being resolved -- retry the same change before submitting another. A `409 calendar_managed` means the join is controlled by its Calendar Auto-join event; update that event instead. A `503` after an edit does not prove it was rejected -- read the session and retry the same changes.

## Poll for Bot Status

Creating a session starts the join process but does not mean the bot is already in the meeting. Host approval or a waiting room can take longer. Poll the session ID every few seconds:

```bash
curl "https://api.telnyx.com/v2/meeting_sessions/YOUR_SESSION_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Read `data.status` in the response. Stop polling for admission when it becomes `active`, or when the session reaches `ended`, `failed`, or `admission_denied`.

| Status | Meaning |
| --- | --- |
| `scheduled` | The bot is waiting until the scheduled `join_at` time. |
| `joining` | The bot is connecting to the meeting. |
| `waiting_for_admission` | The bot is in the lobby or waiting room, waiting to be admitted. |
| `active` | The bot has joined the meeting. |
| `leaving` | The bot is disconnecting from the meeting. |
| `ended` | The session has finished, including cancellation or a timeout before admission. |
| `failed` | The session could not start or continue because of an error. |
| `admission_denied` | The host explicitly denied the bot entry. |

A non-null `data.joined_at` confirms the bot entered the meeting, even if it has since left. An `ended` session with `joined_at: null` was never admitted. Read `data.status_detail` and `data.failure_reason` for additional context when present. Each auto-joined meeting becomes a normal session with the same Live Transcript, Collect Results, and Meeting Webhooks.

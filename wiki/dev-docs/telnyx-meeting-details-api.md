---
title: Telnyx Meeting Details API
summary: 'The Meeting Details endpoint returns metadata about a meeting observed by
  the bot: title, platform, status, join/end times, participants, participant join/leave
  events, and aggregate counts. The transcript is fetched separately from `GET /transcript`,
  where each segment carries a `participant_id` that matches this response''s participant
  list.'
sources:
- url: https://developers.telnyx.com/docs/meeting/meeting-details
updated_at: 2026-12-15T16:14:05Z
---

# Telnyx Meeting Details API

The Meeting Details endpoint returns metadata about a meeting observed by the bot: title, platform, status, join/end times, participants, participant join/leave events, and aggregate counts. The transcript is fetched separately from `GET /transcript`, where each segment carries a `participant_id` that matches this response's participant list.

## Get Meeting Details

Use `GET /v2/meeting_sessions/{id}/meeting` to retrieve what the bot saw of the meeting itself: the title, when the bot joined and the session ended, who was in the meeting, and when each person joined and left. It works while the meeting is live and after it has ended. With MCP, the `get_meeting` tool returns the same object.

```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../meeting"
```

The returned object has the following top-level shape:

```json
{
  "data": {
    "session_id": "mtgsess_9b2f...",
    "title": "Weekly pipeline review",
    "title_source": "calendar",
    "platform": "google_meet",
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "status": "ended",
    "joined_at": "2026-11-24T10:00:00.000Z",
    "ended_at": "2026-11-24T10:31:12.000Z",
    "participants": [ /* see Participants below */ ],
    "participant_events": [ /* see Join and Leave Events below */ ],
    "counts": { /* see Counts below */ }
  }
}
```

`platform`, `meeting_url`, `status`, `joined_at`, and `ended_at` are the same values as on Retrieve a meeting session. The full response schema is on the [Retrieve meeting details and participants reference](https://developers.telnyx.com/api-reference/meeting-session-data/retrieve-meeting-details-and-participants).

## Participants

`participants` has one entry per participant ID. The bot itself is not listed.

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | The meeting platform's ID for this participant's connection. Treat it as an opaque string; the format differs by platform. |
| `name` | string or `null` | Display name shown in the meeting, using the most recent value seen. |
| `email` | string or `null` | See Participant Email. |
| `is_host` | boolean | The most recent value seen. |
| `status` | string | `present`, `left`, or `present_at_end`. |
| `first_joined_at` | timestamp or `null` | `null` when the join was not observed and the participant was only seen speaking or chatting. |
| `last_left_at` | timestamp or `null` | `null` when no leave was observed. |
| `talk_time_seconds` | integer | Approximate, from speech start and stop detection. |

`status` has three values:

| Status | Meaning |
| --- | --- |
| `present` | The session is live and the participant is in the meeting. |
| `left` | The participant was seen leaving. |
| `present_at_end` | The session ended while the participant was still in the meeting. The bot cannot see what happens after it leaves, so `last_left_at` is `null`. |

An ID is stable for as long as the participant stays connected. A person who leaves and rejoins can receive a new ID from the platform, and then appears as a second entry with the same name. `name` and `id` identify a connection to the meeting, not a verified person. Anyone can join under any display name.

## Join and Leave Events

`participant_events` lists every join and leave in the order it happened. Each event has the `participant_id`, the `name` and `is_host` value at that moment, `relative_ts` (seconds from meeting start, or `null`), and `occurred_at`.

Speech and chat events are not included. They remain in the Session Events history.

## Counts

| Field | Meaning |
| --- | --- |
| `participants` | Number of entries in `participants`. |
| `present` | Participants currently in the meeting. `0` once the session has ended. |
| `peak` | Highest number of participants present at the same time. |
| `chat_messages` | Chat messages posted by participants. |
| `truncated` | `true` only when a session has more than 50,000 participant and chat events. The response is then built from the first 50,000. |

## Meeting Title

`title` and `title_source` are returned here and on every session response: create, retrieve, list, update, and leave. Both are `null` until a title is known.

| `title_source` | Where the title comes from |
| --- | --- |
| `calendar` | The session was scheduled by Calendar Auto-join. The title is the calendar event's title, copied when the session is scheduled. |
| `meeting` | The bot was sent to a Google Meet or Teams URL, and the title is the one the meeting showed the bot after it joined. |
| `null` | No title is known. |

How the title behaves:

- **A calendar title takes precedence.** It is never replaced by a title read from the meeting, and it replaces one that was stored first.
- **A title read from the meeting can be generic.** Google Meet and Teams do not always show a meeting's name to a guest who is not on the invite. The title is then the platform's own generic one, such as `Meet - abc-defg-hij` on Google Meet or `Microsoft Teams meeting` on Teams. Schedule the bot from a connected calendar when you need the event's real title.
- **It is not available immediately.** A title read from the meeting is stored shortly after the bot joins, usually within about a minute, so an earlier read can return `null`.
- **Zoom sessions have a title only when scheduled from a calendar.** No title is read from a Zoom meeting.
- **The title is captured once.** Renaming the calendar event or the meeting afterwards does not change it.
- **Titles are trimmed and limited to 512 characters.**

When a title is read from the meeting, a `meeting.title` event is added to the Session Events history and the WebSocket stream. A calendar title adds no event, and neither source sends a webhook. In the session list, a title read from the meeting can appear later than it does on the individual session. Retrieve the session when you need the current value.

## Participant Email

`email` is filled only when all of the following are true. Otherwise it is `null`.

- The session was scheduled by Calendar Auto-join.
- The participant's display name matches exactly one invitee, or the organizer, of that calendar event. Matching ignores case and surrounding whitespace.
- The request is made by the user who owns that calendar connection. Other users in the same account receive `null`.

  The email is a match by display name against the calendar invite. The meeting platform does not verify it, so do not treat it as proof of who attended.

## Match Transcript Segments to Participants

Each transcript segment carries `participant_id` next to `speaker_label`:

```json
{
  "seq": 42,
  "text": "Let's start with the pipeline numbers.",
  "speaker_label": "Ada L.",
  "participant_id": "spaces/x/devices/12",
  "confidence": 0.97,
  "relative_ts": 12.4,
  "occurred_at": "2026-11-24T10:00:13.400Z"
}
```

`participant_id` is the same string as `participants[].id`, so you can join segments to the participant list without matching on display names. Two participants with the same name have different IDs.

`participant_id` is `null` when the speaker is not known, for the bot's own speech, and for segments stored before this field was introduced. `speaker_label` is unchanged. The field is present on segments from `GET /transcript` (see Collect Results), on both transcript shapes of the WebSocket stream, and on the MCP `get_transcript` tool.

## Errors

A session ID that does not exist, or that belongs to another account, returns `404 not_found`. If meeting data is temporarily unavailable the request returns `502` or `503`; retry with backoff. The [API Errors reference](https://developers.telnyx.com/docs/meeting/errors) lists every error code and the error format.

## Related

- Collect Results: read the transcript and generated artifacts
- Session Events: the full event history, including speech and chat
- Calendar Auto-join: schedule bots from a calendar to get event titles and invitee emails
- Meeting MCP Server: read the same data with the `get_meeting` tool

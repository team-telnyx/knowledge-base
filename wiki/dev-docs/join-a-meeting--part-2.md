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

*Part 2 of 3 — see also: [Part 1](join-a-meeting--part-1.md), [Part 3](join-a-meeting--part-3.md)*

The Telnyx Meeting bot joins your meetings as a visible participant and captures audio. Join via a meeting URL using the REST API, or connect Google Calendar or Microsoft Outlook once so the bot joins your meetings automatically. Each join produces a session whose status you poll until the bot is admitted.

## Calendar Auto-join

Calendar auto-join supports eligible Google Meet, Zoom, and Teams meeting links. Calendar authorization reads events; the bot joins as its own visible participant and still requires host admission when the meeting requires it. Connect Google Calendar or Microsoft Outlook once and the bot attends your meetings automatically -- each auto-joined meeting becomes a normal session.

### Calendar API Routes

The Calendar API includes eight routes:

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/v2/calendar_connections` | Start calendar OAuth; returns `pending_oauth` plus `oauth_url`. No connection row exists until the callback succeeds. |
| `GET` | `/v2/calendar_connections` | List connections owned by the authenticated connecting user. |
| `GET` | `/v2/calendar_connections/{id}` | Retrieve one connection owned by that user. |
| `PATCH` | `/v2/calendar_connections/{id}` | Update policy, bot name, or future-session defaults. |
| `DELETE` | `/v2/calendar_connections/{id}` | Disconnect and stop future joins for that connection. |
| `GET` | `/v2/calendar_connections/{id}/meetings` | List tracked meetings; defaults to the next seven days and accepts an ISO-8601 `from`/`to` window up to 31 days. |
| `PATCH` | `/v2/calendar_connections/{id}/meetings/{meeting_id}` | Set `bot_will_join` to `true`, `false`, or `null` (follow policy). |
| `GET` | `/v2/meeting_bot/calendar/oauth_callback` | Browser OAuth callback. Identity comes from verified, short-lived signed state; clients do not call it with bearer auth. |

### Connect Your Calendar

```bash
curl -X POST https://api.telnyx.com/v2/calendar_connections \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "platform": "google_calendar" }'
```

```json
{ "data": { "platform": "google_calendar", "status": "pending_oauth", "oauth_url": "https://accounts.google.com/o/oauth2/v2/auth?..." } }
```

Set `platform` to `google_calendar` or `microsoft_outlook`. Open `oauth_url` in a browser and grant read-only calendar access. After the callback succeeds, list the connection to obtain its `id` and confirmed status. Connection creation returns `201` and does **not** return a connection ID -- retrieve or list after successful consent.

### Configure Auto-join

```bash
curl -X PATCH https://api.telnyx.com/v2/calendar_connections/calconn_... \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "auto_join_policy": "external_organizer_excluded", "bot_name": "Calendar Notetaker", "default_barge_in": false, "default_summarize_on_end": true, "default_voice": null }'
```

| Policy | Behavior |
| --- | --- |
| `all_meetings` | Join eligible events that have a supported meeting link. |
| `external_organizer_excluded` | Skip Google events where `organizer.self` is not `true` (the connected calendar user did not organize the event). Not a domain comparison, so a coworker's same-domain event is also excluded. |
| `per_meeting` | Join only meetings explicitly opted in with the per-meeting PATCH route. |

Connection defaults apply to sessions adopted after the change; they do not rewrite already-created sessions. `bot_will_join` in a meeting response is the effective decision under policy, while `bot_will_join_override` is the explicit nullable override. Note: `bot_will_join: true` does not establish admission -- retrieve the linked session and check `joined_at`.

### Calendar Session Defaults

Use `PATCH /v2/calendar_connections/{id}` to set defaults for future Google Meet and Teams sessions:

```json
{ "default_recording": true, "default_recording_export": { "bucket": "meeting-recordings", "prefix": "calendar" }, "default_summarize_on_end": true, "default_webhook_url": "https://example.com/meeting-events" }
```

| Field | Behavior |
| --- | --- |
| `default_recording` | `true` requires a destination; `false` cannot be combined with one. `null` enables recording only when a destination is set. |
| `default_recording_export` | Existing Storage `bucket` and optional `prefix`; use `null` to clear it. Same constraints as Recording and Export. |
| `default_webhook_url` | HTTPS destination for future session events. A non-null update returns a `webhook_secret` once; save it to verify webhooks for future sessions. `null` clears the default. Existing sessions keep their original secret. |
| `default_assistant` | Accepts `id`, `audio_gate`, `dynamic_variables`, and `leave_on_end`. Runs the assistant in future calendar-scheduled meetings; defaults to `full_duplex` when `audio_gate` is omitted. Must fit within 8 KiB. Cannot be combined with a non-null `default_voice` or `default_barge_in: true`. Avatar settings are not accepted in calendar defaults. |

## Calendar Errors, Timing, and Ownership

Invalid settings or a window exceeding 31 days return `400 invalid_request`; a missing or another user's connection returns `404 not_found`; an unavailable feature returns `422 unsupported_capability` or `503 not_configured`. A duplicate connection completes OAuth with `409 already_connected`. Meeting lists return `data[]`; each item includes `bot_will_join`, nullable `bot_will_join_override`, `decision`, and nullable `session_id`. The OAuth callback displays HTML, including for cancellation and errors. See Meeting API Errors for retry guidance.

Calendar scheduling applies the configured join lead time. If `event.start_time - lead_time` is still in the future, the bot starts joining then; if that lead window has elapsed, it starts at the event start time rather than using a past `join_at`. Calendar connections, settings, and tracked-meeting controls are owned by the user who connected the calendar. Sessions generated from those meetings, and their transcripts, recordings, events, artifacts, and usage data, are organization-level Meeting resources visible to other authenticated users or API keys in the same Telnyx organization.

Organizer and attendee identities are retained only for a configured post-event window (currently 24 hours by default) and are then scrubbed from Calendar meeting records. Disconnecting also erases those Calendar identity fields. This boundary does **not** delete the separately retained organization-level Meeting session resources.

## Announce the Bot on Arrival

Two create parameters introduce the bot when it joins: `speak_on_enter` says a line out loud, `chat_on_enter` posts one to the meeting chat. Both are set when you create the session -- neither is an action and neither can be changed once the bot is on its way. They are independent and may be used together.

`chat_on_enter` typically discloses recording. It takes 1-4000 characters and is delivered at most once -- the bot does not repeat the message after a retry. It is independent of `speak_on_enter`, and the chat message posts first: it does not wait for text-to-speech or avatar startup. It works with an assistant attached, since an assistant owns the voice, not the chat.

`speak_on_enter` holds the text the bot should say as soon as it is admitted, with no Speak call of its own. It sits alongside `voice`, `barge_in`, and `summarize_on_end`, and works for sessions without a digital avatar. With an attached AI Assistant, the spoken introduction waits until the assistant is connected. `chat_on_enter` does not wait for the assistant to connect.

Both are sent **flat on the create request** and read back **nested under `config`** on the session object. Sending them wrapped in `config` is rejected with `400 invalid_request: body: Unrecognized key(s) in object: 'config'`.

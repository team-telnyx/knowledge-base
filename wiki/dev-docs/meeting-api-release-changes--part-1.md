---
title: Meeting API Release Changes
summary: Reference for updating an existing Meeting integration covering request features,
  response fields, events, errors, and an integration checklist.
sources:
- url: https://developers.telnyx.com/docs/meeting/release-changes
updated_at: 2026-12-15T16:14:52Z
---

# Meeting API Release Changes

*Part 1 of 2 — see also: [Part 2](meeting-api-release-changes--part-2.md)*

Reference for updating an existing Meeting integration covering request features, response fields, events, errors, and an integration checklist.

## Requests and Features

- Recording: Google Meet and Teams require `recording_export.bucket` to record; without a destination, recording is disabled. `recording: true` requires the destination and `false` rejects one. Zoom records by default without a destination, accepts `recording: false`, and ignores `recording_export`. See [Recording](https://developers.telnyx.com/docs/meeting/recording).
- Recording layout: Choose `speaker_view` (default), `gallery_view`, or `speaker_view_no_sidebar` at creation. Zoom also accepts `gallery_view_v2` and `audio_only`, and ignores `speaker_view_no_sidebar`. `recording_screenshare_participants` (`overlap`, `beside`, `hide`) sets where participant video goes while a screen is shared; `beside` and `hide` keep it off the shared screen. Layout does not enable recording. See [Choose a Recording Layout](https://developers.telnyx.com/docs/meeting/recording#choose-a-recording-layout).
- Automatic recording deletion: `recording_retention` with exactly one of `hours`, `days`, or `delete_at` deletes the recording after the session ends or at a set time. It requires a recording and is fixed at creation. Zoom recordings are removed after 167 hours at the latest. See [Delete Recordings Automatically](https://developers.telnyx.com/docs/meeting/recording#delete-recordings-automatically).
- Transcript deletion: `DELETE /meeting_sessions/{id}/transcript` permanently deletes a finalized transcript. See [Delete the Transcript](https://developers.telnyx.com/docs/meeting/collect-results#delete-the-transcript).
- Meeting details and participants: `GET /meeting_sessions/{id}/meeting` returns the meeting title, a participant list with one entry per participant ID, and the ordered join and leave events, during and after the meeting. The MCP `get_meeting` tool returns the same object. See [Meeting Details and Participants](https://developers.telnyx.com/docs/meeting/meeting-details).
- Automatic departure: `leave_policy` configures silence, time alone, host/lobby waits, maximum duration, and bot-name filtering on Google Meet and Teams. Zoom ignores a valid policy. See [When the Bot Leaves](https://developers.telnyx.com/docs/meeting/join-meeting/leave-policy).
- Scheduling: Use future `join_at` timestamps; Google Meet and Teams accept up to three years ahead. Update only `join_at` and `bot_name` while scheduled. REST/MCP assistant joins remain immediate-only.
- Safe create retries: `idempotency_key` remains optional. Reuse the same key and request after uncertainty. Replays return `200`; new sessions return `201`. Conflicting configuration can return `409 invalid_state`.
- Chat and introductions: Google Meet, Zoom, and Teams support `send_chat` and `chat_on_enter`. Google Meet and Teams apply an additional 4,096-byte text limit and a 1,000-request session limit. See [Chat](https://developers.telnyx.com/docs/meeting/control/chat).
- Speech: `speak`, `stop_speaking`, `speak_on_enter`, per-request voices, interruption, and manual-speech `barge_in` are available subject to session state and assistant restrictions. Actions are not idempotent.
- Appearance: Supply a JPEG camera image by base64 or public HTTPS URL, or set REST `assistant.avatar: true` to use the assistant's configured avatar. Avatars take precedence over images and render only assistant speech.
- Calendar auto-join: Eligible Google Meet and Teams events can be scheduled alongside Zoom events. Connect Google Calendar or Microsoft Outlook. New REST defaults cover scheduled assistants, Storage recordings, and session webhooks. See [Calendar Auto-join](https://developers.telnyx.com/docs/meeting/join-meeting/calendar-auto-join) for request and response fields.
- Results: Transcripts, summaries, action items, decisions, topics, open questions, and custom-prompt artifacts remain available. Artifacts use recorded speaker labels and timestamps. Requests over 10,000 segments or 1,000,000 UTF-8 bytes of transcript input return `409 invalid_state` instead of silently truncating. Artifact generation is separate from recording export.

## Response Changes

- Session create/retrieve: `config.recording` is recording intent; top-level `recording` reports current activity. `config.recording_view` and `config.recording_screenshare_participants` appear for non-default layouts. `config.recording_retention` contains the deletion policy. `transcript_deleted_at` appears once the transcript has been deleted. `config.leave_policy` contains supplied overrides. `recording_export` contains export status or `null`.
- Session lists: `recording_export` and `assistant.dynamic_variables` are omitted. Optional `remote_state_observed_at` reports when listed state was last observed. Retrieve the individual session for current details.
- Session status: `status_detail` and `failure_reason` are machine-readable reasons or `null`. Values include `silence_timeout`, `everyone_left`, `max_duration_reached`, and `admission_timeout`; accept future values. `ended` alone does not prove admission: check `joined_at`.
- Recordings: `GET /meeting_sessions/{id}/recordings` returns `data: []` plus `recording_export` for Storage exports. Export status is `pending`, `exported`, or `failed`. Sessions created with `recording_retention` add a `retention` object whose `status` is `scheduled`, `deleted`, `skipped`, or `failed`; `recording_export.status` stays `exported` after deletion. Zoom and existing Google Meet or Teams recordings held by the Meeting service continue returning temporary links in `data` through the same endpoint; no Storage migration is required for those recordings.
- Leaving: `DELETE /meeting_sessions/{id}` returns a session snapshot and can remain `leaving` until departure completes. It does not delete transcripts, artifacts, or Storage objects.
- Actions: Successful speech, stop, and chat requests return `202` with `data.accepted: true`. This is not a speech-completion notification.
- Calendar settings: Connection responses include `default_assistant`, `default_recording`, `default_recording_export`, and `default_webhook_url`. A non-null webhook URL update returns `webhook_secret` once.
- Transcript segments: Each segment adds `participant_id`, matching `participants[].id` on the meeting details response. It is `null` when the speaker is not known, for the bot's own speech, and for segments stored before the field was introduced. The same field is on both transcript shapes of the WebSocket stream.
- Meeting title: Session responses add `title` and `title_source` (`calendar`, `meeting`, or `null`). Both are `null` until a title is known. See [Meeting Title](https://developers.telnyx.com/docs/meeting/meeting-details#meeting-title).
- Transcript paging: An empty page preserves a positive `after` cursor in `meta.next_after`; without one, the cursor is `null`. Long-poll timeouts return `200` and empty `data`.

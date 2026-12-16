---
title: Meeting API Release Changes
summary: Reference for updating an existing Meeting integration covering request features,
  response fields, events, errors, and an integration checklist.
sources:
- url: https://developers.telnyx.com/docs/meeting/release-changes
updated_at: 2026-12-15T16:14:52Z
---

# Meeting API Release Changes

*Part 2 of 2 — see also: [Part 1](meeting-api-release-changes--part-1.md)*

Reference for updating an existing Meeting integration covering request features, response fields, events, errors, and an integration checklist.

## Events and Errors

Storage exports emit `recording.exported` or `recording.export_failed` through event history, WebSocket, and configured webhooks. Their payloads contain the Storage destination; success includes bytes and SHA-256, and failure includes a reason. Session termination and transcript finalization can occur before the export completes. A status webhook can also include `previous_status`.

`meeting.title` is added to the event history and WebSocket when a title is read from the meeting. It is not sent to webhooks.

`recording.deleted` and `recording.deletion_failed` report the outcome of a `recording_retention` policy, and `transcript.deleted` reports a transcript deletion. All three reach the event history, WebSocket, and configured webhooks.

Handle the additional action outcomes explicitly:

| HTTP | Code | Handling |
| --- | --- | --- |
| `429` | `capacity_exceeded` | Back off; retry create with the original key and request. |
| `409` | `calendar_managed` | Change the calendar event instead of PATCHing the session. |
| `409` | `edit_in_progress` | Resolve the previous schedule edit before submitting a different one. |
| `502` | `chat_not_sent` | Retry the chat if still needed. |
| `502` | `chat_delivery_unknown` | Check chat before retrying; repeating the action may duplicate it. |
| `409` | `transcript_deleted` | The transcript was deleted; new artifacts cannot be generated. Do not retry. |
| `409` | `invalid_state` | On transcript deletion: the session has not ended or the transcript is not finalized. Retry after `transcript.completed`. |
| `422` | `unsupported_capability` | Check platform support, including recording options and recording-media deletion. |
| `503` | `not_configured` | A feature or session operation may be unavailable. Reconcile the result before retrying a write. |

The [API Errors reference](https://developers.telnyx.com/docs/meeting/errors) covers all service error codes and the distinct authentication error envelope. Clients must also tolerate an empty or plain-text gateway error response.

## Integration Checklist

- Set an explicit Storage destination wherever Google Meet or Teams recording is required.
- Save creation-time webhook secrets and use separate completion signals for transcripts, artifacts, and recordings.
- Use an idempotency key for each intended join; avoid automatic retries of chat, speech, or billed artifact creation.
- Handle both recording responses: download links in `data`, or Storage coordinates in `recording_export`. Do not choose the download method from the platform alone.
- Accept optional response fields and unknown event types. Retrieve a session rather than relying on a list item for current state.
- Delete exported objects through Storage, or set `recording_retention` at creation. `DELETE /meeting_sessions/{id}/recording_media` does not delete customer Storage objects.
- After a `recording_retention` policy runs, read `retention.status` rather than `recording_export.status` to learn whether the recording still exists.

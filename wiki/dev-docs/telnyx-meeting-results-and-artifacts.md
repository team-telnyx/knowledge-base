---
title: Telnyx Meeting Results and Artifacts
summary: Manage finalized transcripts, generate AI artifacts, and handle recordings
  for Telnyx Meeting sessions.
sources:
- url: https://developers.telnyx.com/docs/meeting/collect-results
updated_at: 2026-12-15T16:14:40Z
---

# Telnyx Meeting Results and Artifacts

Manage finalized transcripts, generate AI artifacts, and handle recordings for Telnyx Meeting sessions.

Once a meeting ends, the transcript is finalized and stored. If `summarize_on_end` was enabled during session creation, a `summary` artifact is automatically generated. To verify bot attendance, ensure the session's `joined_at` field is not null.

## Transcript Management
Retrieve the finalized transcript using `GET /v2/meeting_sessions/{id}/transcript`. The endpoint is cursor-paged; by default, it returns the first 100 segments. Use the `after` and `limit` (max 1,000) query parameters to paginate until `data` is empty. The `participant_id` field maps to `participants[].id` on the meeting details page and is `null` for unknown speakers or the bot's own speech. The `transcript.completed` webhook fires upon finalization.

Transcripts can be permanently deleted via `DELETE /v2/meeting_sessions/{id}/transcript`. This operation is idempotent but requires the transcript to be in a final state; otherwise, it returns `409 invalid_state`. Deletion removes segments from the transcript endpoint and event history. However, it does not remove previously generated artifacts, already-delivered webhook payloads, or recordings. Subsequent transcript requests return an empty list, and the session object will include a `transcript_deleted_at` timestamp.

## AI Artifacts
Artifacts are generated outputs derived from the transcript. Each type represents a separate inference request and is billed at [Inference API](https://telnyx.com/pricing/inference-api) rates. Available types include `summary`, `action_items`, `decisions`, `topics`, `open_questions`, and `custom`. 

Create an artifact using `POST /v2/meeting_sessions/{id}/artifacts`. This endpoint is not idempotent; multiple calls for the same type generate multiple artifacts and charges. For `custom` artifacts, a `prompt` (1–4,000 characters) is required, while it is rejected for named types. Answers are grounded strictly in the transcript. Poll the artifact ID until the status is `completed` or `failed`. If the transcript exceeds 10,000 segments or 1,000,000 bytes, artifact creation fails with `409 invalid_state`.

## Recordings
Check recording status via `GET /v2/meeting_sessions/{id}/recordings`. For customer Storage exports, the `data` array is empty; instead, monitor `recording_export.status` until it reaches `exported`. For provider-held recordings (Zoom, Google Meet, Teams), temporary download links are provided in the `data` array. 

Provider-held recordings can be permanently deleted using `DELETE /v2/meeting_sessions/{id}/recording_media`. This action is irreversible and returns `202 Accepted` with a `deletion_status` of `requested` or `already_in_progress`. This endpoint deletes only the media files; it does not affect the session, transcript, or artifacts. Deleting customer Storage exports requires using the Storage service directly, as this endpoint returns `422 unsupported_capability` for those cases.

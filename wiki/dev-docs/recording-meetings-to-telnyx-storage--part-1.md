---
title: Recording Meetings to Telnyx Storage
summary: Record Google Meet and Microsoft Teams meetings directly to your Telnyx Storage
  bucket using the recording_export option. Recordings can be downloaded, shared,
  retained, or automatically deleted after a configured period, with platform-specific
  behavior for Zoom.
sources:
- url: https://developers.telnyx.com/docs/meeting/recording
updated_at: 2026-12-15T16:16:08Z
---

# Recording Meetings to Telnyx Storage

*Part 1 of 2 — see also: [Part 2](recording-meetings-to-telnyx-storage--part-2.md)*

Record Google Meet and Microsoft Teams meetings directly to your Telnyx Storage bucket using the recording_export option. Recordings can be downloaded, shared, retained, or automatically deleted after a configured period, with platform-specific behavior for Zoom.

## Export a Recording to Storage

Set `recording_export` when creating the session to save the video to your Telnyx Storage bucket. The bucket must already exist and be accessible to the authenticated organization/user.

```json
{
  "meeting_url": "https://meet.google.com/abc-defg-hij",
  "idempotency_key": "recorded-planning-2026-11-10",
  "recording": true,
  "recording_view": "gallery_view",
  "recording_export": {
    "bucket": "meeting-recordings",
    "prefix": "weekly-planning"
  }
}
```

### Recording Options Table

For Google Meet and Teams, the combination of `recording` and `recording_export` determines whether recording is enabled:

| Request | Result |
| --- | --- |
| Omit `recording` and `recording_export` | No recording. Transcription remains separate. |
| Supply `recording_export`, omit `recording` | Recording enabled. |
| `recording: true` with `recording_export` | Recording enabled. |
| `recording: false` without a destination | Recording disabled. |
| `recording: true` without `recording_export` | Invalid request. Supply a destination bucket. |
| `recording: false` with `recording_export` | Invalid request. |

Recording options are fixed at creation; there are no start, pause, resume, or stop-recording actions.

### Zoom Behavior

Zoom meetings are recorded by default and need no Storage bucket. The recording is held by the Meeting service and returned as temporary download links.

| Field | On Zoom |
| --- | --- |
| `recording` | Defaults to `true`. `false` disables the saved recording; live transcription and events continue. |
| `recording_export` | Ignored. Zoom recordings are not exported to Storage. |
| `recording_view` | See [Choose a Recording Layout](#choose-a-recording-layout). |
| `recording_screenshare_participants` | Supported. |
| `recording_retention` | Supported, within the limit described under [Delete Recordings Automatically](#delete-recordings-automatically). |

## Choose a Recording Layout

Two optional fields choose what the video shows. Neither enables recording by itself, and both are fixed at creation.

```json
{
  "meeting_url": "https://teams.microsoft.com/meet/1234567890123?p=...",
  "idempotency_key": "weekly-review-2026-11-19",
  "recording_export": { "bucket": "meeting-recordings" },
  "recording_view": "gallery_view",
  "recording_screenshare_participants": "beside"
}
```

### recording_view Values

| Value | Google Meet and Teams | Zoom |
| --- | --- | --- |
| `speaker_view` (default) | The active speaker. On Google Meet, a sidebar shows other participants. | The active speaker. |
| `gallery_view` | A participant grid, with as many tiles as the meeting shows. | A participant grid. |
| `gallery_view_v2` | Same as `gallery_view`, and returned as `gallery_view`. | A participant grid that also draws a named tile for participants whose camera is off. |
| `speaker_view_no_sidebar` | The active speaker only. On Teams this is the same as `speaker_view`. | Ignored; the default layout is used. |
| `audio_only` | `422 unsupported_capability` | A recording without video. |

### recording_screenshare_participants Values

Sets where participant video goes while a screen is shared, on all three platforms:

| Value | Recorded frame while a screen is shared |
| --- | --- |
| `overlap` (default) | The default shared-screen layout. Participant video can cover part of the shared screen. |
| `beside` | The shared screen with participant video in a column next to it. Nothing covers the shared screen. |
| `hide` | The shared screen alone, filling the frame. |

When the share stops, the frame returns to the `recording_view` layout.

## Read Export Status

`GET /v2/meeting_sessions/{id}` includes `data.recording_export`. `GET /v2/meeting_sessions/{id}/recordings` returns the same reference at the top level:

```json
{
  "data": [],
  "recording_export": {
    "type": "video",
    "bucket": "meeting-recordings",
    "region": "us-central-1",
    "key": "weekly-planning/recording.mp4",
    "bytes": 1048576,
    "status": "exported",
    "exported_at": "2026-11-03T12:00:00Z"
  }
}
```

### Status Meanings

| Status | Meaning |
| --- | --- |
| `pending` | Export is not ready. `bytes` and `exported_at` can be `null`. |
| `exported` | Upload has been verified. Download the object through Storage. |
| `failed` | Export failed terminally. Inspect the `recording.export_failed` event's `reason`. |

The `data` array is empty for Storage exports. Use `recording_export.status` to track completion. Exports emit `recording.exported` or `recording.export_failed` events through event history, live stream, and webhooks. An export failure does not delete the transcript or artifacts.

## Export Failure Reasons

`recording.export_failed` includes a `reason`. The failed export is terminal; retrying the status read does not restart the export.

| Reason | Meaning |
| --- | --- |
| `invalid_target` | The recording destination could not be used. |
| `invalid_media` | The captured media could not be exported as a valid recording. |
| `source_changed` | The recording changed while export was in progress. |
| `source_unavailable` | The captured recording was unavailable. |
| `too_large` | The recording exceeded the export size limit. |
| `storage_unavailable` | Storage could not complete the upload. |
| `object_conflict` | An object at the destination conflicted with the recording. |
| `verification_failed` | The uploaded object could not be verified. |
| `worker_lost` | Recording processing was interrupted before export completed. |
| `internal_error` | An unexpected export error occurred. |

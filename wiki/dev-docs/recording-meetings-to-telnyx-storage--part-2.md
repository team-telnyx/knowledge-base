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

*Part 2 of 2 — see also: [Part 1](recording-meetings-to-telnyx-storage--part-1.md)*

Record Google Meet and Microsoft Teams meetings directly to your Telnyx Storage bucket using the recording_export option. Recordings can be downloaded, shared, retained, or automatically deleted after a configured period, with platform-specific behavior for Zoom.

## Delete Recordings Automatically

Set `recording_retention` at creation to have the recording deleted without a further request. Supply exactly one field:

```json
{
  "meeting_url": "https://meet.google.com/abc-defg-hij",
  "idempotency_key": "recorded-planning-2026-11-19",
  "recording_export": { "bucket": "meeting-recordings" },
  "recording_retention": { "days": 30 }
}
```

### Retention Fields

| Field | Deletes the recording | Bounds |
| --- | --- | --- |
| `hours` | This many hours after the meeting session ends | 1 to 8,760 |
| `days` | This many days after the meeting session ends | 1 to 365 |
| `delete_at` | At this instant (RFC 3339 with an offset) | At least one hour after the meeting starts and at most 365 days after it |

The session returns the policy as `config.recording_retention`; a `days` value is returned as `hours` (`{"hours": 720}`). The policy cannot be changed after creation.

### Track Automatic Deletion

`GET /v2/meeting_sessions/{id}/recordings` adds a `retention` object for sessions created with a policy.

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
  },
  "retention": {
    "delete_after": "2026-12-03T12:30:00Z",
    "status": "scheduled",
    "deleted_at": null
  }
}
```

### Retention Status Meanings

| `retention.status` | Meaning |
| --- | --- |
| `scheduled` | Deletion is pending. `delete_after` is `null` for an `hours` or `days` policy until the session has ended. |
| `deleted` | The recording was deleted, or was already gone. `deleted_at` is set. |
| `skipped` | The session produced no recording, so there was nothing to delete. |
| `failed` | Deletion was abandoned after retries. `failure_reason` says why. |

Events for automatic deletion are sent through event history, live stream, and webhooks:

| Event | Payload |
| --- | --- |
| `recording.deleted` | `session_id`, `reason` (`retention`), `delete_after`, `deleted_at` |
| `recording.deletion_failed` | `session_id`, `reason` (`retention`), `delete_after`, `failure_reason` |

### Failure Reasons for Automatic Deletion

| `failure_reason` | Meaning |
| --- | --- |
| `storage_access_denied` | The bucket refused the request, or the user who created the session no longer has access to it. |
| `storage_unavailable`, `storage_not_configured` | Storage could not be reached to delete the object. |
| `object_changed` | The object at the exported key no longer matches the recording, so it was not deleted. |
| `export_pending` | The export had not finished by the time retries ran out. |
| `provider_error_4xx`, `provider_error_5xx`, `provider_error_network`, `provider_deletion_unsupported` | The deletion request for a recording held by the Meeting service failed. |

## Download and Share

Once the status is `exported`, use the returned `bucket`, `region`, and `key` with Storage:

- [Download an object](https://developers.telnyx.com/docs/cloud-storage/api-reference/object-operations/get-object/index) using your Storage credentials.
- [Create a presigned URL](https://developers.telnyx.com/docs/cloud-storage/presigned-urls/index) to share temporary access without sharing your API key.
- [Storage SDKs](https://developers.telnyx.com/docs/cloud-storage/sdk/python/index) for programmatic access.

## Retention and Deletion

The video belongs to your Storage bucket. Without a `recording_retention` policy it is kept until you remove it: manage its [retention and object locks](https://developers.telnyx.com/docs/cloud-storage/lock-and-retention/index) through Storage, and [delete the object](https://developers.telnyx.com/docs/cloud-storage/api-reference/object-operations/delete-object/index) when you no longer need it.

Zoom recordings and existing Google Meet or Teams recordings held by the Meeting service remain available from `GET /v2/meeting_sessions/{id}/recordings` as temporary download links in `data`. Continue using the same session ID and endpoint; these recordings do not require a Storage bucket or migration. Only the recording is deleted by the automatic deletion policy; the session, transcript, events, and artifacts are kept. To remove the transcript, see [Delete the Transcript](https://developers.telnyx.com/docs/meeting/collect-results#delete-the-transcript).

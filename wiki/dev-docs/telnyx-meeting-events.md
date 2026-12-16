---
title: Telnyx Meeting Events
summary: Telnyx Meeting Events records all session activities as ordered events with
  a monotonic sequence number, delivered via polling, webhooks, or WebSocket streams.
sources:
- url: https://developers.telnyx.com/docs/meeting/events
updated_at: 2026-12-15T16:13:54Z
---

# Telnyx Meeting Events

Telnyx Meeting Events records all session activities as ordered events with a monotonic sequence number, delivered via polling, webhooks, or WebSocket streams.

## Overview
Everything a Telnyx meeting session does—joining, admission, speech, chat, and artifacts—is recorded as an ordered event with a monotonic `seq`. These events are delivered through three mechanisms with varying coverage:

- **`GET /events`**: Polling. Returns every event type, including after the meeting ends. This is the authoritative record.
- **Webhooks**: Telnyx pushes summary events.
- **WebSocket Stream**: Telnyx pushes every event type live, including transcript catch-up.

The stored history is the source of truth. If a webhook fails to arrive, a socket drops, or a process restarts, you can recover by reading from the last durably stored `seq`.

## Reading Event History
Use the endpoint `GET /v2/meeting_sessions/{id}/events` to retrieve events in `seq` order.

```bash
curl "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../events?limit=100" \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

Each event contains four fields:
- `seq`: Monotonic sequence number.
- `type`: The event type.
- `payload`: Event-specific data.
- `occurred_at`: Timestamp.

### Paging and Resuming
Pass the `after` parameter with the highest `seq` you have processed, and `limit` for page size. Since `seq` is monotonic, the same parameters handle both paging through a completed session and resuming after an interruption.

```bash
curl "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../events?after=12&limit=100" \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

**Important:** Store `seq` only after the event is successfully processed. Storing it upon receipt risks losing events if the system crashes, with no way to detect the gap.

## Event Types
Not all events are delivered via webhooks; `GET /events` and the WebSocket stream carry all types.

| Event | Meaning |
| --- | --- |
| `session.created` | Session record exists; bot may not have joined yet. |
| `session.status_changed` | Lifecycle change; includes `status` and `previous_status`. |
| `participant.join` | Participant joined. |
| `participant.leave` | Participant left. |
| `participant.speech_on` | Participant started speaking. |
| `participant.speech_off` | Participant stopped speaking. |
| `meeting.title` | Meeting title read after bot joined; includes `title` and `title_source`. Not via webhook. |
| `transcript.segment` | One transcribed segment. Not via webhook. |
| `transcript.completed` | Transcript finalized; includes `segment_count` and `last_seq`. |
| `transcript.deleted` | Transcript deleted; includes `deleted_at` and `segment_count`. Prior segments removed from history. |
| `bot.speak_requested` | Speak action accepted. |
| `bot.speak_stopped` | Speech stopped (manual or barge-in). |
| `bot.speak_on_enter_delivered` | Configured speak-on-enter line delivered. |
| `bot.chat_on_enter_delivered` | Configured chat-on-enter message posted. |
| `chat.message` | Participant posted in chat. |
| `chat.sent` | Bot's chat message posted. |
| `recording.exported` | Customer Storage recording verified; includes bucket, region, key, bytes, SHA-256. |
| `recording.export_failed` | Recording export failed; includes destination and reason. |
| `recording.deleted` | Recording deleted via retention policy; includes `delete_after` and `deleted_at`. |
| `recording.deletion_failed` | Automatic deletion failed after retries; includes `delete_after` and `failure_reason`. |
| `artifact.completed` | Artifact finished; includes `content.text`. |
| `artifact.failed` | Artifact generation failed. |
| `assistant.starting` | Assistant initializing; not ready for conversation. |
| `assistant.connected` | Assistant ready. |
| `assistant.failed` | Assistant failed; optional `reason` provided. |
| `assistant.ended` | Assistant conversation ended. |
| `avatar.connected` | Digital avatar video playing. |
| `avatar.degraded` | Avatar fell back to voice-only; includes `reason`. |
| `avatar.disconnected` | Avatar disconnected or conversation finished. |

The list of event types is open and extensible. Clients should ignore unrecognized types rather than failing. For machine-readable schemas, refer to the [Meeting Session agent stream reference](https://developers.telnyx.com/api-reference/websockets/meeting-session-agent-stream).

## Choosing a Mechanism
- **Webhooks**: Best for end-state notifications (e.g., meeting finished) without maintaining a connection.
- **WebSocket Stream**: Best for live updates, such as real-time transcripts, speech activity, and participant changes.
- **`GET /events`**: Best for comprehensive history and as a backstop for reconciliation. It is the only mechanism to retrieve missed events after the fact.

## Related
- [Telnyx Meeting Webhooks](https://developers.telnyx.com/docs/meeting/webhooks)
- [Telnyx Meeting Live Transcript](https://developers.telnyx.com/docs/meeting/live-transcript)
- [Telnyx Meeting Collect Results](https://developers.telnyx.com/docs/meeting/collect-results)

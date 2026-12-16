---
title: Live Meeting Transcript Access
summary: Real-time transcription of Telnyx meetings is available via incremental REST
  polling or a WebSocket stream. This page details how to fetch transcript segments
  using long polling and how to connect to the live event stream, including handling
  replays, live frames, and commands.
sources:
- url: https://developers.telnyx.com/docs/meeting/live-transcript
updated_at: 2026-12-15T16:14:09Z
---

# Live Meeting Transcript Access

Real-time transcription of Telnyx meetings is available via incremental REST polling or a WebSocket stream. This page details how to fetch transcript segments using long polling and how to connect to the live event stream, including handling replays, live frames, and commands.

## Overview
While a meeting is active, Telnyx Speech-to-Text (STT) transcribes audio in real time. You can consume these transcript segments via two methods:
1. **Incremental REST Polling**: The supported and stable method for reading transcripts.
2. **WebSocket Stream**: A live feed that replays stored events and follows the meeting, allowing you to send commands to the bot.

## Reading Transcripts via REST
Use the `GET /v2/meeting_sessions/{id}/transcript` endpoint to retrieve segments. 

- **Parameters**: 
  - `after`: Cursor for pagination (based on `seq`).
  - `limit`: Max items per page (default 100, max 1,000).
  - `wait_seconds`: Holds the request open for up to 25 seconds to capture new segments immediately (long polling).

- **Response**: Returns segments in ascending `seq` order. Each segment includes `text`, `speaker_label`, `participant_id`, `confidence`, `relative_ts`, and `occurred_at`. 
- **Cursor Management**: Use `meta.next_after` from the response as the `after` parameter for the next request. If the response is empty (timeout), retain your previous cursor rather than setting it to null.

Example request:
```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/meeting_sessions/{id}/transcript?after=40&wait_seconds=20"
```

## WebSocket Stream
The WebSocket endpoint (`wss://api.telnyx.com/v2/meeting_sessions/{id}/stream`) provides a live feed of events and transcript segments.

### Connection Setup
- **Authentication**: Use the `Authorization: Bearer <API_KEY>` header during the upgrade request. Query-string credentials are not supported.
- **Cursors**: Set `after_seq` and `after_transcript_seq` to the last sequence numbers you have seen. The server replays stored records up to these limits (1,000 rows per store) before switching to live delivery.
- **Note**: Browser-native WebSocket clients cannot set the `Authorization` header. Connect from a backend and relay to the browser if necessary.

Example connection using `wscat`:
```bash
npx --yes wscat \
  --connect "wss://api.telnyx.com/v2/meeting_sessions/${SESSION_ID}/stream?after_seq=0&after_transcript_seq=0" \
  --header "Authorization: Bearer [API_KEY]"
```

### Handling Frames
Transcript segments arrive in two different formats. Your client must handle both:

1. **Replayed Segments**: Arrive as standalone frames with `"kind": "transcript"`.
2. **Live Segments**: Arrive as event frames with `"kind": "event"` and `"type": "transcript.segment"`, with the segment data nested under `payload`.

**Warning**: If your client only listens for `kind == "transcript"`, it will silently receive no segments while the meeting is live.

### Truncation and Reconnection
If the replay limit is exceeded, you may receive a `{"kind": "truncated", "store": "events" | "transcript"}` frame. Reconnect using the last received sequence number for the truncated store to continue replay. Alternatively, backfill missing data via the REST endpoints.

### Sending Commands
You can send commands to the bot directly over the WebSocket (e.g., `{ "action": "send_chat", "text": "Hello" }`). See [Controlling the Bot](/docs/meeting/control) for supported actions.

### Stream Limits
- Inbound frames larger than 32 KiB cause connection closure (code `1009`).
- Outbound buffer backup causes closure (code `1013`). Reconnect with your last durable cursors.

## Availability
The WebSocket stream is not covered by a stability or availability commitment. The REST polling endpoint is the supported method for transcript consumption.

## Related Resources
- [Session Events](/docs/meeting/events)
- [Join a Meeting](/docs/meeting/join-meeting)
- [Controlling the Bot](/docs/meeting/control)
- [Collect Results](/docs/meeting/collect-results)

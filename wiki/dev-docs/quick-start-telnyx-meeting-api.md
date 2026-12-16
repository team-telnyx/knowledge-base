---
title: 'Quick Start: Telnyx Meeting API'
summary: Send a Telnyx meeting bot to a real meeting URL to capture a transcript,
  summary, and action items. This guide covers creating a session, polling until the
  bot is active, long-polling the live transcript, and reading completed artifacts
  after the meeting ends.
sources:
- url: https://developers.telnyx.com/docs/meeting/quick-start
updated_at: 2026-12-15T16:14:38Z
---

# Quick Start: Telnyx Meeting API

Send a Telnyx meeting bot to a real meeting URL to capture a transcript, summary, and action items. This guide covers creating a session, polling until the bot is active, long-polling the live transcript, and reading completed artifacts after the meeting ends.

## Overview

Send the bot to a real meeting and get back a transcript, summary, and action items. All you need is a Telnyx API key and a meeting link. Use a unique `idempotency_key` and reuse it if you retry the same request. When the meeting ends or you delete the session, the transcript is finalized and the summary generates automatically if requested.

## Create a Meeting Session

Create a meeting session pointing at your meeting URL. Set `summarize_on_end` to `true` to attempt a `summary` artifact after the transcript is finalized, so a recap is ready without a second request. Note that `summarize_on_end` does not generate action items — request an `action_items` artifact separately. An empty transcript or a generation failure can result in no completed summary.

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "idempotency_key": "quick-start-2026-11-10",
    "bot_name": "Notetaker",
    "summarize_on_end": true
  }'
```

The response returns `201 Created` with the session `id` and an initial `status` of `joining`. The session also reports the detected `platform` (e.g., `google_meet`) and `recording` flag.

## Wait for the Bot to Join

The bot appears in the meeting lobby under its `bot_name`; admit it like any other participant. Poll the session until `status` is `active`:

```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f..."
```

A non-null `joined_at` is positive evidence that the bot became active. `admission_denied` is reserved for an explicit denial by the host; a never-admitted session can also end as plain `ended`, so do not infer attendance from `ended` alone. The full status lifecycle is documented on Join with a Meeting URL.

## Long-Poll the Live Transcript

While the meeting runs, long-poll the transcript endpoint. The `after` parameter is your cursor; `wait_seconds` holds the request open until a new segment arrives:

```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../transcript?after=0&wait_seconds=20"
```

Each response contains an array of transcript segments with fields including `seq`, `text`, `speaker_label`, `confidence`, `relative_ts`, and `occurred_at`. The `meta.next_after` value tells you where to continue. Repeat the call with `after` set to `meta.next_after` (the last `seq` you received). When an empty page returns `"next_after": null`, keep the cursor you already had — null is not a replacement cursor.

## Read Artifacts After the Meeting

When the meeting ends — or you `DELETE` the session to make the bot leave — the transcript is finalized and the summary generates. Read the artifacts:

```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/meeting_sessions/mtgsess_9b2f.../artifacts"
```

Poll until the artifact's `status` is `completed`, then read `content.text` for the recap. To get action items, `POST` to the same `artifacts` endpoint with `{"type": "action_items"}`. The finalized transcript stays available at the `transcript` endpoint. See Collect Results for details on transcripts, artifacts, and recording-media deletion.

## Related Documentation

- [Join a Meeting](join-a-meeting--part-1.md) — scheduling, calendar auto-join, and the session lifecycle
- Meeting MCP Server — run the Meeting workflow from an MCP-compatible AI agent
- Live Transcript — long polling and the WebSocket stream in depth
- [Controlling the Bot](controlling-the-bot.md) — make the bot speak, post to chat, and be interrupted
- Webhooks — push session events to your endpoint instead of polling

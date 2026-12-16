---
title: MCP Server
summary: The Telnyx Meeting MCP server provides AI agents with tools to join meetings,
  follow transcripts, interact in-room, collect results, and manage calendar auto-join
  through a stateless Streamable HTTP JSON-RPC 2.0 interface.
sources:
- url: https://developers.telnyx.com/docs/meeting/mcp
updated_at: 2026-12-15T16:14:10Z
---

# MCP Server

The Telnyx Meeting MCP server provides AI agents with tools to join meetings, follow transcripts, interact in-room, collect results, and manage calendar auto-join through a stateless Streamable HTTP JSON-RPC 2.0 interface.

## Endpoint and Authentication

Connect to `https://api.telnyx.com/v2/meeting_bot/mcp`. This is the product-specific Meeting MCP server, separate from the generic Telnyx API MCP endpoint at `https://api.telnyx.com/v2/mcp`.

The Meeting endpoint uses stateless Streamable HTTP. Send JSON-RPC 2.0 requests with these headers:

```text
Authorization: Bearer <TELNYX_API_KEY>
Content-Type: application/json
Accept: application/json, text/event-stream
```

Every request is independent. The server does not issue an `Mcp-Session-Id`, and clients must not depend on state from an earlier `initialize` request. Responses are currently JSON, while clients must still advertise support for both JSON and server-sent events in `Accept`.

## Configure an MCP Client

MCP client configuration formats vary. For clients that accept an `mcpServers` map and environment-variable interpolation, use:

```json
{
  "mcpServers": {
    "telnyx-meeting": {
      "url": "https://api.telnyx.com/v2/meeting_bot/mcp",
      "headers": {
        "Authorization": "Bearer ${TELNYX_API_KEY}"
      }
    }
  }
}
```

Set `TELNYX_API_KEY` in the environment that launches the client. If your client does not interpolate environment variables in JSON, use its secret or header configuration instead of storing an API key in a shared configuration file.

## Discover and Call Tools with curl

Export a [Telnyx API key](https://portal.telnyx.com/#/app/api-keys) before running the examples:

```bash
export TELNYX_API_KEY="<your-api-key>"
```

Initialize the MCP connection:

```bash
curl --fail-with-body --silent --show-error \
  --request POST \
  --url "https://api.telnyx.com/v2/meeting_bot/mcp" \
  --header "Authorization: Bearer $TELNYX_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": {"name": "curl", "version": "1.0.0"}
    }
  }'
```

Discover the current tool names, descriptions, and input schemas:

```bash
curl --fail-with-body --silent --show-error \
  --request POST \
  --url "https://api.telnyx.com/v2/meeting_bot/mcp" \
  --header "Authorization: Bearer $TELNYX_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\",\"params\":{}}"
```

Call the read-only `list_sessions` tool:

```bash
curl --fail-with-body --silent --show-error \
  --request POST \
  --url "https://api.telnyx.com/v2/meeting_bot/mcp" \
  --header "Authorization: Bearer $TELNYX_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {"name": "list_sessions", "arguments": {}}
  }'
```

Tool results contain one text content block whose `text` value is JSON. Check `result.isError` before parsing `result.content[0].text`: tool-level failures normally return HTTP `200` with `isError: true`, while authentication and transport failures use HTTP error statuses. JSON-RPC validation failures can instead use the top-level `error` field.

## Available Tools

The tools below cover the core Meeting workflow. Use `tools/list` as the source of truth for the advertised tools and their current input schemas.

### Meetings and History

- `join_meeting` -- create or schedule a meeting session
- `get_session` and `list_sessions` -- inspect one session or list sessions
- `update_session` -- change the join time or bot name of a scheduled session
- `get_transcript` and `get_events` -- read transcript segments and stored events
- `get_meeting` -- read the [meeting title, participant list, and join and leave events](/docs/meeting/meeting-details) for a session
- `leave_meeting` -- leave or cancel without deleting session history

### Recordings and Deletion

- `get_recordings` -- list recording download URLs
- `get_recording_status` -- read the full recordings response as one object: download URLs, the `recording_export` reference for Google Meet and Teams, and the `retention` outcome when the session has a [retention policy](/docs/meeting/recording#delete-recordings-automatically)
- `delete_recording_media` -- delete hosted recording media now
- `delete_transcript` -- [permanently delete the transcript](/docs/meeting/collect-results#delete-the-transcript) once it is final

`delete_recording_media` and `delete_transcript` are irreversible. Both are marked with the MCP `destructiveHint` annotation so clients can ask for confirmation first.

### In-meeting Actions and Artifacts

- `speak`, `stop_speaking`, and `send_chat` -- interact in an active meeting
- `create_artifact`, `get_artifact`, and `get_artifacts` -- generate and retrieve summaries, action items, decisions, topics, open questions, or a `custom` answer to a prompt of your own

### Calendar Auto-join

- `connect_calendar`, `list_calendar_connections`, `get_calendar_connection`, and `disconnect_calendar` -- manage calendar connections
- `set_calendar_policy` -- configure connection-level auto-join behavior
- `list_calendar_meetings` -- list meetings from a connected calendar
- `set_meeting_auto_join` -- override auto-join for one calendar meeting

## REST-only Capabilities

MCP covers the core Meeting workflow but does not expose every REST or streaming operation:

- The customer WebSocket stream is not exposed through MCP. Use the [Live Transcript](/docs/meeting/live-transcript) guide for long polling and WebSocket access.
- `join_meeting` accepts `assistant` with `id`, `audio_gate`, `dynamic_variables`, and `leave_on_end`. Use the REST API to enable an assistant avatar.
- Joins also accept `recording`, `recording_view`, `recording_screenshare_participants`, and `recording_retention`; Google Meet and Teams joins also accept `leave_policy` and `recording_export`. All joins accept an optional `idempotency_key` for safe retries. Read recording export status through `get_recording_status` or `get_session.recording_export`, and [download the exported object through Storage](/docs/meeting/recording#download-and-share).
- `camera_image` is not supported on Google Meet or Teams.

For these operations, use the [Meeting API reference](/api-reference/meeting-sessions/create-a-meeting-session) alongside MCP.

## Related

- [Meeting Quick Start](/docs/meeting/quick-start) -- complete the same core workflow with REST
- [Join a Meeting](/docs/meeting/join-meeting) -- scheduling, calendar auto-join, and lifecycle details
- [Controlling the Bot](/docs/meeting/control) -- speaking and chat over REST
- [Meeting Presence](/docs/meeting/presence) -- roster name, still images, and digital avatars
- [Collect Results](/docs/meeting/collect-results) -- transcripts and artifacts

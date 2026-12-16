---
title: 'Telnyx Reporting Tools: On-Demand Reports, Usage Reports API, and Session
  Analysis API'
summary: 'Telnyx provides three complementary reporting tools: On-Demand Reports for
  natural-language queries against usage data, the Usage Reports API for aggregated
  usage and cost by product and dimension, and the Session Analysis API for detailed
  per-session cost and event trees — especially valuable for AI-powered calls spanning
  multiple Telnyx products.'
sources:
- url: https://developers.telnyx.com/docs/reporting/on-demand-reports
- url: https://developers.telnyx.com/docs/reporting/session-analysis
- url: https://developers.telnyx.com/docs/reporting/usage-reports
updated_at: 2026-12-15T16:21:55Z
---

# Telnyx Reporting Tools: On-Demand Reports, Usage Reports API, and Session Analysis API

*Part 2 of 2 — see also: [Part 1](telnyx-reporting-tools-on-demand-reports-usage-reports-api-and-session-analysis-api--part-1.md)*

Telnyx provides three complementary reporting tools: On-Demand Reports for natural-language queries against usage data, the Usage Reports API for aggregated usage and cost by product and dimension, and the Session Analysis API for detailed per-session cost and event trees — especially valuable for AI-powered calls spanning multiple Telnyx products.

## Session Analysis API

Session Analysis gives a complete view of costs and events for any usage session — from a single inference call to complex multi-product AI conversations. It returns a full event tree with parent/child relationships and rollup costs.

### Core Concepts

- **Record types** identify the category of usage event for a Telnyx product (e.g., `ai-voice-assistant`, `inference`, `call-session`).
- **Sessions** are trees of related events; the root event is the primary event being analyzed, with child events representing related usage.
- **Relationships** connect events via `child_of` (parent → child) or `parent_of` (child → parent), defined through field mappings — `conversation_id` for AI linkages, `telnyx_session_id`/`call_session_id` for telephony.
- **Cost rollup** — each node has `event_cost` (individual) and `cumulative_cost` (event + all descendants). The root's cumulative cost equals total session cost.

### Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/v2/session_analysis/metadata` | All record types, relationships, query params |
| GET | `/v2/session_analysis/metadata/{record_type}` | Details for a specific record type |
| GET | `/v2/session_analysis/{record_type}/{event_id}` | Full session tree for an event |

**Choosing the root record type:**

- **Assistant calls with a carrier leg** — Root at `call-session` with the carrier leg's `call_session_id` (the Call Control `telnyx_session_id`). Returns call control, SIP trunking, recording, and the AI assistant subtree.
- **Assistant conversations without a carrier leg** — For WebSocket conversations or conversations without `call_session_id`, root at `ai-voice-assistant` using the `conversation_id`. Query the carrier leg separately via `call-session` when one exists.

**Query parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `include_children` | boolean | `true` | Include child events |
| `max_depth` | integer | `2` | Maximum traversal depth (1-5) |
| `expand` | string | `record` | `record` (full data) or `none` |
| `date_time` | ISO 8601 | — | Narrow index selection |

### Response Structure

Top-level fields: `session_id`, `cost` (`total`, `currency`), `root` (EventNode tree), `meta` (`event_count`, `products`).

Each EventNode: `id`, `product`, `event_name`, `relationship`, `cost` (`event_cost`, `cumulative_cost`), `links` (`self`, `records`), `record`, and `children` array.

The `relationship` object on child events specifies `type` (`child_of` or `parent_of`) and `via` (`local_field`/`parent_field`) linking method.

### Example: AI Voice Assistant Session

Querying `GET /v2/session_analysis/call-session/{call_session_id}?max_depth=5&include_children=true` returns:

```
call-session: $0.0000 / $0.2128
├── recording: $0.0051 / $0.0051
├── webrtc: $0.0052 / $0.0052
├── sip-trunking: $0.0052 / $0.0052
└── call-control: $0.0052 / $0.1973
    └── ai-voice-assistant: $0.1800 / $0.1921
        ├── inference: $0.0010
        ├── inference: $0.0015
        ├── inference: $0.0029
        ├── inference: $0.0033
        └── inference: $0.0034
```

Total: $0.2128 across 11 events (~152 seconds), spanning siptrunking-cdrs, recording-cdrs, webrtc-cdrs, callcontrol-cdrs, ai-voice-assistant, and inference.

**Key observations:**

- `call-session` root has $0.00 event cost — it's a container, not a billable event.
- `ai-voice-assistant` ($0.18, at $0.06/min for 3 minutes) is the dominant cost; its cumulative cost includes 5 inference events.
- Each `inference` event represents one LLM call per assistant turn.
- `call-control` cumulative ($0.1973) exceeds event cost ($0.0052) by the AI assistant subtree rolling up underneath.
- `recording`, `webrtc`, and `sip-trunking` are leaf nodes — event cost equals cumulative cost.

### AI Cost Structure Layers

| Layer | Record Type | Billed For |
|---|---|---|
| AI Assistant | `ai-voice-assistant` | Time-based (per minute) |
| LLM Inference | `inference` | Per-turn (each LLM call) |
| Call Control | `call-control` | Time-based (per minute) |
| Transport | `sip-trunking`, `webrtc` | Time-based (per minute) |
| Add-ons | `recording`, `speech-to-text`, `text-to-speech` | Per-use or per-minute |

### Analyzing by Conversation ID

- **With a carrier leg:** The `call-session` tree already contains the AI assistant subtree; use `max_depth=3` or higher to reach inference events.
- **Without a carrier leg:** Root at `ai-voice-assistant` with the `conversation_id`:
  ```
  GET /v2/session_analysis/ai-voice-assistant/{conversation_id}?include_children=true
  ```
  The `cost.total` is the full conversation cost; each `inference` child names the model and its token counts.

Retrieve the carrier leg separately via `GET /v2/session_analysis/call-session/{call_session_id}?max_depth=3`. The two queries don't overlap — the carrier-leg tree contains no `ai-voice-assistant` node, and the assistant tree contains no carrier-leg records. Add both `cost.total` values for the combined cost.

For conversations without a carrier leg, also check remaining billing rows (e.g., `media-streaming`) via the [Detail Records API](https://api-reference/detail-records/search-detail-records), as some record types join through a `call-control` parent and appear in neither tree.

### Common Use Cases

- **Debugging high-cost AI sessions** — Query with `max_depth=5`, check `meta.products`, compare `event_cost` across children.
- **Finding related events** — Use `relationship.via` for field linkages.
- **Exporting for analysis** — Use `expand=none` for tree structure only, or parse specific fields from full records.

### Best Practices

**Performance:**
- Provide `date_time` when known — narrows index search, improves response time.
- Use appropriate `max_depth` — start with `2`, increase only if needed. AI sessions with inference need `max_depth=4` or `5`.
- Use `expand=none` if you only need cost rollups.

**Querying:**
- Start from the event that anchors the usage (see [Endpoints](#endpoints) for root selection).
- Check metadata first — `/metadata/{record_type}` shows expected children and recommended depth.
- Use `links.records` for underlying detail records.

### Error Handling

| Status Code | Meaning | Action |
|---|---|---|
| 400 | Invalid parameters | Check `record_type` spelling, `event_id` format |
| 403 | Forbidden | Verify API key has access to user's data |
| 404 | Event not found | Event may not exist, or `date_time` is incorrect |
| 500 | Internal error | Retry with exponential backoff |

### Record Types Reference

**AI & Voice:** `ai-voice-assistant`, `inference`, `inference-speech-to-text`, `inference-text-to-speech`, `summarization`, `embedding`, `speech-to-text`, `text-to-speech`, `amd`, `noise-suppression`

**Voice & Telephony:** `call-session`, `call-control`, `sip-trunking`, `webrtc`

**Media & Storage:** `recording`, `media_storage`, `media-streaming`, `forking`

**Conferencing:** `conference`, `conference-participant`

**Messaging:** `message`

**Video:** `room-session-event`, `room-session-participant-event`, `room-session-recording-event`, `room-session-composition-event`

**Other:** `verify`, `fax-api`, `branded-calling`, `siprec-client`, `sim_card_usage`, `customer-service-record`

Full reference with descriptions and common children in the [source](https://developers.telnyx.com/docs/reporting/session-analysis).

## Choosing the Right Tool

- **On-Demand Reports** — Quick, natural-language access to aggregated usage trends and spend via the Mission Control Portal.
- **Usage Reports API** — Programmatic, automated access to aggregated usage and cost for integration into internal systems or dashboards.
- **Session Analysis API** — Full event tree and cost breakdown for a specific session — especially AI-powered calls spanning multiple Telnyx products.

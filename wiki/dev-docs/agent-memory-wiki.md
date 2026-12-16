---
title: Agent Memory Wiki
summary: Agent Memory is a Telnyx service that lets applications persist facts about
  users, callers, or agents across conversations. Memories are written to profiles
  grouped within namespaces, isolated per organization, and are extracted from sessions
  or stored verbatim as facts.
sources:
- url: https://developers.telnyx.com/docs/agent-memory
- url: https://developers.telnyx.com/docs/agent-memory/deleting
- url: https://developers.telnyx.com/docs/agent-memory/isolation
- url: https://developers.telnyx.com/docs/agent-memory/namespace-settings
- url: https://developers.telnyx.com/docs/agent-memory/recall
- url: https://developers.telnyx.com/docs/agent-memory/sources
- url: https://developers.telnyx.com/docs/agent-memory/writing
updated_at: 2026-12-15T16:33:00Z
---

# Agent Memory Wiki

Agent Memory is a Telnyx service that lets applications persist facts about users, callers, or agents across conversations. Memories are written to profiles grouped within namespaces, isolated per organization, and are extracted from sessions or stored verbatim as facts.

## Overview

Agent Memory stores facts learned during conversations so an agent doesn't repeat itself across calls. Memories persist per **profile** — a customer, caller, or agent you identify — and are organized within **namespaces**, isolated per organization. Every endpoint lives under `https://api.telnyx.com/v2/ai/memory`.

## Isolation Levels

Memories are separated at three levels:

- **Organization** — the tenancy boundary, taken from your API key. A profile only resolves inside your own organization.
- **Namespace** — a hard wall between your own applications or environments. Up to **3 namespaces** per organization (including `default`), created with `POST /namespaces` and deleted with `DELETE /namespaces/{ns}`. `default` cannot be deleted and is auto-created on first use.
- **Profile** — a soft separation inside a namespace, identified by a free-form `profile_id` (e.g. `caller:+13128675309`). Profiles appear on first write.

Layered memory (user, team, org) requires one recall per layer with manual merging.

## Writing Memories

Two verbs write memories, both returning `202 Accepted` with an `operation_id` and `source_id`:

- **Ingest a session**: `POST /namespaces/{ns}/profiles/{id}/ingest?session_id=...` — submits a conversation transcript; the service extracts facts. The body is stored verbatim.
- **Remember a fact**: `POST /namespaces/{ns}/profiles/{id}/remember` — stores one fact exactly as written.

Both are safe to retry: re-ingesting the same `session_id` or re-sending the same `text` is idempotent. Writes are asynchronous — poll `GET /namespaces/{ns}/operations/{operation_id}` until `status` is `completed`, `failed`, or `cancelled`.

## Recalling Memories

Two read shapes:

- **Ask a question**: `POST /namespaces/{ns}/profiles/{id}/recall` with `query` (1–4096 chars) and optional `top_k` (1–100). Returns ranked facts — build on rank order, not on `score`.
- **Read a profile whole**: `GET /namespaces/{ns}/profiles/{id}/summary` returns a precomputed summary card. `text` is `null` on first read if none exists yet — guard before templating into prompts.

List all memories: `GET /namespaces/{ns}/profiles/{id}/memories`, pageable with `page[number]` and `page[size]`. A profile appears in `GET /namespaces/{ns}/profiles` only once its first memory is extracted.

## Sources

A **source** is what a profile stored — one ingested session or remembered fact. List sources with `GET /namespaces/{ns}/profiles/{id}/sources`, find one by session with `?session_id=`, or read content with `GET .../sources/{source_id}`.

Trace any memory back to its origin: `GET .../memories/{memory_id}` shows `source_id` (for extracted facts) or `derived_from` (for composed memories).

## Forgetting

Two deletion paths, both returning reports:

- **Forget a profile**: `DELETE /namespaces/{ns}/profiles/{id}` — erases all memories and the summary. This route takes no parameters; a stray `session_id` is ignored, not refused.
- **Forget one session**: `DELETE .../profiles/{id}/sources/{source_id}` — removes one source and its derived memories, leaving the rest intact.

Deleted data is truly gone — no tombstones, no undo. Profile and source ids are reusable after deletion.

## Namespace Settings

`GET/PATCH /namespaces/{ns}/settings` configures **summary instructions** — free-form guidance steering how summary cards read. Limited to 2000 characters; longer notes are refused. Changes apply in the background via a rate-limited sweep.

Preview instructions without saving via `POST .../profiles/{id}/summary/preview` with `instructions`. Returns `text` that may be `null`, and does not alter stored state.

## Related Pages

- Isolation
- Writing Memories
- Recalling Memories
- Sources
- Forgetting
- Namespace Settings

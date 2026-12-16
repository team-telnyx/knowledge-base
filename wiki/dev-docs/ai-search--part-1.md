---
title: AI Search
summary: AI Search is a managed, retrieval-only search service over the data your
  Telnyx account already holds. Create a collection, attach sources such as voice,
  WhatsApp, email, meetings, messaging, and soon Storage buckets, then query them
  with natural language through a single GET API. Telnyx handles embedding, indexing,
  and ranking; your application brings the LLM for generation.
sources:
- url: https://developers.telnyx.com/docs/ai-search
- url: https://developers.telnyx.com/docs/ai-search/errors
- url: https://developers.telnyx.com/docs/ai-search/get-started
- url: https://developers.telnyx.com/docs/ai-search/how-it-works
- url: https://developers.telnyx.com/docs/ai-search/manage-collections
- url: https://developers.telnyx.com/docs/ai-search/search-modes
- url: https://developers.telnyx.com/docs/ai-search/searching
- url: https://developers.telnyx.com/docs/ai-search/settings
- url: https://developers.telnyx.com/docs/ai-search/sources
- url: https://developers.telnyx.com/docs/ai-search/sources/bucket
- url: https://developers.telnyx.com/docs/ai-search/sources/email
- url: https://developers.telnyx.com/docs/ai-search/sources/meeting
- url: https://developers.telnyx.com/docs/ai-search/sources/messaging
- url: https://developers.telnyx.com/docs/ai-search/sources/voice
- url: https://developers.telnyx.com/docs/ai-search/sources/whatsapp
updated_at: 2026-12-15T16:39:08Z
---

# AI Search

*Part 1 of 2 — see also: [Part 2](ai-search--part-2.md)*

AI Search is a managed, retrieval-only search service over the data your Telnyx account already holds. Create a collection, attach sources such as voice, WhatsApp, email, meetings, messaging, and soon Storage buckets, then query them with natural language through a single GET API. Telnyx handles embedding, indexing, and ranking; your application brings the LLM for generation.

## Overview

AI Search is a managed search service over data already held in your Telnyx account. Create a **collection**, attach sources, and query them with natural language via one retrieval API. Telnyx handles embedding, indexing, and ranking. Voice calls, meetings, messaging, email, and WhatsApp conversations are searchable today; stored bucket documents are coming soon.

It is retrieval-only by design: every search returns scored, source-attributed chunks ready to ground any LLM. Generation belongs to your application — bring your own model.

## How It Works

1. **Create a collection** — a named container with retrieval settings. Creation is instant: a collection is a pointer, not a copy.
2. **Attach sources** — mix voice, meeting, messaging, email, and bucket sources in one collection.
3. **Configure settings** — retrieval mode and result count, with per-request overrides.
4. **Search** — one GET returns ranked chunks with scores, metadata, and source attribution.

For the pipeline behind this — and how AI Search relates to the lower-level embeddings APIs — see How AI Search Works.

## Sources

A collection can include any combination of these source types:

| Source type | What it indexes |
| --- | --- |
| `voice` | Voice call transcriptions for the account |
| `whatsapp` | WhatsApp conversations for the account |
| `email` | Email history for the account |
| `meeting_bot` | Meeting transcriptions for the account |
| `message` | Messaging history for the account |
| `bucket` (coming soon) | Files in one specific Telnyx Storage bucket |

Voice sources index what conversation persistence has stored for the account — new calls become searchable minutes after they end. Other sources have their own ingestion prerequisites — see each source's page.

## Get Started

Create a collection, attach your voice call transcriptions as a source, and search them with natural language. This quickstart uses the REST API.

### Prerequisites

- A Telnyx API key from the [portal](https://portal.telnyx.com/#/api-keys). Export it:

```bash
export TELNYX_API_KEY="KEY..."
```

- Content to search. The `voice` source indexes your account's persisted voice call transcriptions — see Sources/voice to enable persistence.

### Create a Collection

```bash
curl -X POST https://api.telnyx.com/v2/ai/collections \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"Support search","description":"Searchable support call transcripts","sources":[{"source_type":"voice"}]}'
```

Returns the collection `uuid` (management API) and `slug` (search API). Default settings: `top_k=5`, `retrieval_type=vector`.

### Add Another Source

```bash
curl -X POST https://api.telnyx.com/v2/ai/collections/{uuid}/sources \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_type":"whatsapp"}'
```

### Search

```bash
curl -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/ai/knowledge/collections/{slug}/documents?query=did+we+promise+a+refund"
```

Each result is a scored chunk with text, `record_id`, `record_type`, timestamps, `metadata`, and `score`.

## Collections

A collection is the core resource — a named container for data sources with its own retrieval settings. Management operations address a collection by `uuid`; search addresses it by `slug`.

### Create

`name` is required. `slug` is derived from `name` when omitted and must be unique per organization. Pass `sources` to search across them at creation. `settings` is optional; defaults apply (`top_k=5`, `retrieval_type=vector`).

```bash
curl -X POST https://api.telnyx.com/v2/ai/collections \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"...","description":"...","sources":[{"source_type":"voice"},{"source_type":"whatsapp"}],"settings":{"retrieval":{"top_k":10,"retrieval_type":"vector"}}}'
```

Returns `201 Created`. Slug conflicts return `409` with code `collection_slug_taken`.

### List

`GET /v2/ai/collections` returns the V2 `data` + `meta` envelope. Pagination via `page[number]`/`page[size]` (default 20, max 100).

### Retrieve

By UUID: `GET /v2/ai/collections/{uuid}`. By slug: `GET /v2/ai/collections/slug/{slug}`. `404` if not found.

### Update

`PATCH` updates `name` and `description` only. Partial; omitted fields untouched. `slug` is immutable; renaming does not regenerate it. Sources and settings have their own subresources.

### Delete

Soft delete. Sets `deleted_at` and `status=deleted`. The slug is freed immediately. Underlying Telnyx data is never modified. Returns `204 No Content`.

## Sources Management

Sources are managed through dedicated endpoints — never through collection PATCH.

### Add One Source

`POST /v2/ai/collections/{uuid}/sources` adds a single source.

```bash
curl -X POST https://api.telnyx.com/v2/ai/collections/{uuid}/sources \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_type":"voice"}'
```

### Replace All Sources

`PUT /v2/ai/collections/{uuid}/sources` replaces the complete list. Reconciled by logical identity. Retained sources are not reindexed. Dropped sources are detached from this collection only.

### List Sources

`GET /v2/ai/collections/{uuid}/sources`.

### Remove One Source

`DELETE /v2/ai/collections/{uuid}/sources/{source_id}`. Detaches only; never deletes underlying data. Returns `204 No Content`.

## Source Types

### Voice

Indexes persisted voice call transcriptions. Enable `conversation_persistence` on each SIP connection whose calls you want indexed:

```bash
curl -X PATCH https://api.telnyx.com/v2/credential_connections/{id} \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"conversation_persistence":true}'
```

Supported on credential, IP, and FQDN connections.

### WhatsApp

Indexes WhatsApp conversations from the [WhatsApp Business API](https://developers.telnyx.com/docs/messaging/whatsapp/quickstart). Nothing to enable on the source itself.

### Email

Indexes email history from the [Telnyx Email API](https://developers.telnyx.com/docs/messaging/email/overview).

### Meeting

Indexes meeting transcriptions from [Telnyx Meeting](https://developers.telnyx.com/docs/meeting). Point the bot at Google Meet, Zoom, Teams, or Webex. Transcripts become searchable minutes after a meeting ends.

### Message

Indexes messaging history from [Telnyx Messaging](https://developers.telnyx.com/docs/messaging/messages/configuration-and-usage).

### Bucket (Coming Soon)

Indexes files in one Telnyx Storage bucket. Requires `bucket_id`:

```bash
curl -X POST https://api.telnyx.com/v2/ai/collections/{uuid}/sources \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_type":"bucket","bucket_id":"policy-docs"}'
```

Omitting `bucket_id` returns `422` with code `invalid_source_configuration`.

## Settings

Settings hold the collection's default retrieval configuration in their own subresource. Accessed at `/v2/ai/collections/{uuid}/settings`.

| Field | Type | Values | Default |
| --- | --- | --- | --- |
| `top_k` | integer | 1—50 | 5 |
| `retrieval_type` | string | `vector`, `hybrid` (`keyword` coming soon) | `vector` |

`top_k` can be overridden per request at search time. `retrieval_type` cannot — a per-request value is accepted but ignored.

### Get

`GET /v2/ai/collections/{uuid}/settings`.

### Replace

`PUT` replaces the entire settings object. Omitted keys reset to defaults.

### Merge

`PATCH` does a partial merge at the `retrieval` key.

### Validation

- `keyword` retrieval_type: rejected with `422 unsupported_retrieval_type`.
- `hybrid` retrieval_type: accepted but not yet searchable.
- `top_k` outside 1—50: `422 invalid_top_k`.
- Unrecognized fields: `400`.

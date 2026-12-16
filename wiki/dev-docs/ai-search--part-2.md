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

*Part 2 of 2 — see also: [Part 1](ai-search--part-1.md)*

AI Search is a managed, retrieval-only search service over the data your Telnyx account already holds. Create a collection, attach sources such as voice, WhatsApp, email, meetings, messaging, and soon Storage buckets, then query them with natural language through a single GET API. Telnyx handles embedding, indexing, and ranking; your application brings the LLM for generation.

## Search Modes

A collection's `retrieval_type` selects how queries are matched.

### Vector (Available)

The query is embedded into a vector and compared against chunks by nearest-neighbor similarity. Matches on meaning — wording can differ. Best for natural-language questions. Default mode.

### Keyword (Coming Soon)

Classic lexical search (BM25). Matches on exact tokens. Best for identifiers, error codes, SKUs, and names.

### Hybrid (Coming Soon)

Runs vector and keyword in parallel and fuses results. Best for mixed or unpredictable queries.

## Searching

`GET /v2/ai/knowledge/collections/{slug}/documents` — a GET on the documents sub-resource with the query as a parameter.

### Query Parameters

| Param | Required | Meaning |
| --- | --- | --- |
| `query` | optional | Relevance query. Omitted = catalog listing (date desc). Present = relevance-ranked. |
| `top_k` | optional | Override default. 1—50; outside range rejected with `422`. |
| `sources` | optional | Narrow to subset of source types, comma-separated. |
| `filter[field][op]` | optional | Field filtering. See below. |
| `page[number]` / `page[size]` | optional | Bracket pagination. |
| `retrieval_type` | optional | Reserved for hybrid/keyword (coming soon). |

### Field Filters

Operators: `eq`, `in`, `gte`, `gt`, `lte`, `lt`, `contains`. Multiple filters AND together.

Top-level fields: `record_type`, `record_id`, `user_id`, `record_created_at`, `ingested_at`, plus `metadata.*` (bare key). `region` and `score` are not filterable — `400`.

For vector search, filters are applied pre-kNN.

### Reconstructing a Document

Omit `query` and filter by `record_id` to retrieve all chunks of one record:

```bash
curl --globoff -H "Authorization: Bearer $TELNYX_API_KEY" \
  "https://api.telnyx.com/v2/ai/knowledge/collections/{slug}/documents?filter[record_id][eq]=rec_123&top_k=50&page[size]=50"
```

Each chunk carries `chunk_index` and `chunk_total`. Order by `chunk_index` ascending to reassemble.

Note: `page[size]` is echoed in `meta` but does not limit the array length — `top_k` governs that. Deduplicate by `id` if a fan-out search returns the same chunk across regions.

Use `--globoff` when copying curl examples with bracketed keys.

## Errors

AI Search returns failures in the standard Telnyx **plural error envelope** — branch on `errors[].code` and read `detail`.

Error code style depends on the operation:

- **Collection management** (create, retrieve, update, delete, sources subresource, settings subresource): **mixed**. Specific failures use **string codes** — `collection_not_found`, `collection_slug_taken`, `source_already_exists`, `invalid_source_type`, `invalid_top_k`, etc. (often with `meta.pointer`). Shared malformed (`10015`) and auth (`10009`) failures use general **numeric codes**.
- **Search** (documents endpoint): **general numeric codes** — `10005`, `10027`, `10015`.

### Collection Management Errors

| Code | HTTP | When | Action |
| --- | --- | --- | --- |
| `collection_not_found` | 404 | No collection with that uuid/slug for the account. | Verify the id and account. |
| `source_not_found` | 404 | No source with that id on the collection. | List and use an existing id. |
| `collection_slug_taken` | 409 | Create with an existing slug. | Choose a unique slug. |
| `source_already_exists` | 409 | Same source appears twice. | Remove existing or attach differently. |
| `name_required` | 422 | `name` missing or blank. | Send a non-empty name. |
| `reserved_collection_slug` | 422 | Slug is reserved. | Send a different slug/name. |
| `invalid_source_configuration` | 422 | Bucket source missing `bucket_id`. | Supply bucket_id. |
| `invalid_source_type` | 422 | Source_type outside enum. | Use voice, email, whatsapp, meeting_bot, message, or bucket. |
| `unsupported_retrieval_type` | 422 | retrieval_type not vector or hybrid. | Set vector. |
| `invalid_top_k` | 422 | top_k outside 1—50. | Use 1—50. |
| `10015` | 400 | Malformed request or validation failure. | Correct request per detail. |
| `10009` | 401 | Missing/invalid auth. | Send bearer token. |

### Search Errors

| Code | HTTP | When | Action |
| --- | --- | --- | --- |
| `10005` | 404 | No collection with that slug. | Verify the slug. |
| `10027` | 422 | Collection has no searchable sources. | Attach a searchable source. |
| `10015` | 400 | Malformed request (e.g., filter on non-filterable field). | Correct parameter per detail. |
| `409` | 409 | retrieval_type is hybrid but not enabled. | Set retrieval_type to vector. |
| `503` | 503 | Backend temporarily unavailable. | Retry with backoff. |

### Framework-Level Rejections

Not every failure uses the JSON envelope:

- Unknown key in a settings request: raw `400` as `text/plain`.
- Wrong `Content-Type`: bare `415` with empty body.

Check the response status and `Content-Type` before parsing `errors[]`.

## How Indexing and Querying Work

### Indexing

1. **Ingest** — a data source is enabled for indexing. Voice flows in as calls end, controlled by conversation persistence.
2. **Chunk** — each record is split into chunks sized for retrieval. Chunks carry `chunk_index` and `chunk_total` for reassembly.
3. **Embed** — each chunk becomes a vector stored alongside metadata (`record_id`, timestamps, origin fields).

New calls are searchable minutes after they end. No sync schedules to manage.

### Querying

1. Resolve the collection — sources and settings looked up by slug; per-request params override settings.
2. Embed the query with the same model family used at indexing.
3. Apply filters pre-kNN to narrow candidates without distorting scores.
4. Fan out across all searchable sources and regions.
5. Merge per-source/region results into one list ranked by score, capped at `top_k`.
6. Return chunks with text, score, and source metadata. Generation belongs to your application.

The whole fan-out counts as one billable search event.

## A Collection Is a Pointer

Creating a collection only writes configuration rows — it does not copy, move, or re-embed content. This means:

- Creation is instant; a new collection over already-indexed sources is immediately searchable.
- Removing a source or deleting a collection drops only collection-scoped artifacts. Underlying Telnyx data is never modified.
- The same source can back many collections at no extra indexing cost.

## AI Search vs. the Embeddings APIs

| | AI Search | Embeddings API |
| --- | --- | --- |
| What it is | Managed search product over your Telnyx data | Bucket-level embedding primitives you compose | 
| You give it | Sources (voice, meetings, messaging, email, WhatsApp; buckets coming soon) | One Storage bucket per request |
| Scope of a query | Every source in the collection, merged and ranked | A single embedded bucket |
| Ingestion | Continuous, owned by each source system | You trigger embedding per bucket |
| Query surface | GET /v2/ai/knowledge/collections/{slug}/documents | POST /v2/ai/embeddings/similarity-search |
| Grounded chat | Bring your own LLM over search results | retrieval tool on chat completions |
| Best when | Searching account conversations | You need direct control of one bucket's embeddings |

Start with AI Search. Reach for the embeddings APIs when you need the primitive.

## Billing

Each ranked search (a request with a `query` parameter) counts as one billable search event. Browsing documents without a query (catalog listing) is free. See [Pricing](https://developers.telnyx.com/docs/inference/embedding-rag/pricing) for rates.

## Related Pages

- How AI Search Works
- Get Started
- Collections
- Sources
- Search Modes
- Settings
- Searching
- Errors

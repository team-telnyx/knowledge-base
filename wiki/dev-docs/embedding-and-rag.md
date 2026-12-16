---
title: Embedding and RAG
summary: Embedding and retrieval-augmented generation (RAG) on Telnyx turn text into
  numeric vectors and use them to search your own content before generating responses,
  combining managed AI Search collections over Telnyx communications data with lower-level
  embedding primitives for custom workflows. Pricing is metered on indexed characters,
  stored data, and ranked search events, with the first 10,000 searches per month
  free across both API surfaces.
sources:
- url: https://developers.telnyx.com/docs/inference/embedding-rag
- url: https://developers.telnyx.com/docs/inference/embedding-rag/pricing
updated_at: 2026-12-15T16:09:53Z
---

# Embedding and RAG

Embedding and retrieval-augmented generation (RAG) on Telnyx turn text into numeric vectors and use them to search your own content before generating responses, combining managed AI Search collections over Telnyx communications data with lower-level embedding primitives for custom workflows. Pricing is metered on indexed characters, stored data, and ranked search events, with the first 10,000 searches per month free across both API surfaces.

## What Is Embedding & RAG?

**Embedding** converts text into numeric vectors that capture meaning. Two pieces of text with similar meaning produce similar vectors, even when the exact words differ, enabling search by concept rather than by keyword.

**Retrieval-augmented generation (RAG)** uses embeddings at query time. When a user asks a question, the system:

1. Embeds the query into a vector
2. Searches indexed content for the most relevant chunks
3. Passes those chunks as context to a language model
4. The model generates a response grounded in your data

The result is answers that reference your actual content -- call transcripts, documents, messages -- rather than guessing from training data.

## What’s Available

- Telnyx's managed RAG product. Create searchable collections over your Telnyx communications data and query them with one retrieval API.
- Search persisted conversation records directly -- the same indexed history that backs AI Search's conversation sources.
- Lower-level primitives: embed documents in a Telnyx Storage bucket and run similarity search or clustering over them yourself.
- Rates for embedding, storage, and search events.

Start with [AI Search](/docs/ai-search) -- it manages chunking, embedding, indexing, and ranking for you. Reach for the [embeddings APIs](/docs/inference/embeddings) when you need the primitives directly; [How AI Search Works](/docs/ai-search/how-it-works) compares the two.

These primitives can be used with AI Assistants, custom agent runtimes, or your own application code.

## Pricing Overview

Pricing is broken down by feature. **Search** pricing covers collection management, embedding, storage, and search events. **Embedding** pricing covers document embedding and storage for use with RAG workflows.

| Feature | Embed and Persist | Storage | Search/Similarity Search | Catalog Listing |
| --- | --- | --- | --- | --- |
| Rate | `$0.0015 / 1K characters` | `$0.60 / GiB-month` | `$0.003 / search` | Free |
| Notes | Billed once on input content characters when indexed | | First 10,000 searches per month free | Browsing a collection without `query` is not billed |

Full rate tables, per-endpoint details, and the latest figures are published at [https://developers.telnyx.com/docs/inference/embedding-rag/pricing](https://developers.telnyx.com/docs/inference/embedding-rag/pricing).

## How Billing Works

### Embed and Persist

Content is billed once when it is first indexed. A source is indexed when its content is first ingested for search; once indexed, the same source can be added to any number of collections at no additional cost. You are not billed for a source simply because it is part of a collection. Billing covers the input content characters.

When you embed documents in a Telnyx Storage bucket instead, the content is processed into sections and each section is embedded into a vector. You are also billed once on the input content characters.

### Search Events

A **search event** is a single `GET /v2/ai/knowledge/collections/{slug}/documents` request that includes a `query` parameter. Each ranked search counts as one billable event, regardless of the `top_k` value or the number of results returned. The first 10,000 searches per month are free.

In the Storage-bucket embedding workflow, a **similarity search** request retrieves the most relevant document sections for a given query, and each search counts as one billable event. The first 10,000 searches per month are free.

Requests without a `query` parameter (catalog listings) are free -- they return documents sorted by date without ranking, and are not counted as search events.

### Multi-Region Fan-Out

When a collection's sources are stored across multiple regions, a search query fans out to all relevant regions in parallel. Each region retrieves its matching results independently, and the results are merged into a single ranked list by score. The user does not see or control which regions are searched -- the fan-out and merge happen automatically.

Despite querying multiple regions, the entire fan-out counts as **one** billable search event, not one per region. The multi-region behavior does not increase the cost of a search. Region selection is automatic; there is no region parameter on search requests.

## Examples

**Search collection** with 10,000 characters of indexed content and one search within the free tier:

| Line Item | Calculation | Price |
| --- | --- | --- |
| Embed and persist | 10K characters × $0.0015 | $0.015 |
| Storage | ~10 KB × $0.60 / GiB-month | ~$0.000006 |
| One search | Included in first 10,000 searches / month | $0.00 |
| **Total** | | **~$0.015** |

**Storage bucket** with 50,000 characters of document content and 100 searches in a month:

| Line Item | Calculation | Price |
| --- | --- | --- |
| Embed and persist | 50K characters × $0.0015 | $0.075 |
| Storage | ~50 KB × $0.60 / GiB-month | ~$0.00003 |
| 100 searches | Included in first 10,000 searches / month | $0.00 |
| **Total** | | **~$0.075** |

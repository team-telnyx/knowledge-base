---
title: Telnyx Web Search API
summary: 'The Telnyx Web Search API gives applications live web access through three
  structured, JSON-returning endpoints: Web Search for ranked results, Content Retrieval
  for clean page content, and Research for synthesized answers with citations. All
  responses are LLM-ready tool output, authenticated with a Bearer API key.'
sources:
- url: https://developers.telnyx.com/docs/web-search
- url: https://developers.telnyx.com/docs/web-search/contents
- url: https://developers.telnyx.com/docs/web-search/getting-started
- url: https://developers.telnyx.com/docs/web-search/research
- url: https://developers.telnyx.com/docs/web-search/web-search
updated_at: 2026-12-15T16:26:33Z
---

# Telnyx Web Search API

The Telnyx Web Search API gives applications live web access through three structured, JSON-returning endpoints: Web Search for ranked results, Content Retrieval for clean page content, and Research for synthesized answers with citations. All responses are LLM-ready tool output, authenticated with a Bearer API key.

## Overview

Web Search exposes live web access through one API surface with three endpoints:

| Capability | Endpoint | Returns |
| --- | --- | --- |
| Web Search | `POST /web_search` | Ranked results with titles, descriptions, and snippets |
| Content Retrieval | `POST /web_search/contents` | Clean HTML or Markdown for up to 20 URLs per request |
| Research | `POST /web_search/research` | A synthesized answer with citations, synchronous or background |

Every response is structured JSON intended to be fed directly to a model or agent as tool output.

## Authentication and Quick Start

Obtain an API key from the [Telnyx portal](https://portal.telnyx.com/#/api-keys) and set it as `TELNYX_API_KEY`. All endpoints live under `https://api.telnyx.com/v2` and expect a `Bearer` token plus `Content-Type: application/json`.

```bash
curl -X POST https://api.telnyx.com/v2/web_search \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "query": "telnyx voice api", "count": 2 }'
```

```json
{ "data": { "results": { "web": [ { "url": "https://telnyx.com/products/voice-api", "title": "Voice API on the Carrier Network | Telnyx", "description": "Programmable voice on infrastructure Telnyx owns.", "snippets": ["..."], "thumbnail_url": "https://telnyx.com/static/thumbnail/voice-api.png" } ] } } }
```

Results come back ranked as `title`, `url`, `description`, and `snippets`, ready for model consumption.

## Web Search

`POST /web_search` returns ranked, LLM-ready results. The [`web-search` reference](https://developers.telnyx.com/docs/web-search/web-search) documents behavior beyond what here is summarized.

- **Domain filters** — `include_domains` and `exclude_domains` take bare hostnames (up to 50 each) and are mutually exclusive; sending both is rejected.
- **Freshness** — `freshness` is a free-form window of up to 20 characters, not an enum. `day`, `week`, `month`, and `year` are the reliable values; unrecognized values pass through to the search index and typically return unfiltered results rather than erroring.
- **Live crawling** — `livecrawl: true` fetches pages at query time for fresh content. This is slower and more likely to trigger `504` timeouts; on timeout, retry with `livecrawl: false`.
- **News results** — `data.results.news` appears only when the query surfaces news. Expect the key to be absent (not an empty array) for most queries.

## Content Retrieval

`POST /web_search/contents` turns up to 20 URLs into clean, model-ready content in a single request. Every result carries `url`, and `title` whenever the page exposes one.

```bash
curl -X POST https://api.telnyx.com/v2/web_search/contents \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://en.wikipedia.org/wiki/Telnyx"], "formats": ["markdown"] }'
```

```json
{ "data": { "results": [ { "url": "https://en.wikipedia.org/wiki/Telnyx", "title": "Telnyx - Wikipedia", "markdown": "[Jump to content](https://en.wikipedia.org/wiki/Telnyx#bodyContent)\n\nFrom Wikipedia..." } ] } }
```

Format behavior is best-effort per URL and per cache state:

- With `formats` omitted, `html` and `metadata` are the defaults.
- Requesting `markdown` does not suppress `html`: a freshly crawled page may return both, while cached content returns exactly the requested formats. If only `markdown` is needed, ignore the `html` field.
- `metadata.site_name` is frequently an empty string; rely on `title` instead.

### Caching

Content is served from a crawl cache when possible: cached responses return in well under a second, while fresh crawls take one to a few seconds per URL. `max_age` bounds how old a cached copy may be, and `crawl_timeout` caps each URL's fetch time.

## Research

`POST /web_search/research` hands a question to a pipeline that searches, reads sources, and synthesizes a cited answer.

```bash
curl -X POST https://api.telnyx.com/v2/web_search/research \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "query": "What is SIP trunking and how does it differ from PSTN?", "research_effort": "lite" }'
```

```json
{ "data": { "answer": "SIP trunking is a modern technology that uses the internet to transmit voice, video, and data packets, replacing traditional physical phone lines 1, 2, 3...", "citations": [ { "url": "https://www.zayo.com/resources/what-is-sip-trunking-sip-trunking-defined/", "title": "What is SIP Trunking? | SIP Trunking Defined - Zayo", "snippet": "Maintaining seamless communication..." } ] } }
```

### Synchronous or Background

Synchronous requests (the default) block until the answer is ready — tens of seconds in practice, up to 120 depending on `research_effort`. The response contains only `answer` and `citations`.

Use `"background": true` when holding a connection open is undesirable: the request returns a `task_id` immediately, and `GET /web_search/research/{task_id}` polls the result.

### Task Lifecycle

Tasks move `pending` → `running` → `completed` or `failed`. Poll responses always include `error`, which stays `null` unless the task actually failed, so branch on `status` rather than on the key's presence. `answer` and `citations` join the payload on completion.

Task IDs are ephemeral: unknown, malformed, expired, and already-purged IDs all return the same `404` with `{ "error": { "message": "Task not found" } }`. Treat a `404` as "start a new research request", not as a retryable error.

### Citation Markers

Answers cite inline with bracketed, 1-based markers — e.g. `...1, 2, 3` — indexing into the `citations` array. Agents can use them to attribute each claim to its source; `max_sources` caps how many sources the pipeline draws from.

## Agent Usage

Each endpoint is designed as a function tool: declare web search, content retrieval, or research as a tool, invoke it when the model asks, and feed the JSON response back. The numbered citation markers in research answers let an agent quote sources directly.

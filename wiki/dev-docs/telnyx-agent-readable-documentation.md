---
title: Telnyx Agent-Readable Documentation
summary: Machine-friendly entry points, formats, and integration sequences for consuming
  Telnyx documentation and APIs directly from automated agents without a browser.
sources:
- url: https://developers.telnyx.com/docs/development/agent-readable-documentation
updated_at: 2026-12-15T16:41:18Z
---

# Telnyx Agent-Readable Documentation

Machine-friendly entry points, formats, and integration sequences for consuming Telnyx documentation and APIs directly from automated agents without a browser.

## Agent entry points

- Telnyx Agent Skills: official skills directory with per-skill setup and installation instructions at https://www.skills.sh/team-telnyx/ai.
- Agent authentication: discover authentication metadata, follow the signup fallback when action URIs are missing, obtain a credential, and verify a read-only request.
- Pricing overview: billing units and representative rates with links to canonical pricing sources. Confirm the selected product, destination, and additional fees before estimating cost.
- API catalog at https://telnyx.com/.well-known/api-catalog: machine-readable links to Telnyx services and API descriptions, served as `application/linkset+json`.

## Documentation formats

- Documentation index at https://developers.telnyx.com/llms.txt: product and subsection indexes designed for selective retrieval by an AI agent.
- Complete documentation at https://developers.telnyx.com/llms-full.txt: consolidated guide content for tools that require a complete documentation corpus.
- API error catalog at https://developers.telnyx.com/data/api-errors.json: normalized API and product errors with scope, source provenance, and remediation metadata.
- Webhook event catalog at https://developers.telnyx.com/data/webhook-events.json: concrete callback payloads, media types, source specifications, and publication selectors.

## Product-scoped indexes

Start with the relevant product index instead of downloading the complete corpus. These raw text files require no JavaScript or account credentials.

- Calling: https://developers.telnyx.com/public/llms/calling.txt
- Messaging: https://developers.telnyx.com/public/llms/messaging.txt
- AI: https://developers.telnyx.com/public/llms/ai.txt
- Phone numbers: https://developers.telnyx.com/public/llms/numbers.txt
- Wireless: https://developers.telnyx.com/public/llms/wireless.txt

The root index at https://developers.telnyx.com/llms.txt lists the remaining product areas and focused subsections.

## Page-level Markdown

Append `.md` to a documentation page URL to retrieve clean Markdown. For example:

```text
https://developers.telnyx.com/docs/development/api-fundamentals/api-errors.md
```

Alternatively, request the page with `Accept: text/markdown` and follow redirects. Check the response `Content-Type` before parsing; use the explicit `.md` URL when a client cannot set request headers. Markdown exports can begin with a documentation-index blockquote before the page heading.

Interactive browser controls are excluded from agent-facing Markdown. When an interactive component carries documentation value, its Markdown export contains a concise text fallback or an authoritative machine-readable source instead of the component implementation.

## OpenAPI and API reference

Use the consolidated OpenAPI specification at https://raw.githubusercontent.com/team-telnyx/openapi/master/openapi/spec3.json for REST paths, request and response schemas, and webhook definitions. Published endpoint pages provide the corresponding API reference and ordered samples for JavaScript, Python, Go, Java, Ruby, PHP, and Telnyx CLI.

Use the OpenAPI operation as the contract. Use authored guides for product setup, lifecycle constraints, and operational behavior that cannot be represented completely in a schema.

## Production integration path

Apply this sequence when implementing a Telnyx API integration:

1. Select the relevant product quickstart or guide from the documentation index (https://developers.telnyx.com/llms.txt).
2. Inspect the endpoint request, response, and language sample in the API reference.
3. Implement authentication according to https://developers.telnyx.com/docs/development/api-fundamentals/authentication.
4. Handle retryable and terminal failures using https://developers.telnyx.com/docs/development/api-fundamentals/api-errors and the machine-readable error catalog (https://developers.telnyx.com/data/api-errors.json).
5. If the product emits callbacks, implement signature verification, asynchronous processing, deduplication, and product-specific retry handling from https://developers.telnyx.com/docs/development/api-fundamentals/webhooks/receiving-webhooks.
6. Retrieve exact callback payloads from the webhook event catalog (https://developers.telnyx.com/data/webhook-events.json).
7. Apply rate-limit handling (https://developers.telnyx.com/docs/development/api-fundamentals/reliability/rate-limiting) and command retry guidance (https://developers.telnyx.com/docs/development/api-fundamentals/reliability/command-retries).

## Source selection

- **Product setup or workflow:** authored guide Markdown.
- **Endpoint contract:** API reference or OpenAPI.
- **Language-specific request:** endpoint code sample.
- **API failure:** error guide and error catalog.
- **Callback payload:** webhook reference and webhook catalog.
- **Broad retrieval:** subsection `llms.txt` index before a full-content export.

Do not infer a universal webhook retry schedule or payload envelope. Delivery behavior, event fields, and correlation identifiers can differ by product. Follow the product-specific source linked by the corresponding catalog entry.

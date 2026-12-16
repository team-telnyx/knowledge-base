---
title: Telnyx Porting Orders Guide
summary: Comprehensive guide to porting phone numbers to and from Telnyx, covering
  port-in and port-out workflows, FOC dates, on-demand activations, messaging, bundles,
  extensions, blocks, notifications, and API error handling.
sources:
- url: https://developers.telnyx.com/docs/numbers/porting/allowed-foc-dates
- url: https://developers.telnyx.com/docs/numbers/porting/api-errors
- url: https://developers.telnyx.com/docs/numbers/porting/bundles-porting
- url: https://developers.telnyx.com/docs/numbers/porting/cancel-port-order
- url: https://developers.telnyx.com/docs/numbers/porting/extensions
- url: https://developers.telnyx.com/docs/numbers/porting/getting-started
- url: https://developers.telnyx.com/docs/numbers/porting/messaging-porting
- url: https://developers.telnyx.com/docs/numbers/porting/on-demand-activations
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-blocks
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-events
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-notifications
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-requirements
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-events
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-notifications
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-quickstart
updated_at: 2026-12-15T16:20:12Z
---

# Telnyx Porting Orders Guide

*Part 3 of 3 — see also: [Part 1](telnyx-porting-orders-guide--part-1.md), [Part 2](telnyx-porting-orders-guide--part-2.md)*

Comprehensive guide to porting phone numbers to and from Telnyx, covering port-in and port-out workflows, FOC dates, on-demand activations, messaging, bundles, extensions, blocks, notifications, and API error handling.

## API Errors

Porting API errors use the standard Telnyx error envelope with `code`, `title`, `detail`, `source`, and `meta` (containing documentation URL and `retryable` flag). Use `meta.retryable` to branch automation logic:

- `true`: Retrying with backoff can succeed (e.g., 10011 rate limiting, 10036 resource being processed)
- `false`: Fix the request before retrying

Key porting-specific error codes (80xxx range):

| Code | Title | Retryable |
|------|-------|----------|
| 80012 | Unsupported carrier | no |
| 80017 | Invalid service provider type | no |
| 80018 | Invalid FOC date | no |
| 80019 | Invalid service provider ID | no |
| 80020 | Invalid subscription status | no |
| 80021 | Invalid porting option type | no |
| 80022 | Invalid document type | no |
| 80023 | Invalid value for rate centers | no |
| 80024 | Record could not be deleted | no |
| 80025 | Portouts not authorized | no |
| 80026 | Account billing state error | no |
| 80027 | FOC must be set on portout | no |

Shared codes 10001–10039 and 10700 are documented in the [General API error catalog](https://developers.telnyx.com/docs/development/api-fundamentals/api-errors). Porting clients should follow Porting-specific definitions for codes 10038 and 10039.

---
title: Spending Limits for Inference
summary: The Spend Limits API lets you set an inference budget in USD for the current
  UTC day, calendar month, or both. Limits apply to your organization or account,
  are shared across all billable inference usage, and can be further scoped per API
  key. Reading or changing them requires a caller access policy that permits the corresponding
  Spend Limits operation.
sources:
- url: https://developers.telnyx.com/docs/inference/spending-limits
updated_at: 2026-12-15T16:11:07Z
---

# Spending Limits for Inference

*Part 1 of 2 — see also: [Part 2](spending-limits-for-inference--part-2.md)*

The Spend Limits API lets you set an inference budget in USD for the current UTC day, calendar month, or both. Limits apply to your organization or account, are shared across all billable inference usage, and can be further scoped per API key. Reading or changing them requires a caller access policy that permits the corresponding Spend Limits operation.

## What Counts Toward the Limit

The inference spending limit covers billable usage recorded under the inference billing product, including LLM requests made by Telnyx-hosted models (whether called directly or via a voice assistant) and third-party models using Telnyx-managed provider credentials. It is a shared budget, not one per assistant or model.

The following usage does **not** count and remains available even when billable inference is blocked:

- Third-party models using the customer's own provider key (BYOK) — the provider key, not the Telnyx API key, determines this.
- Customer-supplied model endpoints.

Supplying a provider key does not exempt Telnyx-hosted model usage. If a BYOK or customer-endpoint request falls back to a billable model, that fallback is checked against the account's block state. Voice-assistant usage with BYOK may still incur other Telnyx charges. Full details: [source](https://developers.telnyx.com/docs/inference/spending-limits)

## Enforcement Rules

- Daily and monthly limits are **independent**. Exceeding either blocks new billable Chat Completions, Responses, Anthropic Messages, and classification requests. In-flight requests finish normally.
- Spend must be **strictly greater** than the limit to trigger a block. A zero limit blocks at the first cent.
- Daily periods reset at 00:00 UTC the next day; monthly at 00:00 UTC on the first of the next month.
- Spend can lag usage by several minutes. After spend is recorded, a block appears within ~2 minutes (daily) or ~10 minutes (monthly). Usage may temporarily exceed the configured amount.
- Creating or changing a limit checks existing spend immediately. Setting a limit below current spend can block at once.

## Portal Monitoring

- [Inference dashboard](https://portal.telnyx.com/#/ai/reports/dashboard?product=inference) — investigate LLM token usage and reported cost by model and use case.
- [Billing → Spending limits](https://portal.telnyx.com/#/billing/spending-limits) — view account-wide spend against daily and monthly caps and edit limits across supported products.

The Billing counters use the current UTC day and month and include the whole inference billing product; dashboard charts honor selected dates, timezone, models, and use cases, so totals can differ. Use `spend_usd` and `blocked` from `GET /v2/spend_limits` — also shown in the portal limit controls — to inspect the values used for enforcement. Reporting and enforcement can both lag usage.

## Reading Current Limits and Spend

Set `TELNYX_API_KEY` and call [`GET /v2/spend_limits`](https://developers.telnyx.com/api-reference/spend-limits/list-spend-limits):

```bash
curl https://api.telnyx.com/v2/spend_limits \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

The unpaginated `data` array includes each supported product and period. Select entries with `product: "inference"`. Key fields:

| Field | Interpretation |
| --- | --- |
| `period` | `daily` or `monthly` |
| `period_start`, `period_end` | UTC dates; `period_end` is exclusive |
| `limit` | Configured limit, or `null` |
| `effective_limit_usd` | Enforced amount as decimal string; `null` = unlimited |
| `spend_usd` | Current period spend as decimal string; `null` = unavailable, not zero |
| `spend_error` | Set when spend cannot be read |
| `blocked`, `block` | Current period's block state and details, including `blocked_until` |

Top-level fields describe the total limit; `blocked` means the whole account is blocked. Each entry also carries `credential_limits` (see API Key Limits) and `credential_id`, always `null` on list entries. An `origin: "operator"` entry was set by Telnyx support but can be updated or deleted via the same API.

## Creating a Limit

When the selected entry has `limit: null`, call [`POST /v2/spend_limits`](https://developers.telnyx.com/api-reference/spend-limits/create-a-spend-limit):

```bash
curl -X POST https://api.telnyx.com/v2/spend_limits \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product":"inference","period":"daily","amount":100,"reason":"Team budget"}'
```

Send a separate request for the monthly period. Send `amount` as a nonnegative JSON number; response amounts are decimal strings. The optional audit `reason` accepts up to 500 characters. Send the period explicitly (default is `daily`). Creation returns HTTP 409 if a limit already exists — re-read and update instead.

## Changing an Existing Limit

Call [`PATCH /v2/spend_limits/{product}?period={period}`](https://developers.telnyx.com/api-reference/spend-limits/update-a-spend-limit). The product is a path parameter; the period is a query parameter. Example — raise the daily limit to USD 250:

```bash
curl -X PATCH 'https://api.telnyx.com/v2/spend_limits/inference?period=daily' \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"amount":250,"reason":"Raised for launch traffic"}'
```

To remove a cap while keeping the resource, send `{"unlimited":true}`. Send exactly one of `amount` and `unlimited: true`; unknown body fields return HTTP 400. Update returns HTTP 404 if no limit exists.

## Removing a Limit

Call [`DELETE /v2/spend_limits/{product}?period={period}`](https://developers.telnyx.com/api-reference/spend-limits/delete-a-spend-limit):

```bash
curl -X DELETE 'https://api.telnyx.com/v2/spend_limits/inference?period=daily' \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

Inference has no default limit. Deletion returns `limit: null`, makes that period unlimited, and lifts its block. It does not affect the other period. Deleting a missing limit returns HTTP 404.

## Verifying Changes and Recovering from Blocks

Create, update, and delete responses include `data.evaluation` with these possible fields:

| Field | Meaning |
| --- | --- |
| `blocked_now` | Existing spend exceeded the new limit; inference blocked |
| `released` | This period's block lifted |
| `still_over_limit` | This period remains blocked (spend still above new limit) |
| `still_blocked_other_period` | The other period still blocks inference |
| `account_blocked` | (API key writes only) account itself still blocked under total limit |
| `evaluation_deferred` | Change saved but spend could not be checked; applies within a few minutes |
| `note` | Additional context when present |

Write responses always carry `blocked: false`; use `evaluation` for the immediate result, then call `GET /v2/spend_limits` again to read current block state for both periods. Do not treat a successful write or `evaluation.released` alone as confirmation that inference is unblocked.

Blocked requests return HTTP 403 with error code `10039` and title `Inference spend limit reached`. Stop automatic retries for this error. Inspect both limits, then raise the blocking limits above current spend, remove them, or wait until the UTC periods end. Verify both periods are unblocked before resuming.

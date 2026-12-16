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

*Part 2 of 2 — see also: [Part 1](spending-limits-for-inference--part-1.md)*

The Spend Limits API lets you set an inference budget in USD for the current UTC day, calendar month, or both. Limits apply to your organization or account, are shared across all billable inference usage, and can be further scoped per API key. Reading or changing them requires a caller access policy that permits the corresponding Spend Limits operation.

## API Key Limits

An API key limit caps inference spend made with one API key in a daily or monthly period. It applies **within** the total limit:

- When a key's period spend exceeds its own limit, requests with that key are blocked until the period ends; other keys keep working.
- The total limit still covers every key. When the account is blocked, all keys are refused.
- Daily and monthly API key limits are independent.

Name the key with `credential_id` — the identifier Telnyx records on usage (never send the key secret). It is matched exactly (no trimming or case folding). A value matching no usage is accepted but never counts spend. A blank value, a value over 255 characters, or one containing control characters returns HTTP 400 with title `Invalid credential_id`.

Only language-model requests authenticated with an API key record that key's identifier, so only those count toward an API key limit. Usage without an API key identifier (including voice-assistant LLM requests and non-language-model inference) counts toward the total limit only.

### Relationship to the Total Limit

- When a period has a total limit with an amount, each API key limit can be at most the total.
- API key limits are **not** shares of the total: together they may exceed it. With a total of USD 100, three keys can each have USD 99.
- No total limit or an `unlimited` total leaves API key limits unrestricted.
- Limits of different periods are never compared.

| Change | Refused when |
| --- | --- |
| Create or raise an API key limit | The key limit would exceed the total limit |
| Create or lower the total limit | The total would drop below the period's highest API key limit |
| Lower or remove an API key limit, or raise or remove the total | Never |

A refused change returns HTTP 400 with title `Limit exceeds the total limit`; the detail states the largest amount an API key limit can have or the smallest the total can be. If Telnyx support lowers a total below an API key limit, that key's `credential_limits[].exceeds_total` is `true` — the limit can then be kept or lowered but not raised. An API key limit of `0` blocks the key at its first cent.

### Creating an API Key Limit

Add `credential_id` to the body of `POST /v2/spend_limits` ([Create a spend limit](https://developers.telnyx.com/api-reference/spend-limits/create-a-spend-limit)):

```json
{
  "product": "inference",
  "period": "daily",
  "credential_id": "KEY0192F3A1B2C3D4E5F6A7B8C9D0E1F2",
  "amount": 30,
  "reason": "Staging key"
}
```

An API key limit always has an `amount`; `unlimited` is refused with HTTP 400. Without `credential_id` or with `credential_id: null`, the request sets the total limit. An empty `credential_id` is refused. Creation returns HTTP 409 if the key already has a limit for the period. Each product and period accepts at most 100 API key limits.

### Changing or Removing an API Key Limit

Pass `credential_id` as a percent-encoded query parameter to [`PATCH`](https://developers.telnyx.com/api-reference/spend-limits/update-a-spend-limit) or [`DELETE`](https://developers.telnyx.com/api-reference/spend-limits/delete-a-spend-limit):

```bash
curl -X PATCH 'https://api.telnyx.com/v2/spend_limits/inference?period=daily&credential_id=KEY0192F3A1B2C3D4E5F6A7B8C9D0E1F2' \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"amount":50}'

curl -X DELETE 'https://api.telnyx.com/v2/spend_limits/inference?period=daily&credential_id=KEY0192F3A1B2C3D4E5F6A7B8C9D0E1F2' \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

Deleting an API key limit lifts that key's block in that period at once. It does not remove the key's limit or block in the other period: a key also blocked under its other-period limit stays blocked until that block ends too — check `evaluation.still_blocked_other_period` before resuming requests with the key. Deleting the total limit leaves API key limits in place.

### Reading API Key Limits

`GET /v2/spend_limits` returns API key limits nested in their product and period entry within `credential_limits`. Key fields:

| Field | Interpretation |
| --- | --- |
| `credential_limits` | One item per key limit of the period, sorted by `credential_id`, plus every key still blocked; `[]` when none |
| `credential_limits[].limit` | `amount`, `origin`, and `updated_at`; `null` for a blocked key whose limit was removed |
| `credential_limits[].spend_usd` | Spend in the period with exactly this key; `null` with `spend_error` when unreadable |
| `credential_limits[].exceeds_total` | `true` when the key's limit is above the period's total limit |
| `credential_limits[].blocked`, `credential_limits[].block` | The key's own block in this period |

A key's block appears only in `credential_limits`; the top-level `blocked` stays `false` unless the whole account is blocked.

### Blocked API Key Requests

Inference requests authenticated with a blocked API key return HTTP 403 with error code `10039` and title `API key spend limit reached`. The detail names the key, states when it resumes at the latest, and confirms other keys are unaffected. Stop automatic retries for that key. Raise or remove the key's blocking limits, or wait until the periods end, and verify the key is unblocked in both periods before resuming — other keys can keep sending.

When the whole account is blocked, every key receives the `Inference spend limit reached` error instead. If the key's own block ends later than the account's, the detail names the key and gives the later time.

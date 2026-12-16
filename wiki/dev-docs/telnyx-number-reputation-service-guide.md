---
title: Telnyx Number Reputation Service Guide
summary: A comprehensive guide to Telnyx Number Reputation, covering the setup process,
  Letter of Authorization (LOA) requirements, API endpoints for monitoring US phone
  numbers, pricing model, and remediation workflows.
sources:
- url: https://developers.telnyx.com/docs/number-reputation/loa
- url: https://developers.telnyx.com/docs/number-reputation/non-telnyx-numbers
- url: https://developers.telnyx.com/docs/number-reputation/overview
- url: https://developers.telnyx.com/docs/number-reputation/phone-numbers
- url: https://developers.telnyx.com/docs/number-reputation/pricing
- url: https://developers.telnyx.com/docs/number-reputation/quickstart
- url: https://developers.telnyx.com/docs/number-reputation/remediation
- url: https://developers.telnyx.com/docs/number-reputation/settings
updated_at: 2026-12-15T16:21:24Z
---

# Telnyx Number Reputation Service Guide

A comprehensive guide to Telnyx Number Reputation, covering the setup process, Letter of Authorization (LOA) requirements, API endpoints for monitoring US phone numbers, pricing model, and remediation workflows.

## Overview
Telnyx Number Reputation is a standalone monitoring product that allows you to query the spam reputation of your outbound calling phone numbers. It provides a reputation snapshot for each number, including spam risk levels, granular scores, and category labels. The service is currently supported in the US only. Note that Number Reputation does not alter how calls are placed; it only reports reputation data and is governed by separate Terms of Service from Branded Calling.

## Prerequisites and Setup
Before enabling monitoring, you must complete the following steps:
1. **Account Level**: You need a verified or enterprise-level Telnyx account.
2. **Terms of Service**: Accept the Number Reputation ToS via `POST /v2/terms_of_service/number_reputation/agree`.
3. **Enterprise**: Create or select an Enterprise. An Enterprise can serve both Number Reputation and Branded Calling.
4. **Letter of Authorization (LOA)**: 
   - Render the LOA PDF using `POST /v2/enterprises/{enterprise_id}/reputation/loa`.
   - Sign the PDF (wet or e-signature).
   - Upload the signed PDF to the Documents API to obtain a `loa_document_id`.
5. **Enable Monitoring**: Call `POST /v2/enterprises/{enterprise_id}/reputation` with the `loa_document_id` and optional `check_frequency`. This is a billable action.

## Approval Gates
Two independent approval gates must be cleared before adding phone numbers:
- **`status`**: Activation lifecycle (`pending` → `approved`/`rejected`).
- **`loa_status`**: LOA review status (`pending` → `approved`/`rejected`).

Both must be `approved`. You can check the status via `GET /v2/enterprises/{enterprise_id}/reputation`. If the LOA is rejected, you can replace it while the status is `pending` or `rejected` using `PATCH /v2/enterprises/{enterprise_id}/reputation/loa`.

## Managing Phone Numbers
Once approved, you can associate phone numbers for monitoring. 
- **Add Numbers**: Use `POST /v2/enterprises/{enterprise_id}/reputation/numbers`. Up to 100 numbers per request (E.164 format, US only). This is atomic and billable.
- **Query Reputation**: 
  - **Cached (Free)**: `GET /v2/enterprises/{enterprise_id}/reputation/numbers/{phone_number}`. Returns the most recent stored data.
  - **Fresh (Billed)**: Append `?fresh=true` to the GET request to fetch live data. 
- **Remove Number**: Use `DELETE /v2/enterprises/{enterprise_id}/reputation/numbers/{phone_number}`.

*Note*: The first query for a newly added number triggers a billed live lookup even via the cached endpoint if no data exists yet.

## Non-Telnyx Numbers
You can monitor numbers hosted with other providers, provided they are US local numbers. 
1. **Ownership Verification**: Upload proof of ownership (e.g., carrier invoice) via `POST /v2/enterprises/{enterprise_id}/reputation/external_verification`.
2. **Daily Checks**: Telnyx verifies the carrier daily. If the carrier changes, the number's `ownership_status` becomes `pending_confirmation`. You must confirm ownership within 3 business days or the number is removed.
3. **Webhooks**: Configure ownership webhooks to receive `number_reputation.number.flagged` and `number_reputation.number.removed` events.

## Reputation Data Model
Each number returns a `reputation_data` object:
- **`spam_risk`**: `low`, `medium`, `high`, or `null`.
- **`spam_category`**: Opaque string label (e.g., `Telemarketer`, `Survey`) if flagged; `null` otherwise.
- **Scores (0-100)**:
  - `maturity_score`: Established history (available immediately).
  - `connection_score`: Answer rate (requires ~4 hours of call volume).
  - `engagement_score`: Call duration retention.
  - `sentiment_score`: Complaints/blocks.
- **`last_refreshed_at`**: Timestamp of the last update.

## Auto-Refresh Settings
Configure the frequency of automatic live checks via `PATCH /v2/enterprises/{enterprise_id}/reputation/frequency`.
- `business_daily` (Default, Mon-Fri)
- `daily` (Every day)
- `weekly`, `biweekly`, `monthly`
- `never` (Manual only)

Each auto-refresh is billed per number.

## Remediation
If a number is flagged as `high` risk, you can request remediation (re-evaluation) via `POST /v2/enterprises/{enterprise_id}/reputation/remediation`.
- **Limits**: 1-2,000 numbers per request.
- **Fields**: `phone_numbers`, `call_purpose` (required), `contact_email`, `webhook_url`.
- **Status**: Asynchronous. Poll `GET .../remediation/{id}` for status (`pending`, `in_progress`, `completed`, `failed`, `cancelled`).
- **Results**: Per-number buckets include `remediated`, `not_flagged`, `requires_review`, `ineligible`, and `refused`.

*Note*: Remediation does not guarantee removal from all spam lists or downstream carrier blocks.

## Pricing
- **Monitoring**: $100/month per Enterprise.
- **Reputation Check**: $0.10 per check (fresh queries, auto-refreshes, forced refreshes). Cached reads are free.
- **Remediation**: $1.00 per number submitted.

## API Endpoints Summary
| Action | Endpoint |
| :--- | :--- |
| Agree ToS | `POST /v2/terms_of_service/number_reputation/agree` |
| Render LOA | `POST /v2/enterprises/{id}/reputation/loa` |
| Enable Reputation | `POST /v2/enterprises/{id}/reputation` |
| Get Status | `GET /v2/enterprises/{id}/reputation` |
| Add Numbers | `POST /v2/enterprises/{id}/reputation/numbers` |
| Get Reputation | `GET /v2/enterprises/{id}/reputation/numbers/{phone}` |
| Refresh | `POST /v2/enterprises/{id}/reputation/numbers/refresh` |
| Submit Remediation | `POST /v2/enterprises/{id}/reputation/remediation` |
| Disable | `DELETE /v2/enterprises/{id}/reputation` |

*Note*: For accounts with a single enterprise, simplified endpoints like `/v2/reputation/numbers` are available. Always URL-encode the `+` in phone numbers in path parameters as `%2B`.

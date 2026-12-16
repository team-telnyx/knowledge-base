---
title: Toll-Free Verification and Troubleshooting
summary: Complete guide to Telnyx toll-free verification, including Business Registration
  Number (BRN) field requirements effective February 17, 2026, API endpoints for create/retrieve/update
  operations, code examples across multiple languages, error handling, migration steps,
  and troubleshooting rejection reasons, resubmission best practices, delivery issues,
  and status tracking.
sources:
- url: https://developers.telnyx.com/docs/messaging/toll-free-verification
- url: https://developers.telnyx.com/docs/messaging/toll-free-verification/troubleshooting
updated_at: 2026-12-15T16:18:08Z
---

# Toll-Free Verification and Troubleshooting

*Part 2 of 3 — see also: [Part 1](toll-free-verification-and-troubleshooting--part-1.md), [Part 3](toll-free-verification-and-troubleshooting--part-3.md)*

Complete guide to Telnyx toll-free verification, including Business Registration Number (BRN) field requirements effective February 17, 2026, API endpoints for create/retrieve/update operations, code examples across multiple languages, error handling, migration steps, and troubleshooting rejection reasons, resubmission best practices, delivery issues, and status tracking.

## Migration Guide

### Timeline

| Period | Status | Action |
|--------|--------|--------|
| Now - Dec 2025 | Optional | BRN fields can be included but not required |
| Feb 17, 2026 | Mandatory | All 3 required BRN fields must be included unless entityType is SOLE_PROPRIETOR |

### Preparation Steps

1. **Gather Business Registration Information** — Locate your registration number (EIN, VAT, ABN, etc.), registration type, and issuing country code.
2. **Update Your Integration** — Add the five BRN fields (`businessRegistrationNumber`, `businessRegistrationType`, `businessRegistrationCountry`, `doingBusinessAs`, `entityType`) to API requests.
3. **Test Your Implementation** — Submit test requests, verify fields appear in responses, test validation error handling, and confirm country code uppercase conversion.
4. **Update Error Handling** — Prepare for HTTP 400 validation errors after February 2026.

### Backward Compatibility

**Until February 17, 2026**: Requests without BRN fields continue to work. BRN fields default to `null` if not provided.

**After February 17, 2026**: Requests without the 3 required BRN fields (plus `entityType`) will be rejected (HTTP 400) unless `entityType` is `SOLE_PROPRIETOR`.

## Verification Lifecycle

```mermaid
graph LR
    A[Submit] -->|Validation| B{Valid?}
    B -->|No| C[API Error 400/422]
    B -->|Yes| D[Under Review]
    D -->|Carrier Review| E{Approved?}
    E -->|Yes| F[Verified]
    E -->|No| G[Rejected]
    G -->|Fix & Resubmit| A
```

| Stage | Timeline | What Happens |
|-------|----------|-------------|
| Submission | Instant | API validates fields, returns 201 or error |
| Under review | 1-2 weeks | Carriers review business identity and messaging use case |
| Decision | - | Approved (full throughput) or rejected (with reason) |
| Resubmission | Instant | Fix issues and resubmit — no limit on attempts |

## Troubleshooting Rejection Reasons

### Business Information Issues

**Business name does not match public records**: Use your exact legal name from Secretary of State or IRS records, including suffixes (Inc., LLC, Corp.). Do not use DBA/trade names.

**Unable to verify business registration**: Verify your EIN at [IRS.gov](https://www.irs.gov/), ensure `businessRegistrationType` matches the number format, and confirm `businessRegistrationCountry` is correct.

**Corporate website could not be verified**: Ensure the URL is live, publicly accessible (no auth), shows the company name, relates to your use case, and uses HTTPS. Avoid under-construction or parking pages. Test with:

```bash
curl -sI https://yourbusiness.com | head -5
curl -sL -o /dev/null -w '%{url_effective}' https://yourbusiness.com
```

**Contact information could not be verified**: Use a phone number publicly associated with the business (Google listing, website) and a business email domain (not gmail.com for corporations). Ensure the contact person is authorized to represent the business.

**Entity type does not match business records**: Choose the entity type matching your actual registration — `SOLE_PROPRIETOR`, `PRIVATE_PROFIT`, `PUBLIC_PROFIT`, `NON_PROFIT`, or `GOVERNMENT`.

### Messaging Use Case Issues

**Message samples inconsistent with stated use case**: Ensure every sample message directly relates to your declared use case. Use realistic content, not placeholders. Include the full message with opt-out language.

**Good sample**: `"Hi Sarah, your appointment is confirmed for March 15 at 2:00 PM. Reply STOP to opt out of reminders."`

**Bad sample**: `"Test message for verification purposes."`

**Sample messages missing opt-out instructions**: Include "Reply STOP to unsubscribe" (or similar) in every sample. STOP, CANCEL, UNSUBSCRIBE, QUIT, and END should all work. Natural opt-out language is required, not buried in fine print.

**Declared message volume does not align with use case**: Be honest about expected volumes. If claiming high volume, explain why (large customer base, time-sensitive notifications). Start conservative and increase as messaging matures.

**Opt-in process unclear or undocumented**: Describe the full opt-in flow — where users sign up, what consent language they see, whether it's single or double opt-in, and how consent records are maintained.

**Good**: `"Customers opt in during checkout by checking 'I agree to receive order updates via SMS.' Consent is recorded with timestamp and IP address."`

**Message content contains prohibited or restricted material**: Carriers restrict cannabis/CBD, adult content, gambling (without licensing), high-risk financial services, and third-party lead generation. For regulated industries, include licensing documentation. If content is genuinely prohibited, toll-free may not be the right channel.

## Resubmission Process

After a rejection, you can fix issues and resubmit — there's no limit on attempts. Check your verification status via API or the [Telnyx portal](https://portal.telnyx.com/#/app/messaging/toll-free-verification).

**Check status via API**:

```bash
curl -s https://api.telnyx.com/v2/tollFreeVerification/requests/{requestId} \
  -H "Authorization: Bearer $TELNYX_API_KEY" | python3 -m json.tool
```

**Update only the fields that caused the rejection using PATCH**:

```bash
curl -X PATCH https://api.telnyx.com/v2/tollFreeVerification/requests/{requestId} \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "businessName": "Corrected Legal Name LLC",
    "messageVolume": "10000",
    "useCaseSummary": "Updated description...",
    "sampleMessage1": "Updated sample with opt-out. Reply STOP to unsubscribe."
  }'
```

After updating, the verification automatically enters the review queue again. No separate "submit" action is needed — the PATCH triggers re-review. Set up webhooks to get notified when the review completes:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/webhooks/toll-free", methods=["POST"])
def handle_toll_free_webhook():
    event = request.json
    event_type = event.get("data", {}).get("event_type", "")

    if event_type == "toll_free_verification.status_update":
        payload = event["data"]["payload"]
        status = payload["status"]
        request_id = payload["id"]

        if status == "verified":
            print(f"Verification {request_id} approved!")
        elif status == "rejected":
            reason = payload.get("rejectionReason", "No reason provided")
            print(f"Verification {request_id} rejected: {reason}")

    return jsonify({"status": "ok"}), 200
```

### Resubmission Tips

| Do | Don't |
|----|-------|
| Fix **only** the cited rejection reason | Change everything at once |
| Use exact legal business name | Use informal names or abbreviations |
| Provide realistic sample messages | Use generic placeholder text |
| Include opt-out in every sample | Assume opt-out is implied |
| Wait for the full review cycle | Submit multiple times in rapid succession |

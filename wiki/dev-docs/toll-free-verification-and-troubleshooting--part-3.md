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

*Part 3 of 3 — see also: [Part 1](toll-free-verification-and-troubleshooting--part-1.md), [Part 2](toll-free-verification-and-troubleshooting--part-2.md)*

Complete guide to Telnyx toll-free verification, including Business Registration Number (BRN) field requirements effective February 17, 2026, API endpoints for create/retrieve/update operations, code examples across multiple languages, error handling, migration steps, and troubleshooting rejection reasons, resubmission best practices, delivery issues, and status tracking.

## Delivery Issues After Verification

### Throughput Limitations

| Verification Status | Throughput | Notes |
|---|---|-------|
| Unverified | ~0.25 MPS | Heavy carrier filtering, low reliability |
| Pending review | ~1 MPS | Some filtering may apply |
| Verified | Up to 20 MPS | Full throughput, minimal filtering |

Sending above your throughput tier results in message queuing and eventual `40014` (Expired in queue) errors. For needs beyond 20 MPS, consider short codes or 10DLC with number pools.

### Common Delivery Errors

**Carrier content filtering (independent of verification)**: Review message content for spam trigger words (FREE, WINNER, ACT NOW), avoid URL shorteners (use full URLs or url-shortening), don't send identical messages to many recipients rapidly, check for prior opt-outs, and review the error-codes reference for specific guidance.

**Invalid or non-SMS-capable recipient number**: Validate numbers before sending using Number Lookup API, remove landlines and VoIP numbers that don't support SMS, and check for typos.

**Rate limiting / throughput exceeded**: Implement client-side rate limiting via rate-limiting, spread traffic across multiple toll-free numbers, and use a messaging profile with number pooling for high-volume use cases.

**Message expired in queue (40014)**: Reduce sending rate to stay within throughput limits, check for carrier outages, and set shorter validity periods for time-sensitive messages.

**Ongoing carrier filtering post-verification**: Start with lower volumes and ramp up gradually over 1-2 weeks, monitor delivery rates per carrier using message-detail-records, ensure opt-out is working properly, and contact Telnyx support if specific carriers consistently filter your traffic.

## Checking Verification Status

### Via Portal

1. Log in to the [Telnyx Portal](https://portal.telnyx.com)
2. Navigate to **Messaging** → **Toll-Free Verification**
3. View status, rejection reasons, and submission details for each verification

### Status Reference

| Status | Meaning | Action Needed |
|--------|---------|--------------|
| `draft` | Created but not yet submitted | Complete required fields and submit |
| `pending` | Under carrier review | Wait (1-2 weeks typical) |
| `verified` | Approved | None — full throughput unlocked |
| `rejected` | Carrier rejected | Fix issues and resubmit |

## Diagnostic Checklist

### Before Submitting

- [ ] Business name matches exact legal name (including Inc./LLC/etc.)
- [ ] EIN/BRN is correct and matches the business name
- [ ] Website is live, accessible, and shows the business name
- [ ] Contact phone and email are valid and publicly associated with the business
- [ ] Entity type matches business registration
- [ ] Use case summary clearly describes messaging purpose
- [ ] Sample messages are realistic (not placeholder text)
- [ ] Every sample includes opt-out language
- [ ] Message flow describes how users consent to receive messages
- [ ] Volume estimate is reasonable for the use case

### After Rejection

- [ ] Read the rejection reason completely
- [ ] Cross-reference with the troubleshooting sections above
- [ ] Fix only the specific issue cited
- [ ] Double-check all information against official business records
- [ ] Resubmit via PATCH (don't create a new request)
- [ ] Set up webhooks to track the new review

### After Verification (Delivery Issues)

- [ ] Verify toll-free number is on an active messaging profile
- [ ] Check sending rate isn't exceeding throughput tier
- [ ] Review message content for spam trigger words
- [ ] Confirm opt-out keywords are being processed
- [ ] Check message-detail-records for carrier-specific delivery rates
- [ ] Monitor error-codes for patterns

## Timeline Expectations

| Stage | Typical Duration |
|-------|-----------------|
| Initial submission to review start | 1-3 business days |
| Carrier review | 5-10 business days |
| Total (first submission) | 1-2 weeks |
| Resubmission review | 5-10 business days |
| Multiple resubmissions | Each adds ~1 week |

**Expedited review** is not available for toll-free verification. The review timeline is set by carriers, not Telnyx. Ensure your first submission is complete and accurate to avoid resubmission delays.

## Toll-Free vs. 10DLC: When to Use Which

| Factor | Toll-Free | 10DLC |
|--------|----------|-------|
| Setup time | 1-2 weeks | Days (brand + campaign registration) |
| Throughput | Up to 20 MPS | Varies by vetting score (up to 240 MPS with enhanced) |
| Cost | Per-message only | Per-message + campaign fees ($10/mo) |
| Number appearance | 800/888/877/etc. | Local area code |
| Registration | Toll-free verification | TCR brand + campaign |
| MMS | Supported | Supported |
| Best for | Customer service, national reach | Local presence, high volume A2P |

Many businesses use **both**: toll-free for customer service and support lines, 10DLC for marketing and transactional messages with local presence.

## Frequently Asked Questions

**When do BRN fields become mandatory?** February 17th, 2026. All new verification requests must include `businessRegistrationNumber`, `businessRegistrationType`, and `businessRegistrationCountry` unless `entityType` is `SOLE_PROPRIETOR`.

**Do I need to resubmit existing verifications?** No. Approved verifications before February 2026 remain valid.

**Where do I find my business registration number?** US: [IRS.gov](https://www.irs.gov/) or EIN confirmation letter. Canada: CRA Business Number. UK: [Companies House](https://www.gov.uk/get-information-about-a-company). Australia: [ABN Lookup](https://abr.business.gov.au/). EU: VAT registration certificate.

**What if I'm a sole proprietor without an EIN?** Set `entityType` to `SOLE_PROPRIETAR`. BRN fields and `doingBusinessAs` are not required. If BRN fields are sent, `businessRegistrationType` must still be a valid accepted value.

**Can I update BRN fields after submission?** Yes, using `PATCH /public/api/v2/requests/{id}`.

**Why are country codes converted to uppercase?** For consistency. Sending "us" automatically becomes "US" in responses.

**How long does verification take?** Typically 1-2 weeks, depending on carrier review queue and submission completeness. Including accurate BRN fields can speed up the process.

**What if my verification is rejected?** You'll receive a webhook notification with the rejection reason. Fix the issues and resubmit — there's no limit on resubmissions. Common causes: incomplete business info, message samples not matching use case, missing opt-out language, business couldn't be verified with the provided registration number.

**Can I send before verification is complete?** Unverified toll-free numbers have limited throughput (~0.25 MPS) and may experience carrier filtering. Complete verification to unlock full sending capabilities (up to 20 MPS).

**What's the difference between toll-free verification and 10DLC?** See the comparison table above.

## Related Resources

- 10DLC & Toll-Free Compliance and Submission — Campaign submission requirements and templates
- error-codes — Delivery error code reference
- message-detail-records — Carrier-specific delivery rate monitoring
- rate-limiting — Client-side rate limiting implementation
- url-shortening — Telnyx URL shortening service

## Support

- **Support Portal**: [support.telnyx.com](https://support.telnyx.com)
- **Email**: [support@telnyx.com](mailto:support@telnyx.com)
- **Developer Community**: Join discussions and get help from other developers

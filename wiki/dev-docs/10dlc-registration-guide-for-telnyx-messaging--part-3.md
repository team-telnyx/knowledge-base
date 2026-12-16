---
title: 10DLC Registration Guide for Telnyx Messaging
summary: Complete guide to registering brands, campaigns, phone numbers, and understanding
  throughput limits for 10DLC A2P messaging on Telnyx. Covers the full registration
  flow from brand creation through vetting, campaign approval, number assignment,
  compliance requirements, event notifications, and troubleshooting for both standard
  and special use cases (ISV/reseller, Sole Proprietor).
sources:
- url: https://developers.telnyx.com/docs/messaging/10dlc/10dlc-rate-limits
- url: https://developers.telnyx.com/docs/messaging/10dlc/brand-registration
- url: https://developers.telnyx.com/docs/messaging/10dlc/campaign-registration
- url: https://developers.telnyx.com/docs/messaging/10dlc/campaign-use-cases
- url: https://developers.telnyx.com/docs/messaging/10dlc/compliance-and-submission
- url: https://developers.telnyx.com/docs/messaging/10dlc/event-notifications
- url: https://developers.telnyx.com/docs/messaging/10dlc/isv-reseller-onboarding
- url: https://developers.telnyx.com/docs/messaging/10dlc/phone-number-assignment
- url: https://developers.telnyx.com/docs/messaging/10dlc/quickstart
- url: https://developers.telnyx.com/docs/messaging/10dlc/sole-proprietor
- url: https://developers.telnyx.com/docs/messaging/10dlc/troubleshooting
updated_at: 2026-12-15T16:16:03Z
---

# 10DLC Registration Guide for Telnyx Messaging

*Part 3 of 4 — see also: [Part 1](10dlc-registration-guide-for-telnyx-messaging--part-1.md), [Part 2](10dlc-registration-guide-for-telnyx-messaging--part-2.md), [Part 4](10dlc-registration-guide-for-telnyx-messaging--part-4.md)*

Complete guide to registering brands, campaigns, phone numbers, and understanding throughput limits for 10DLC A2P messaging on Telnyx. Covers the full registration flow from brand creation through vetting, campaign approval, number assignment, compliance requirements, event notifications, and troubleshooting for both standard and special use cases (ISV/reseller, Sole Proprietor).

## Compliance and Submission

Compliance requirements must be in place **before** submission.

### Call-to-Action (CTA) requirements

The opt-in invitation must clearly display:

- Program/brand name
- Product description
- Message frequency ("Message frequency may vary")
- Cost ("Standard Message and Data Rates may apply")
- Opt-out ("Reply STOP")
- Help ("Reply HELP")
- Terms & Conditions link (in proximity to CTA — no pop-ups)
- Privacy Policy link
- SMS-only consent (not bundled with email/phone)

### Opt-in / Opt-out / HELP message templates

```
Opt-in confirmation: "[Brand Name]: You're subscribed to [use case] messages. Msg freq may vary. Msg & data rates may apply. Reply HELP for help, STOP to opt out."
HELP: "[Brand Name]: For help, contact us at [support email or phone]. Msg & data rates may apply. Reply STOP to opt out."
Opt-out: "[Brand Name]: You've been unsubscribed and will receive no further messages. Reply [KEYWORD] to re-subscribe."
```

Marketing and political/charity campaigns require **double opt-in**.

### Compliance checklist

| Requirement | Details |
|-------------|---------|
| ✅ Website domain = email domain | `admin@acme.com` + `acme.com` |
| ✅ Company name matches website | Consistent branding |
| ✅ Clear opt-in on website | SMS consent checkbox visible |
| ✅ Detailed campaign description | Specific, not vague |
| ✅ Sample messages match use case | Realistic and representative |
| ✅ No disallowed content | No SHAFT, cannabis, payday lending |
| ✅ Opt-out language in messages | "Reply STOP to unsubscribe" |

### Disallowed use cases

- Unsolicited messaging (cold outreach)
- Non-direct lending / payday loans
- Indirect debt collection
- Cannabis or CBD marketing
- Gambling (unless licensed)
- SHAFT content (Sex, Hate, Alcohol, Firearms, Tobacco)
- Sweepstakes and "free giveaway" campaigns

For detailed submission templates and compliant opt-in language, see Compliance and Submission.

---

## Event Notifications (Webhooks)

Configure webhooks to receive real-time notifications for brand, campaign, and phone number events.

### Configuring webhooks

```bash
curl -X PUT https://api.telnyx.com/10dlc/brand/:brandid \
  -H 'Content-type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{"webhookURL":"https://mywebhooks.com/endpoint", "webhookFailoverURL":"https://mywebhooks.com/failover"}'
```

### Event types

| Event | Description |
|-------|-------------|
| `10dlc.brand.update` | Brand status and vetting changes |
| `10dlc.campaign.update` | Campaign approval/rejection |
| `10dlc.phone_number.update` | Phone number assignment status |

### Brand event payloads

| Payload type | Description |
|--------------|-------------|
| `REGISTRATION` | Registration failures (includes `reasons`) |
| `TCR_BRAND_UPDATE` | TCR notifications (BRAND_ADD, BRAND_REVET) |
| `ORDER_EXTERNAL_VETTING` | Vetting order status |
| `REVET` | Revet request result |

### Campaign event payloads

| Payload type | Description |
|--------------|-------------|
| `REGISTRATION` | Campaign registration failures |
| `TELNYX_REVIEW` | Telnyx compliance review (ACCEPTED/REJECTED) |
| `TCR_EVENT` | TCR notifications (CAMPAIGN_ADD, MNO_CAMPAIGN_OPERATION_APPROVED) |
| `MNO_REVIEW` | MNO/DCA review results |
| `VERIFIED` | Campaign fully provisioned with all MNOs |
| `TELNYX_EVENT` | System events (e.g., DORMANT for suspended) |

### Webhook delivery

| Setting | Value |
|--------|-------|
| Default retry attempts | 5 |
| Default retry interval | 30 seconds |

**Best practices:**

- Return 2xx HTTP status immediately, then process asynchronously
- Deduplicate using the `id` field
- Use HTTPS endpoints
- Configure a `webhookFailoverURL` for redundancy

---

## Campaign Appeals and Rejection Handling

### Native campaign appeals

```bash
curl -X POST 'https://api.telnyx.com/10dlc/campaign/{campaignId}/appeal' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"appealReason": "Website updated with required privacy policy."}'
```

### Resubmitting rejected campaigns

Rejected campaigns cannot be edited. Create a new campaign with corrected information:

| Rejection Reason | Fix |
|-----------------|-----|
| Samples don't match use case | Rewrite samples to match declared use case |
| Missing opt-out language | Add "Reply STOP to unsubscribe" to every sample |
| Vague or generic samples | Use specific, realistic content with brand name |
| Inadequate opt-in description | Detail the exact opt-in mechanism |
| Prohibited content | Remove restricted content |
| Brand not vetted | Complete brand vetting first |

---

## ISV / Reseller Onboarding

ISVs and resellers need a **partner campaign** architecture.

### Architecture

```mermaid
graph TD
    A[Your Platform] -->|1. Register brand| B[TCR via Upstream CSP]
    A -->|2. Create campaign| B
    B -->|3. Share campaign| C[Telnyx]
    C -->|4. Assign numbers| D[Phone Numbers]
```

### Partner vs. native campaigns

| Feature | Native | Partner |
|---------|--------|---------|
| Registration | Directly on Telnyx | Upstream CSP + shared to Telnyx |
| Appeal process | Direct API | CSP nudge mechanism |
| Use case | Direct customer | ISV, reseller, multi-tenant |

### ISV compliance responsibilities

- Customer vetting before registration
- Content monitoring for use case compliance
- Opt-in verification for end users
- STOP/HELP keyword compliance across all traffic
- Volume management within throughput limits
- Record retention (4 years per CTIA)

---

## Sole Proprietor Registration

For individuals and small businesses without an EIN. See Sole Proprietor for full details.

### Constraints

| Constraint | Limit |
|------------|-------|
| Campaigns per brand | 1 |
| Phone numbers per campaign | 1 |
| Throughput | Low-volume |

### Registration flow

1. Create brand with `entityType: SOLE_PROPRIETOR`
2. Trigger OTP: `POST /v2/10dlc/brand/{brandId}/smsOtp`
3. User receives 6-digit PIN via SMS
4. Verify PIN: `PUT /v2/10dlc/brand/{brandId}/smsOtp`
5. Create campaign with `usecase: SOLE_PROPRIETOR`
6. Assign one phone number

### OTP delivery status values

| Status | Description |
|--------|-------------|
| `PENDING` | Awaiting delivery |
| `DELIVERED_HANDSET` | SMS delivered |
| `DELIVERY_FAILED` | SMS delivery failed |
| `VERIFIED` | PIN verified |
| `EXPIRED` | 24-hour window expired |

### Fees

| Item | Amount | Frequency |
|------|--------|-----------|
| Brand Registration | $4.50 | One-time |
| Campaign Vetting | $15.00 | Per submission |
| Monthly Maintenance | $2.00 | Monthly |

---

## Troubleshooting

### Diagnostic checklist

1. `GET /v2/10dlc/brand/{brandId}` — confirm `identityStatus` is `VERIFIED` or `VETTED_VERIFIED`
2. `GET /v2/10dlc/campaign/{campaignId}` — confirm `campaignStatus` is `ACTIVE`
3. `GET /v2/10dlc/phoneNumberCampaign?phoneNumber={number}` — confirm number is assigned
4. Review Event Notifications for rejection/suspension events
5. Check Message Detail Records for error codes
6. Compare sending rate against Rate Limits and Throughput

### Delivery error codes

| Error Code | Description | Fix |
|-----------|-------------|-----|
| `40300` | Number not registered for 10DLC | Assign to an approved campaign |
| `40301` | Campaign suspended | Check campaign status |
| `40302` | Brand suspended | Review brand status |
| `40310` | Rate limit exceeded | Reduce sending rate |
| `40311` | Daily message limit reached | Wait for reset or upgrade vetting |
| `40320` | Content flagged by carrier | Review for SHAFT violations |
| `40321` | URL blocked by carrier | Remove flagged URLs |

### Carrier-specific issues

**AT&T:** 3-7 day number registration delay, aggressive URL filtering (avoid shorteners), lowest per-campaign limits.

**T-Mobile:** Strict daily per-number limits, 24h cooldown on number reassignment, blocks messages to STOP'd numbers.

**Verizon:** Fastest registration, less aggressive filtering, more generous throughput.

---

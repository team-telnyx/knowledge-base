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

*Part 2 of 4 — see also: [Part 1](10dlc-registration-guide-for-telnyx-messaging--part-1.md), [Part 3](10dlc-registration-guide-for-telnyx-messaging--part-3.md), [Part 4](10dlc-registration-guide-for-telnyx-messaging--part-4.md)*

Complete guide to registering brands, campaigns, phone numbers, and understanding throughput limits for 10DLC A2P messaging on Telnyx. Covers the full registration flow from brand creation through vetting, campaign approval, number assignment, compliance requirements, event notifications, and troubleshooting for both standard and special use cases (ISV/reseller, Sole Proprietor).

## Step 3: Create and Approve Your Campaign

A 10DLC campaign defines your messaging use case. Every campaign must be registered with TCR and approved by mobile carriers before you can send messages at scale.

### Campaign use case types

**Standard use cases:**

| Use Case | Description |
|----------|-------------|
| `CUSTOMER_CARE` | Support and service messages |
| `DELIVERY_NOTIFICATION` | Order and shipping updates |
| `ACCOUNT_NOTIFICATION` | Account alerts and changes |
| `MARKETING` | Promotional content |
| `2FA` | Two-factor authentication codes |
| `SECURITY_ALERT` | Security-related notifications |
| `POLLING_VOTING` | Surveys and polls |
| `CHARITY` | Nonprofit fundraising |
| `POLITICAL` | Political campaigns |
| `MIXED` | Multiple message types (most common) |

**Special use cases:** `LOW_VOLUME` (under 6,000 msgs/month), `SOLE_PROPRIETOR`, `EMERGENCY`, `AGENTS_FRANCHISES`, `SWEEPSTAKES`.

### Required fields for campaign creation

| Field | Description |
|-------|-------------|
| `brandId` | Your registered brand ID |
| `usecase` | Use case type |
| `description` | What your campaign does (2-4 sentences) |
| `sample1` | First sample message |
| `sample2` | Second sample message |
| `messageFlow` | How users opt in |
| `helpMessage` | Response to HELP keyword |
| `optinKeywords` | Comma-separated opt-in keywords |
| `optoutKeywords` | Comma-separated opt-out keywords |
| `helpKeywords` | Comma-separated help keywords |

### Create a campaign

```bash
curl -X POST https://api.telnyx.com/v2/10dlc/campaignBuilder \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "brandId": "your_brand_id",
    "usecase": "MIXED",
    "description": "Order confirmations and delivery updates",
    "sample1": "Your order #12345 has been confirmed. Track at https://acme.com/track/12345. Reply STOP to unsubscribe.",
    "sample2": "Your package is out for delivery and will arrive by 5 PM today. Reply STOP to opt out.",
    "messageFlow": "Customers opt in at checkout by checking a box to receive order updates via SMS.",
    "helpMessage": "Reply HELP for support. Contact us at support@acmecorp.com.",
    "optinKeywords": "START, YES",
    "optoutKeywords": "STOP, UNSUBSCRIBE",
    "helpKeywords": "HELP, INFO",
    "embeddedLink": true,
    "numberPool": false,
    "ageGated": false
  }'
```

### Writing sample messages that pass review

Carriers manually review sample messages. Key rules:

- **Match your declared use case** — if registered as `DELIVERY_NOTIFICATION`, all samples should be about deliveries
- **Include opt-out language** — add "Reply STOP to opt out" to every sample
- **Use specific, realistic content** — avoid generic text like "This is a test message"
- **Include your brand name** in every message
- **Provide 2-5 diverse samples** showing different message types
- **Use full branded URLs** — not URL shorteners

```markdown
✅ "Hi Sarah, your Acme Corp appointment is confirmed for Tuesday at 2 PM. Reply STOP to opt out."
❌ "This is a test message"
❌ "Check out our sale! 30% off" (in a CUSTOMER_CARE campaign)
```

Full sample message templates for every use case are available at Campaign Use Case Examples.

### Campaign statuses

| Status | Meaning |
|--------|---------|
| `ACTIVE` | Approved and ready to send |
| `EXPIRED` | Campaign expired (renew required) |
| `SUSPENDED` | Suspended by carrier — contact support |

### MNO provisioning timeline

| Carrier | Typical Timeline |
|---------|-----------------|
| T-Mobile | Instant to 24 hours |
| AT&T | 1-3 business days |
| Verizon | 1-3 business days |
| US Cellular | 3-5 business days |

---

## Step 4: Assign Phone Numbers

After your brand is registered and campaign is approved, assign phone numbers to the campaign before sending messages.

### Requirements

- **Number type:** US long code (10-digit) numbers only
- **Messaging profile:** Number must be assigned to a messaging profile first
- **Campaign status:** Campaign must be `ACTIVE`
- **One campaign per number:** Each number can only be assigned to one campaign at a time

### Assign a number to a campaign

```bash
curl -X POST https://api.telnyx.com/v2/10dlc/phoneNumberCampaign \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "phoneNumber": "+15551234567",
    "campaignId": "CAMPAIGN_ID"
  }'
```

### Bulk assignment

```python
import os, requests, time

API_KEY = os.environ.get("TELNYX_API_KEY")
headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

for number in ["+15551234567", "+15551234568", "+15551234569"]:
    response = requests.post(
        "https://api.telnyx.com/v2/10dlc/phoneNumberCampaign",
        headers=headers,
        json={"phoneNumber": number, "campaignId": "CAMPAIGN_ID"},
    )
    print(f"✓ {number}" if response.status_code in (200, 201) else f"✗ {number}: {response.json()}")
    time.sleep(0.5)
```

Full details at Phone Number Assignment.

---

## Rate Limits and Throughput

Your 10DLC throughput is determined by your **brand vetting score** and **campaign type**. Each carrier applies different limits.

### AT&T throughput

AT&T assigns throughput per campaign based on a **Message Class**.

| Message Class | Use Case | Vetting Score | SMS TPM | MMS TPM |
|---------------|----------|---------------|---------|---------|
| A | Standard (Dedicated) | 75-100 | 4,500 | 2,400 |
| B | Standard (Mixed/Marketing) | 75-100 | 4,500 | 2,400 |
| C | Standard (Dedicated) | 50-74 | 2,400 | 1,200 |
| D | Standard (Mixed/Marketing) | 50-74 | 2,400 | 1,200 |
| E | Standard (Dedicated) | 1-49 | 240 | 150 |
| F | Standard (Mixed/Marketing) | 1-49 | 240 | 150 |
| T | Low Volume Mixed | Any | 75 | 50 |
| W | Sole Proprietor | N/A | 15 | 50 |

**Special use cases** (fixed throughput regardless of vetting score):

| Use Case | SMS TPM | MMS TPM |
|----------|---------|---------|
| K | Political | 4,500 | 2,400 |
| P | Charity / Nonprofit | 2,400 | 1,200 |
| S | Social | 9,000 | 2,400 |
| X | Emergency / Public Safety | 4,500 | 2,400 |
| G | Proxy (per number) | 60 | 50 |
| N | Agents & Franchises (per number) | 60 | 50 |

> **TPM = Throughput Per Minute.** 4,500 TPM ≈ 75 MPS.

### T-Mobile throughput

T-Mobile uses **daily message caps** at the brand level, shared across all campaigns.

| Brand Tier | Vetting Score | Daily SMS Cap |
|------------|---------------|---------------|
| Top | 75-100 | 200,000 |
| High | 50-74 | 40,000 |
| Medium | 25-49 | 10,000 |
| Basic | 1-24 | 2,000 |
| Sole Proprietor | N/A | 1,000 |

Unvetted brands default to **Basic** tier (2,000/day).

### Verizon

Verizon uses content-based filtering rather than explicit rate limits. Messages complying with your registered use case are generally delivered without throttling.

### Maximizing throughput

1. **Ensure brand data is clean** — website live and matching, EIN matching IRS records, verifiable address
2. **Request Enhanced Vetting** if score is below 75
3. **Choose use cases with higher defaults** — Social (9,000 TPM on AT&T), Political/Emergency (4,500 TPM)
4. **Assign multiple phone numbers** to distribute sending
5. **Track delivery rates** via Message Detail Records

---

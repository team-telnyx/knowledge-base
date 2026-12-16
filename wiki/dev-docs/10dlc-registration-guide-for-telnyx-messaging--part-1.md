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

*Part 1 of 4 — see also: [Part 2](10dlc-registration-guide-for-telnyx-messaging--part-2.md), [Part 3](10dlc-registration-guide-for-telnyx-messaging--part-3.md), [Part 4](10dlc-registration-guide-for-telnyx-messaging--part-4.md)*

Complete guide to registering brands, campaigns, phone numbers, and understanding throughput limits for 10DLC A2P messaging on Telnyx. Covers the full registration flow from brand creation through vetting, campaign approval, number assignment, compliance requirements, event notifications, and troubleshooting for both standard and special use cases (ISV/reseller, Sole Proprietor).

## Overview

10DLC (10-Digit Long Code) is the industry standard for application-to-person (A2P) messaging on US long code numbers. Registering your brand and campaigns with The Campaign Registry (TCR) through the Telnyx API provides higher throughput, better deliverability, and reduced carrier filtering.

The registration flow follows these steps:

```mermaid
flowchart LR
    A[Create Brand] --> B[Vet Brand (0-100 score)]
    B --> C[Create Campaign]
    C --> D[Assign Phone Numbers]
    D --> E[Start Messaging]
```

**Prerequisites:** A Telnyx account with API access, an API key, and business information (legal name, EIN, address, phone, email, website).

---

## Step 1: Register Your Brand

A brand represents your business identity in the 10DLC ecosystem. Before creating campaigns, you must register your brand with TCR via the Telnyx API.

### Entity types

| Entity Type | API Value | Vetting Required |
|-------------|-----------|-----------------|
| Private for-profit | `PRIVATE_PROFIT` | Yes |
| Public for-profit | `PUBLIC_PROFIT` | Yes |
| Non-profit | `NON_PROFIT` | Yes |
| Government | `GOVERNMENT` | Yes |
| Sole Proprietor | `SOLE_PROPRIETOR` | OTP only (see Sole Proprietor) |

### Required fields

| Field | Description |
|-------|-------------|
| `entityType` | Business entity type |
| `displayName` | Brand display name shown to carriers |
| `companyName` | Legal company name (must match EIN records) |
| `ein` | Federal Tax ID / EIN (format: `XX-XXXXXXX`) |
| `phone` | Business phone in E.164 format |
| `street`, `city`, `state`, `postalCode`, `country` | Business address |
| `email` | Business contact email |
| `website` | Business website URL |
| `vertical` | Industry vertical (e.g., `TECHNOLOGY`, `HEALTHCARE`, `RETAIL`) |

### Create a brand

```bash
curl -X POST https://api.telnyx.com/v2/10dlc/brand \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "entityType": "PRIVATE_PROFIT",
    "displayName": "Acme Corp",
    "companyName": "Acme Corporation",
    "ein": "12-3456789",
    "phone": "+15551234567",
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "US",
    "email": "admin@acmecorp.com",
    "website": "https://acmecorp.com",
    "vertical": "TECHNOLOGY"
  }'
```

Code examples for Python, Node, Ruby, Java, .NET, PHP, and Go are available at Brand Registration.

### Brand statuses

| Status | Meaning |
|--------|---------|
| `SELF_DECLARED` | Brand created, not yet verified |
| `VERIFIED` | Identity verified by TCR |
| `VETTED_VERIFIED` | Third-party vetting completed |
| `UNVERIFIED` | Verification failed |

### Common brand registration issues

- **EIN mismatch:** `companyName` must match IRS records exactly. Use the exact legal name from your EIN confirmation letter.
- **Address issues:** Use a physical business address matching USPS records. PO Boxes are not accepted.
- **Website issues:** Website must be live, publicly accessible, and clearly identify your business.
- **Duplicate brand:** Only one brand per EIN. If registered through another CSP, contact [Telnyx support](https://support.telnyx.com).

---

## Step 2: Submit Your Brand for Vetting

Brand vetting produces a trust score (0-100) that directly determines your messaging throughput. Submit for external vetting after brand creation:

```bash
curl -X POST https://api.telnyx.com/v2/10dlc/brand/{brandId}/externalVetting \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "evpId": "AEGIS",
    "vettingClass": "STANDARD"
  }'
```

### Vetting classes

| Class | Cost | Use Case |
|-------|------|----------|
| `BRAND_DEFAULT` | $4.50 | Default brand registration vetting |
| `STANDARD` | $41.50 | Standard third-party vetting |
| `ENHANCED` | $101.50 | Higher trust scores, faster approval |

Enhanced vetting is recommended for ISV/reseller platforms and high-volume use cases.

### Vetting score impact on throughput

| Score Range | AT&T SMS TPM | T-Mobile Daily Cap | Recommendation |
|-------------|-------------|-------------------|----------------|
| 75-100 | 4,500 | 200,000 | ✅ Ideal for production |
| 50-74 | 2,400 | 40,000 | ⚠️ Adequate for moderate volume |
| 25-49 | 240 | 10,000 | ⚠️ Limited — consider enhanced vetting |
| 1-24 | 240 | 2,000 | ❌ Very limited — improve score |
| Unvetted | 240 | 2,000 | ❌ Get vetted immediately |

Vetting typically takes 1-7 business days. You can create campaigns before vetting completes, but throughput will be limited until a score is assigned.

---

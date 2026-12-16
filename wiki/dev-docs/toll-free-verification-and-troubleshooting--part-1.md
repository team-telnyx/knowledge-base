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

*Part 1 of 3 — see also: [Part 2](toll-free-verification-and-troubleshooting--part-2.md), [Part 3](toll-free-verification-and-troubleshooting--part-3.md)*

Complete guide to Telnyx toll-free verification, including Business Registration Number (BRN) field requirements effective February 17, 2026, API endpoints for create/retrieve/update operations, code examples across multiple languages, error handling, migration steps, and troubleshooting rejection reasons, resubmission best practices, delivery issues, and status tracking.

## Overview and BRN Field Requirements

U.S. wireless carriers require toll-free numbers (800, 888, 877, 866, 855, 844, 833) used for SMS/MMS to complete verification. Starting **February 17, 2026**, Business Registration Number (BRN) fields strengthen business identity verification and compliance. The following fields are **required** for all new toll-free verification requests unless `entityType` is `SOLE_PROPRIETOR`:

- `businessRegistrationNumber` — Government-issued business registration identifier (max 500 chars)
- `businessRegistrationType` — Type/classification of registration (max 500 chars; must match accepted values exactly)
- `businessRegistrationCountry` — ISO 3166-1 alpha-2 country code of issuing authority (exactly 2 letters, auto-uppercased)
- `doingBusinessAs` — DBA, trade name, or brand name (max 500 chars)

`entityType` is **always required**, regardless of BRN fields.

### entityType Allowed Values

| Value | Description |
| `SOLE_PROPRIETOR` | Individual or sole proprietorship |
| `PRIVATE_PROFIT` | Private for-profit corporation (most common) |
| `PUBLIC_PROFIT` | Publicly traded for-profit company |
| `NON_PROFIT` | 501(c) or charitable organization |
| `GOVERNMENT` | Government entity or agency |

Submissions missing required BRN fields (unless `entityType` is `SOLE_PROPRIETOR`) will be rejected with HTTP 400.

### businessRegistrationType Accepted Values

`EIN`, `CBN`, `CRN`, `NEQ`, `Provincial Number`, `VAT`, `ACN`, `ABN`, `BRN`, `CR No.`, `SIREN`, `SIRET`, `NZBN`, `USt-IdNr`, `CIF`, `NIF`, `CNPJ`, `UID`

Values must match exactly, including capitalization. Country-specific examples: US (`EIN`: `12-3456789`), Canada (`CBN`: `123456789RC0001`), UK (`CRN`: `12345678`), Australia (`ABN`: `51824753556`), Germany (`VAT`: `DE123456789`).

## Optional Fields

These fields are optional but recommended for faster verification processing:

- `optInConfirmationResponse` (string, max 500) — Message confirming subscriber opt-in
- `helpMessageResponse` (string, max 500) — Automated HELP response
- `privacyPolicyURL` (string, max 500) — Publicly accessible privacy policy URL
- `termsAndConditionURL` (string, max 500) — Publicly accessible terms URL
- `ageGatedContent` (boolean, default `false`) — Set to `true` for age-restricted content
- `optInKeywords` (string, max 500) — Keywords for opting in (e.g., "START, YES, SUBSCRIBE")

## API Usage

### Create Verification Request

**Endpoint**: `POST https://api.telnyx.com/public/api/v2/requests`

Full request body includes business details, phone numbers, use case, message content, opt-in workflow, and BRN fields. See the [full API reference](https://developers.telnyx.com/docs/messaging/toll-free-verification) for the complete field list. A successful submission returns HTTP 201 with a `verificationRequestId` and `verificationStatus: "Pending"`.

### Retrieve Verification

**Endpoint**: `GET https://api.telnyx.com/public/api/v2/requests/{id}`

Returns HTTP 200 with the full verification object including `verificationStatus`, BRN fields, phone numbers, and timestamps.

### Update BRN Fields

**Endpoint**: `PATCH https://api.telnyx.com/public/api/v2/requests/{id}`

Update specific fields after submission. Only send the fields you need to change.

## Code Examples

### Python

```python
import requests

payload = {
    "businessName": "Acme Corporation",
    "corporateWebsite": "https://www.acme.com",
    "businessAddr1": "123 Main Street",
    "businessCity": "Chicago",
    "businessState": "Illinois",
    "businessZip": "60601",
    "businessContactFirstName": "John",
    "businessContactLastName": "Doe",
    "businessContactEmail": "compliance@acme.com",
    "businessContactPhone": "+18005551234",
    "messageVolume": "100,000",
    "phoneNumbers": [{"phoneNumber": "+18773554398"}],
    "useCase": "Account Notifications",
    "useCaseSummary": "Security alerts and account updates",
    "productionMessageContent": "Your Acme security code is: 123456",
    "optInWorkflow": "Users opt-in during registration",
    "optInWorkflowImageURLs": [{"url": "https://www.acme.com/opt-in.png"}],
    "isvReseller": "Yes",
    # BRN Fields (required Feb 2026)
    "businessRegistrationNumber": "12-3456789",
    "businessRegistrationType": "EIN",
    "businessRegistrationCountry": "US",
    "doingBusinessAs": "Acme Services",
    "entityType": "PRIVATE_PROFIT"
}

response = requests.post(
    "https://api.telnyx.com/public/api/v2/requests",
    json=payload,
    headers={"Authorization": "Bearer YOUR_API_KEY"}
)

if response.status_code == 201:
    data = response.json()
    print(f"Verification created: {data['verificationRequestId']}")
else:
    print(f"Error: {response.status_code} - {response.text}")
```

### JavaScript/TypeScript

```typescript
interface TollFreeVerificationRequest {
  businessName: string;
  corporateWebsite: string;
  businessAddr1: string;
  businessCity: string;
  businessState: string;
  businessZip: string;
  businessContactFirstName: string;
  businessContactLastName: string;
  businessContactEmail: string;
  businessContactPhone: string;
  messageVolume: string;
  phoneNumbers: Array<{ phoneNumber: string }>;
  useCase: string;
  useCaseSummary: string;
  productionMessageContent: string;
  optInWorkflow: string;
  optInWorkflowImageURLs: Array<{ url: string }>;
  additionalInformation?: string;
  isvReseller: string;
  // BRN Fields (required Feb 2026)
  businessRegistrationNumber: string;
  businessRegistrationType: string;
  businessRegistrationCountry: string;
  doingBusinessAs?: string;
  entityType: "SOLE_PROPRIETOR" | "PRIVATE_PROFIT" | "PUBLIC_PROFIT" | "NON_PROFIT" | "GOVERNMENT";
}

async function createVerification(request: TollFreeVerificationRequest, apiKey: string) {
  const response = await fetch("https://api.telnyx.com/public/api/v2/requests", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${apiKey}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify(request)
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(`Verification failed: ${JSON.stringify(error)}`);
  }

  return response.json();
}
```

The troubleshooting guide (see below) also provides Ruby, Go, Java, .NET, and PHP SDK examples for PATCH updates and status retrieval.

## Error Handling

### Validation Errors (HTTP 400)

**Missing Required BRN Fields** (after February 2026):

```json
{
  "errors": [
    {"field": "businessRegistrationNumber", "message": "This field is required as of February 17th 2026"},
    {"field": "businessRegistrationType", "message": "This field is required as of February 17th 2026"},
    {"field": "businessRegistrationCountry", "message": "This field is required as of February 17th 2026"}
  ]
}
```

**Invalid Country Code**: `"businessRegistrationCountry must be a 2-character ISO 3166-1 alpha-2 country code"`

**Invalid Entity Type**: `"entityType must be one of: SOLE_PROPRIETOR, PRIVATE_PROFIT, PUBLIC_PROFIT, NON_PROFIT, GOVERNMENT"`

### Status Codes

| Code | Description |
|------|-------------|
| 200 | Success (GET, PATCH) |
| 201 | Created (POST) |
| 204 | Deleted (DELETE) |
| 400 | Bad Request — Invalid data |
| 401 | Unauthorized — Invalid API key |
| 404 | Not Found — Invalid request ID |
| 422 | Unprocessable Entity — Invalid format |

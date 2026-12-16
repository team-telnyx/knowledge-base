---
title: Telnyx Identity Verification Guide
summary: A comprehensive guide covering Telnyx Number Lookup, Verify API (SMS, voice,
  flashcall, DTMF), custom templates, fraud prevention, rate limiting, webhooks, and
  integration examples for secure 2FA flows.
sources:
- url: https://developers.telnyx.com/docs/identity/number-lookup
- url: https://developers.telnyx.com/docs/identity/number-lookup/quickstart
- url: https://developers.telnyx.com/docs/identity/verify
- url: https://developers.telnyx.com/docs/identity/verify/custom-templates
- url: https://developers.telnyx.com/docs/identity/verify/dtmf-confirm
- url: https://developers.telnyx.com/docs/identity/verify/integration-examples
- url: https://developers.telnyx.com/docs/identity/verify/quickstart
- url: https://developers.telnyx.com/docs/identity/verify/rate-limiting-fraud-prevention
- url: https://developers.telnyx.com/docs/identity/verify/receiving-webhooks
- url: https://developers.telnyx.com/docs/identity/verify/security-best-practices
updated_at: 2026-12-15T16:05:54Z
---

# Telnyx Identity Verification Guide

A comprehensive guide covering Telnyx Number Lookup, Verify API (SMS, voice, flashcall, DTMF), custom templates, fraud prevention, rate limiting, webhooks, and integration examples for secure 2FA flows.

## Number Lookup Overview

The Telnyx Number Lookup API returns real-time data about any phone number worldwide, including carrier, line type, portability, and caller name. Use it for routing, messaging, and fraud decisions before connecting or sending.

### What Number Lookup returns

Every lookup returns `country_code`, `national_format`, a normalized E.164 `phone_number`, and a `valid_number` boolean.

- **Carrier** — service provider (SPID) `name` and `normalized_carrier`.
- **Line type** — `mobile`, `fixed line`, `voip`, `toll free`, and more.
- **Mobile network** — `mobile_country_code` (MCC) and `mobile_network_code` (MNC) for mobile numbers on enabled accounts.
- **Portability (NANP)** — `ported_status`, `ported_date`, `lrn`, `ocn`, current/alternate SPID details, and geographic context (`city`, `state`). Full data requires Permitted NPAC User access.

### Requesting data

The optional `type` parameter selects datasets. Omit for base lookup (validation and formatting, portability, `valid_number`).

| type value | Returns |
| --- | --- |
| `carrier` | Carrier, line type, portability, and mobile network |
| `caller-name` | Registered caller name (CNAM) |
| `enhanced-caller-name` | Enhanced caller name with broader coverage + entity type |
| `caller-identity` | Name, postal address, and confidence score |

Example:

```
curl -X GET "https://api.telnyx.com/v2/number_lookup/+18005550199?type=carrier&type=caller-name&type=enhanced-caller-name" \
  -H "Authorization: Bearer $TELNYX_API_KEY"
```

See the [API Reference](https://api.telnyx.com/api-reference/number-lookup/lookup-phone-number-data) for full schemas.

## Verify API Overview

The Telnyx Verify API delivers one-time passwords (OTPs) and validates them across SMS, voice call, WhatsApp, and flash call channels. It handles code generation, delivery, expiration, and validation.

### How it works

1. Create a verification (POST with phone number and channel).
2. User receives the code.
3. Submit the code back to the Verify API.

### Verification methods

- `sms` — code sent via text message.
- `call` — code spoken aloud when answered.
- `flashcall` — code embedded in caller ID of a brief call.
- `dtmf_confirm` — user presses a single key (1) to confirm ownership; no verify endpoint call needed.

## Verify Profiles

A Verify Profile configures sender settings, code length, expiration, delivery preferences, and message templates for each channel. Create one profile per application or use case.

### Create a profile

```
curl -X POST https://api.telnyx.com/v2/verify_profiles \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -d '{"name":"my-app-sms","language":"en-US","sms":{"default_timeout_secs":300,"code_length":6}}'
```

Set `whitelisted_destinations` to restrict to specific countries and reduce fraud risk.

## Custom Templates

Create branded verification messages using the API.

```
curl -L 'https://api.telnyx.com/v2/verify_profiles/templates' \
  -H 'Authorization: Bearer $TELNYX_API_KEY' \
  -d '{"text":"Your {{app_name}} verification code is {{code}}. Do not share this code."}'
```

Supported variables: `{{app_name}}`, `{{code}}`.

Reference the template `id` when creating a Verify Profile via `messaging_template_id`.

## Rate Limiting and Fraud Prevention

Apply limits at multiple layers to protect against abuse.

### Recommended limits

| Scope | Limit | Window |
| --- | --- | --- |
| Per phone number | 3 attempts | 10 minutes |
| Per phone number | 5 attempts | 1 hour |
| Per IP address | 10 attempts | 1 hour |
| Per account/session | 5 attempts | 1 hour |

Use Redis for distributed, sliding-window rate limiting in production.

### SMS pumping prevention

- Configure `whitelisted_destinations` on your Verify profile.
- Require authentication before triggering a verification.
- Add CAPTCHA before the phone number input.
- Monitor for sequential numbers, unusual country codes, high failure rates, and burst traffic.

### Code security

| Code Length | Combinations | Brute-force time (3 attempts/min) |
| --- | --- | --- |
| 4 digits | 10,000 | ~55 hours |
| 5 digits | 100,000 | ~23 days |
| 6 digits | 1,000,000 | ~231 days |

Set short timeouts (300 seconds or less) and lock out after too many failed attempts.

### Webhook security

- Allowlist Telnyx IPs: `192.76.120.192/27`.
- Use HTTPS endpoints.
- Validate payload structure.
- Verify status server-side, never trust client-reported results.

## Webhooks

Configure webhooks on your Verify profile to receive real-time delivery and completion events.

### Delivery status events

- `verify.sent` — sent to upstream provider.
- `verify.delivered` — confirmed delivery.
- `verify.failed` — failure during sending.

Example delivery payload:

```
{
  "data": {
    "event_type": "verify.delivered",
    "payload": {
      "phone_number": "+13125000000",
      "delivery_status": "delivered",
      "status": "pending",
      "type": "sms"
    }
  }
}
```

## Integration Patterns

### Login 2FA

1. User enters credentials.
2. If they have 2FA enabled, POST `/v2/verifications/sms` with their phone number.
3. User enters the received code.
4. POST `/v2/verifications/by_phone_number/{number}/actions/verify` to validate.
5. Issue JWT token on success.

### Registration verification

1. Validate form input.
2. Send verification code via SMS.
3. User enters code.
4. Verify code and create account.

### Payment verification

1. Check payment amount against a threshold.
2. If above threshold, require verification before processing.
3. Verify code, then proceed with payment.

### DTMF confirmation

Useful for confirming Caller ID ownership or verifying landlines. The outbound call plays a TTS prompt; the user presses 1 to confirm. No verify endpoint call needed; results come via webhook (`verification.complete` with status `accepted`, `invalid`, `expired`, or `error`).

## Choosing a verification method

| Feature | SMS | Call | Flashcall | DTMF Confirm |
| --- | --- | --- | --- | --- |
| User action | Type code | Listen + type code | None | Press 1 |
| Code generated | Yes | Yes | Yes | No |
| Verify endpoint | Required | Required | Required | Not needed |
| Landline support | No | Yes | No | Yes |
| Fraud risk | SIM swap | Low | Low | Low |

Start with SMS for widest reach. Fall back to voice call if SMS isn't delivered. Use DTMF confirm for Caller ID verification.

## Security Checklist

- Per-phone and per-IP rate limits configured
- Country allowlist set on Verify profile
- CAPTCHA before verification trigger
- Authentication required before sending
- SMS pumping detection in place
- Appropriate code length (5-6 digits)
- Short timeout (300s or less)
- Max failed attempts lockout (5 attempts)
- Consistent responses to prevent enumeration
- HTTPS webhook endpoints
- Telnyx IP allowlisting for webhooks
- Server-side verification only

For foundational security concepts, see the [Security Best Practices](https://developers.telnyx.com/docs/identity/verify/security-best-practices) guide. For advanced fraud prevention strategies, refer to the [Rate Limiting & Fraud Prevention](https://developers.telnyx.com/docs/identity/verify/rate-limiting-fraud-prevention) documentation. Get started with the [Verify API quickstart](https://developers.telnyx.com/docs/identity/verify/quickstart).

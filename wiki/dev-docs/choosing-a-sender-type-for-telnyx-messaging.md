---
title: Choosing a Sender Type for Telnyx Messaging
summary: A guide to selecting the appropriate Telnyx messaging sender type — long
  code, toll-free, short code, RCS, or alphanumeric — based on use case, volume, registration
  requirements, and regional availability.
sources:
- url: https://developers.telnyx.com/docs/messaging/getting-started/choosing-your-sender-type
updated_at: 2026-12-15T16:16:11Z
---

# Choosing a Sender Type for Telnyx Messaging

A guide to selecting the appropriate Telnyx messaging sender type — long code, toll-free, short code, RCS, or alphanumeric — based on use case, volume, registration requirements, and regional availability.

## Use Case Decision Tree

Not sure which sender type fits? Start with your primary use case:

### Transactional / OTP / 2FA

**Best options:**
- **Toll-free** — Fast provisioning (2–3 days), high throughput, handset-level delivery receipts. Ideal for US/CA transactional messaging.
- **10DLC long code** — Good alternative if you want a local presence. Requires brand + campaign registration (2–3 business days).
- **Short code** — Best for very high volume (200+ MPS). Longer provisioning (2–6 weeks) and higher cost.

For OTP/2FA specifically, see our [Two-Factor Authentication guide](https://developers.telnyx.com/docs/messaging/messages/2fa).

### Marketing (A2P)

**Best options:**
- **10DLC long code** — Required for A2P marketing in the US. Register your brand and campaign through [10DLC registration](https://developers.telnyx.com/docs/messaging/10dlc/quickstart).
- **Toll-free** — Good for mixed marketing + transactional. Requires [toll-free verification](https://developers.telnyx.com/docs/messaging/toll-free-verification).
- **Short code** — Premium option for brand recognition and highest throughput.
- **RCS** — Rich media cards, carousels, and suggested actions for supported devices.

### Two-Way Conversational

**Best options:**
- **10DLC long code** — Local number feel, supports voice + SMS on the same number.
- **Toll-free** — Works well for two-way if local presence isn't important.
- **RCS** — Rich interactive experience with read receipts, typing indicators, and suggested replies.

Alphanumeric sender IDs are **one-way only** — recipients cannot reply.

### International / Branding

**Best options:**
- **Alphanumeric sender ID** — Supported in 100+ countries. No number procurement needed. Great for brand recognition internationally.
- **Local long codes** — Required in some countries. Use the coverage checker below for availability.

US toll-free and short code numbers only work for US/CA destinations. For international, use alphanumeric IDs or local numbers.

### Rich Media / RCS

**Best options:**
- **RCS** — Full rich media support: images, video, carousels, suggested actions, branded sender profiles.
- **MMS via long code/toll-free** — Image and video support for US/CA only.

See our [RCS Getting Started guide](https://developers.telnyx.com/docs/messaging/messages/rcs-getting-started) for details.

## Sender Comparison

### Capabilities at a Glance

| Feature | 10DLC Long Code | Toll-Free | Short Code | RCS | Alphanumeric |
| --- | --- | --- | --- | --- | --- |
| Brand Recognition | Local number | Brand | Brand | Brand (verified) | Brand name |
| Throughput | 3–75 MPS* | 3–150 MPS | 200+ MPS | 100+ MPS | 100+ MPS |
| Daily Volume Limits | 10K–200K (T-Mobile)** | Unlimited | Unlimited | Unlimited | Unlimited |
| Two-Way Messaging | Yes | Yes | Yes | Yes | No |
| Voice Support | Yes | Yes | No | No | No |
| Delivery Receipts | Carrier only | Handset | Handset | Handset | Handset |
| MMS Support | US/CA only | US/CA only | US/CA only | Rich media | No |
| Opt-Out Management | Telnyx managed | Network managed | Telnyx managed | Telnyx managed | N/A |

* Throughput varies based on TCR Trust Score. ** T-Mobile daily limits based on TCR brand score; can be increased upon request.

### Registration & Cost Comparison

| Aspect | 10DLC Long Code | Toll-Free | Short Code | RCS | Alphanumeric |
| --- | --- | --- | --- | --- | --- |
| Provisioning Time | 2–3 business days | 2–3 business days | 2–6 weeks | 6–10 weeks | Instant |
| Registration Required | Brand + Campaign (TCR) | Toll-free verification | Carrier approval | Google verification | None |
| Number Cost | Low (~$1/mo) | Low (~$2/mo) | High (~$500–1000/mo) | Agent setup fee | Free |
| Per-Message Cost | Standard rates | Standard rates | Premium rates | Standard rates | Standard rates |
| Renewal/Ongoing | Annual brand vetting | One-time verification | Monthly lease | Ongoing | None |

## Regional Considerations

- **10DLC** is required for A2P messaging to US mobile numbers (enforced by carriers since 2023)
- **Toll-free** numbers work for both US and CA
- **Short codes** are country-specific (US short codes don't work in CA and vice versa)
- **MMS** is supported on long code, toll-free, and short code
- **RCS** is available for Android users
- **Alphanumeric sender IDs** are widely supported and commonly used
- Some countries require pre-registration of alphanumeric IDs (e.g., UK, France)
- **Local long codes** may be required for two-way messaging
- Short codes are available in select markets
- GDPR compliance required for all messaging
- Some carriers require pre-approved sender IDs or templates
- WhatsApp is dominant in some regions — consider RCS as an alternative rich channel
- Regulations vary significantly by country
- **India** requires DLT registration and approved templates
- **Australia** supports alphanumeric IDs and local numbers
- Some countries require a local entity for number procurement

Use the [coverage tool](https://portal.telnyx.com) to check which sender types are available for your destination country.

## Quick Start: Send Your First Message

Once you've chosen your sender type, sending a message uses the same API regardless of sender. The `from` field determines your sender type automatically:

- **Phone number** (`+15551234567`) → Long code or toll-free
- **Short code** (`12345`) → Short code
- **Alphanumeric** (`MyBrand`) → Alphanumeric sender ID

You can also use a [Messaging Profile](https://developers.telnyx.com/docs/messaging/messages/configuration-and-usage) to let Telnyx select the best sender from your number pool.

Example cURL:

```
curl -X POST https://api.telnyx.com/v2/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "+15551234567",
    "to": "+15559876543",
    "text": "Hello from Telnyx!"
  }'
```

## Next Steps

- Complete guide to sending your first SMS/MMS.
- Configure number pools, webhooks, and features.
- Understand throughput tiers and daily caps.

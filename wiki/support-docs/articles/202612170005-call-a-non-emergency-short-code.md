---
title: "Call a non-emergency short code"
summary: "A short code such as 311 connects a caller to a local service. Whether a call can be routed depends on the code and the originating number. Use the caller ID your phone system actually sends when checking availability."
sources:
- url: "https://support.telnyx.com/en/articles/202612170005-call-a-non-emergency-short-code"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170005-call-a-non-emergency-short-code.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170005-call-a-non-emergency-short-code.md -->

# Call a non-emergency short code

A short code such as **311** connects a caller to a local service. Whether a call can be routed depends on the code and the originating number. Use the caller ID your phone system actually sends when checking availability.

For emergency dialing and emergency test numbers, see [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers) and the [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide).

## Find the service you need

These are common US examples. A code can reach a different service in another country, and local availability varies.

| Dial | Service | Example use |
| --- | --- | --- |
| 311 | Municipal services | Report a pothole to the city. |
| 411 | Directory assistance | Look up a telephone number. Charges may apply. |
| 511 | Traveler information | Check local road closures. |
| 611 | Carrier customer service | Reach a participating carrier’s service line. |
| 711 | Telecommunications relay service | Connect through a relay operator. |
| 811 | Utility location | Request underground utility markings before digging. |

---

## If a SIP call returns D59

**D59** means the special-number destination is unsupported for the originating number. For example, a successful 311 call from one city does not establish that the same code will work from a number in another area.

1. Check the caller ID in the failed call. Confirm its country and the area it serves.

2. Check that the local service provider offers that code in the area. Ask whether it has a full-length number you can dial if the short code is unavailable.

3. If you expect coverage, send Telnyx Support the originating number, the short code, the call time with time zone, and the SIP Call-ID. Ask them to confirm availability for that combination.

---

## If a Call Control request returns D37

**D37** is a Call Control API error. It means the requested special-number destination is not permitted for that request.

If your application needs to reach a service such as 711, contact Telnyx Support with the originating number, destination and API error so they can check whether your intended use is supported. [Telnyx response and API error reference](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes)

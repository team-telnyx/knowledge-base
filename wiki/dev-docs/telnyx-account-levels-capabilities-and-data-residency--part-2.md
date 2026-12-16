---
title: Telnyx Account Levels, Capabilities, and Data Residency
summary: Telnyx accounts advance through Pretrial, Trial, Paid, Verified, and Enterprise
  tiers, each raising throughput, unlocking products, and changing API restrictions.
  This page covers account creation, tier upgrade criteria, per-tier privileges and
  limitations, using trial accounts, data locality, and regional endpoints.
sources:
- url: https://developers.telnyx.com/docs/account-setup/account-upgrade
- url: https://developers.telnyx.com/docs/account-setup/create-account
- url: https://developers.telnyx.com/docs/account-setup/data-locality
- url: https://developers.telnyx.com/docs/account-setup/levels-and-capabilities
- url: https://developers.telnyx.com/docs/account-setup/levels-and-capabilities/paid
- url: https://developers.telnyx.com/docs/account-setup/levels-and-capabilities/pretrial
- url: https://developers.telnyx.com/docs/account-setup/levels-and-capabilities/trial
- url: https://developers.telnyx.com/docs/account-setup/levels-and-capabilities/verified
- url: https://developers.telnyx.com/docs/account-setup/regional-endpoints
- url: https://developers.telnyx.com/docs/account-setup/signup
- url: https://developers.telnyx.com/docs/account-setup/using-trial-account
updated_at: 2026-12-15T16:33:01Z
---

# Telnyx Account Levels, Capabilities, and Data Residency

*Part 2 of 2 — see also: [Part 1](telnyx-account-levels-capabilities-and-data-residency--part-1.md)*

Telnyx accounts advance through Pretrial, Trial, Paid, Verified, and Enterprise tiers, each raising throughput, unlocking products, and changing API restrictions. This page covers account creation, tier upgrade criteria, per-tier privileges and limitations, using trial accounts, data locality, and regional endpoints.

## Verified Tier

Sitting between Paid and Enterprise, the Verified tier is required for high-volume production traffic. You must meet all Paid criteria plus pass KYC and the AI agent evaluation.

**Access:** Full access except where restricted below.

**Numbers:** No access to number blocks or LRN migration.

**Account features:** Payment methods include credit card, PayPal, and BTC. No ManagED Accounts or DDoS mitigation access.

A small number of features still require Enterprise qualification—qualification by the Telnyx sales team is required. [Contact Telnyx](https://telnyx.com/contact-us) to upgrade. See Verified Account for the full restriction list.

## Data Locality

Data Locality lets you choose the geographic region where your Telnyx data is stored at rest. Available regions:

| Region | Location | Default |
|---|---|---|
| US | United States | Yes |
| EU | Germany | No |
| APAC | Australia | No |
| Middle East | UAE | No |
| CA | Canada | No |

Covered data types include CDRs, MDRs, conference records, forking CDRs, media storage (recordings), Premium AMD, Speech-to-Text, Verify, Video, WhatsApp, and Wireless.

To select a region: log into the [Mission Control Portal](https://portal.telnyx.com), go to Account settings → Profile, scroll to Data Storage Location, select a country, and click Save Location. This setting can only be changed once and cannot be undone. After saving, Telnyx migrates your data to the new location; some features may be temporarily unavailable during migration (a few minutes to several hours). All existing accounts default to US.

See Regional Endpoints for pairing a regional endpoint with Data Locality to achieve both in-region processing and storage.

## Regional Endpoints and the EU PoP

Telnyx operates API endpoints in multiple regions to route request processing and reduce latency. A regional endpoint (e.g., `api.telnyx.eu`) routes processing through that region’s infrastructure, though processing location is not contractually guaranteed. Data Locality governs storage, not the endpoint.

| Endpoint | Region | Primary processing site |
|---|---|---|
| `api.telnyx.com` | North America | US (Ashburn, Chicago, San Jose) |
| `api.telnyx.eu` | Europe | Frankfurt, Germany |
| `api.telnyx.com.au` | APAC | Sydney, Australia |
| `api.telnyx.ca` | Canada | Toronto |
| `api.telnyx.me` | Middle East | Dubai, UAE |

All endpoints serve the same REST API under `/v2` with the same API keys, request/response shapes, and webhook payloads. To change regions, change the base URL—no other integration changes required. Product availability varies by region:

| Product | `api.telnyx.eu` behavior |
|---|---|
| SMS / MMS | Supported via Frankfurt region |
| Voice API / Call Control | Supported; set AnchorSite® to an EU site; conferences/queues cannot span regions |
| TeXML | Supported via EU media sites |
| Inference (AI) | Supported via EU GPU region (Paris); per-request pinning available |
| WhatsApp | Not regionally deployed; processed by US WhatsApp service |

WhatsApp traffic sent to `api.telnyx.eu` is processed by the US service; contact the account team for strict EU WhatsApp residency.

SDKs default to `https://api.telnyx.com/v2`; override with the `base_url`/`baseURL` client option or configuration setters ([source](https://developers.telnyx.com/docs/account-setup/regional-endpoints)). Voice and SIP use AnchorSite® configuration—see [Voice API Services in Europe](https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-services-in-europe) and [AnchorSite Configuration](https://developers.telnyx.com/docs/voice/sip-trunking/routing/anchorsite-configuration).

Rate limits are counted per region; a 429 on one endpoint does not indicate another region’s limit state. See [API rate limiting](https://developers.telnyx.com/docs/development/api-fundamentals/reliability/rate-limiting) for headers and recovery.

For GDPR and EU data residency, processing in the EU is achieved by sending to `api.telnyx.eu` (subject to failover), and storage in the EU by setting Data Locality to Germany. The storage leg is a hard control; processing routing is subject to failover. Applications needing both combine both controls. Telnyx does not guarantee blanket EU-only processing for all products—review product sections and contractual terms.

## Frequently Asked Questions

**Which products require Verified rather than Paid?**
Cross-reference Paid Account and Verified Account for items marked “No access” that move between tiers.

**Why does my outbound voice call play a fraud warning?**
The Paid tier (and Pretrial/Trial) prepends an automated-call announcement to machine-generated voice traffic across `/v2/calls`, its call control actions, and TeXML `Play`/`Say` verbs. Removed once the account reaches Verified.

**Can I order numbers from any country?**
Paid-tier number ordering is limited to local numbers whose country code matches the account’s country of origin. Pretrial and Trial tiers have stricter limits documented above.

**What features require Enterprise qualification?**
See the Verified tier section above for items that remain enterprise-only. Paid and Trial sections document features that unlock at higher tiers.

**Where do I ask a question this page doesn’t answer?**
For specific dollar amounts, billing holds, contract terms, BAAs, refund timelines, KYC documentation requirements, and upgrade timelines, contact Telnyx support from the [portal](https://portal.telnyx.com) or via [telnyx.com/contact-us](https://telnyx.com/contact-us).

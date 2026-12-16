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

*Part 1 of 2 — see also: [Part 2](telnyx-account-levels-capabilities-and-data-residency--part-2.md)*

Telnyx accounts advance through Pretrial, Trial, Paid, Verified, and Enterprise tiers, each raising throughput, unlocking products, and changing API restrictions. This page covers account creation, tier upgrade criteria, per-tier privileges and limitations, using trial accounts, data locality, and regional endpoints.

## Account Creation and Signup

To use Telnyx services, create an account at [telnyx.com/sign-up](https://telnyx.com/sign-up). Enter contact info, company details, and a secure password, then verify your email address via the confirmation link. Access the [Mission Control Portal](https://portal.telnyx.com) to complete onboarding. New accounts receive free testing credits.

Every signup is subjected to trust and safety checks: domain age, domain reputation, host reputation, IP reputation, signup origin, and reCAPTCHA. Any failed check causes the attempt to be unsuccessful. Some attempts also require mobile number validation and KYC documentation verification. See Account Signup for details.

## Account Tier Framework and Upgrade

For a successful signup, the account falls into one of two frameworks: Level 1/Level 2, or the Pretrial-Trial-Paid-Verified-Enterprise (PTPVE) framework. An account is in the Level 1/Level 2 framework when a verification page exists in the Mission Control Portal; otherwise it follows the PTPVE framework. The level is an organizational attribute: if paid, all organization members share those privileges and limits.

The PTPVE tiers are:

- **Pretrial** — earliest state for platform evaluation without a payment method. Provides USD $25 in AI credits with heavy restrictions.
- **Trial** — usable sandbox with USD $5 in testing credit and basic product access for integration and PoCs.
- **Paid** — production-grade throughput, full number ordering (subject to geographic limits), and access to most products.
- **Verified** — required for high-volume production traffic. Adds KYC, AI agent evaluation, and additional payment methods.
- **Enterprise** — available by qualification through the Telnyx sales team for features remaining gated at Verified. [Contact Telnyx](https://telnyx.com/contact-us) to begin.

### Prerequisites and criteria

Before requesting an upgrade, confirm these prerequisites from your account side are in good standing: a verified email address, an active 2FA method, and (for Paid and Verified) a payment method, verified mobile number, and Provided Service Address. For Verified: pass KYC and the AI agent evaluation.

| Criteria | Pretrial | Trial | Paid | Verified |
|---|---|---|---|---|
| Verified email | ✓ | ✓ | ✓ | ✓ |
| Passed fraud review | | ✓ | ✓ | ✓ |
| Verified mobile number | | | ✓ | ✓ |
| Paid with CC/Debit Card | | | ✓ | ✓ |
| Enabled 2FA | | | ✓ | ✓ |
| Provided Service Address | | | ✓ | ✓ |
| Passed KYC | | | | ✓ |
| Passed AI agent eval | | | | ✓ |

The most common upgrade is Trial → Paid. The portal flow at [portal.telnyx.com](https://portal.telnyx.com/#/account/account-levels) collects each missing requirement. After upgrading, the Account → Levels page shows the new tier and unlocked capabilities. See Account Upgrade for the full walkthrough.

### Machine-generated voice fraud warning

Pretrial, Trial, and Paid tiers prepend an automated-call announcement to all machine-generated voice traffic (“This is an automated call generated on the Telnyx platform, please report any abuse to fraud@telnyx.com”). This affects `/v2/calls`, its call control actions (transfer, gather, playback, speak), and TeXML `Play` and `Say` verbs. The announcement is removed at the Verified tier.

## Pretrial Tier

**Testing credit:** USD $25 in AI credits (usable with Cloud Storage, subject to limitations). AI Assistant creation and Inference require Trial or higher.

**Numbers:** Full number display limited to USA local numbers only; others redacted. Ordering limited to 1 USA local number per pretrial account lifetime (reclaimed within 30 days if not upgraded, no port-out). No reservation, porting, or bundles.

**Messaging:** 1 messaging profile. Outbound: long code only, destination limited to verified number, capped at 10 messages/day. Inbound: from verified number only.

**Verify:** No access.

**Voice:** 1 TeXML Application, 1 outbound voice profile, dialing only verified number, 2 concurrent outbound calls, 10 minutes max per call. Limited to 10 outbound calls/day. No Call Control Applications, Microsoft Operator Connect, Direct Routing, or Zoom Phone Provider Exchange. Same fraud warning announcement as other pre-Verified tiers.

**LRN/Number Lookup:** No access.

**Cloud Storage:** Non-public policies/ACLs, 5-minute TTL on pre-signed URLs, limited to free-tier capacity.

**Wireless:** No access.

**Account features:** No organizations/sub-users, ManagED Accounts, payment methods, billing groups, or DDoS mitigation. Limited to 1 API key.

## Trial Tier

**Testing credit:** USD $5 in testing credit.

**Numbers:** 1 verified number, 10 changes per lifetime, 15 delivery attempts per lifetime. Number searching shows only local numbers of account’s country of origin in full +E164; others redacted. Ordering limited to 1 local number of country of origin per lifetime (reclaimed within 30 days, no port-out). Porting limited to 50 portability check attempts. No proprietary rights to trial numbers.

**Messaging:** 1 messaging profile. Outbound: long code, destination limited to verified number, capped at 100 messages/day. Inbound: from verified number only.

**Verify:** 1 profile, SMS only, destination limited to verified number, max 50 verifications/day.

**Voice:** 1 instance per connection type, 1 outbound voice profile, dialing only verified number, 2 concurrent outbound calls, 10 minutes max per call. Limited to 100 outbound calls/day and 10/hour. Same fraud warning announcement. No Microsoft Operator Connect, Direct Routing, or Zoom Phone. No LRN/Number Lookup.

**Cloud Storage:** Non-public policies/ACLs, 5-minute TTL on pre-signed URLs, limited to free-tier capacity.

**Wireless:** No physical SIM registration or eSIM purchase.

**Account features:** No organizations/sub-users or ManagED Accounts. Limited to credit cards. No billing groups or DDoS mitigation. Limited to 1 API key.

### Using Your Trial Account

A verified mobile number is essential to test Voice and Messaging—use a mobile phone number you control. Keep within trial limits on delivery attempts and number changes; upgrade (Account Upgrade) when the allowance is depleted. Search results show only local-to-signup-origin numbers in full +E164. Only one phone number order is allowed during trial regardless of outcome. Use the [SIP Trunking](https://developers.telnyx.com/docs/voice/sip-trunking/get-started), [Programmable Voice](https://developers.telnyx.com/docs/voice/programmable-voice/get-started), or [TeXML](https://developers.telnyx.com/docs/voice/programmable-voice/texml-setup) tutorials to place calls, and the [Send Message](https://developers.telnyx.com/docs/messaging/messages/send-message) tutorial to send SMS. Outbound messages and calls must target your verified number; check Trial Account for detailed limits.

## Paid Tier

**Access:** Full access except where restricted below.

**Numbers:** No access to number blocks. Ordering limited to local numbers whose country code matches the account’s country of origin. No LRN migration.

**Messaging:** No access to 10DLC, Toll-Free verification, or hosted messaging.

**Voice:** Limited set of outbound destination country codes. Limited to 5 concurrent outbound calls across all connection types. Limited to 100 outbound calls/day and 10/hour. Same fraud warning announcement as lower tiers.

**Cloud Storage:** Non-public policies/ACLs. 5-minute TTL on pre-signed URLs.

**Account features:** Payment methods include credit card and PayPal. No ManagED Accounts or DDoS mitigation access.

Some products remain gated to Verified and Enterprise tiers—cross-reference Paid Account and Verified Account for items marked “No access”. The Paid tier is production-grade but the fraud warning announcement on voice calls is removed once the account reaches Verified.

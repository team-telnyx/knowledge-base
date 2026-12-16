---
title: Ordering SIM Cards
summary: Telnyx offers physical SIMs ordered through Mission Control and eSIMs purchased
  instantly via portal or API. Both require registration or activation codes respectively,
  then become standard SIM Card resources managed through the API.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/ordering-sims
updated_at: 2026-12-15T16:11:49Z
---

# Ordering SIM Cards

Telnyx offers physical SIMs ordered through Mission Control and eSIMs purchased instantly via portal or API. Both require registration or activation codes respectively, then become standard SIM Card resources managed through the API.

## Physical SIMs

Physical SIM orders are placed through [Mission Control](https://portal.telnyx.com/#/wireless/buy-sim-cards) — ordering is not available via API.

1. **Order** — Set quantity, add to cart, and check out. Telnyx ships triple-cut SIM cards (2FF/3FF/4FF) to your address.
2. **Register** — Each physical SIM has a 10-digit registration code printed on the card. Register via the portal ([Register SIM Cards](https://portal.telnyx.com/#/wireless/buy-sim-cards) tab, manual or CSV) or the API via [`POST /actions/register/sim_cards`](https://developers.telnyx.com/api-reference/sim-cards/register-sim-cards). During registration you assign a SIM Card Group and optional tags.
3. **Enable** — Once registered, activate the SIM on the network via [`POST /sim_cards/{id}/actions/enable`](https://developers.telnyx.com/api-reference/sim-cards/request-a-sim-card-enable) or the portal.

After registration, the SIM appears as a standard SIM Card resource. All further management is via the API.

## eSIMs

eSIMs are downloadable SIM profiles for consumer devices (phones, tablets, laptops) — not embedded SIM hardware. For eUICC hardware solutions, contact [Sales](https://telnyx.com/contact-us).

Purchase through [Mission Control](https://portal.telnyx.com/#/wireless/buy-esims) or the API (`POST /actions/purchase_esims`):

- **Portal** — Set quantity, assign a SIM Card Group, choose initial status, add tags. $0.70 activation fee per eSIM. No cart — purchase is immediate.
- **API** — [`POST /actions/purchase/esims`](https://developers.telnyx.com/api-reference/sim-cards/purchase-esims). Same parameters, same instant provisioning.

Either way, you get an activation code immediately. Provide it to the device via QR code or direct input for OTA provisioning. No shipping, no registration step.

Until the eSIM is installed, you can fetch its activation code again with [`GET /sim_cards/{id}/activation_code`](https://developers.telnyx.com/api-reference/sim-cards/get-activation-code-for-an-esim).

eSIM activation codes are one-time use. If the device loses the profile, you need a new eSIM purchase — you can't re-download the same profile.

After provisioning, eSIMs become the same SIM Card resource as physical SIMs. All API operations are identical.

## Next Steps

Once you have SIMs in your account, see Lifecycle for state management (enable, disable, standby, delete) and [SIM Card Groups](sim-card-groups.md) for fleet configuration.

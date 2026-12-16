---
title: Telnyx IoT SIM Mobile Voice
summary: Enable native cellular voice on Telnyx SIM cards via the Wireless SIM card
  APIs, with voice features configured through the Mobile Phone Number API and voice
  application routing via the Mobile Voice Connection API.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/voice-enabled-iot
updated_at: 2026-12-15T16:12:44Z
---

# Telnyx IoT SIM Mobile Voice

Enable native cellular voice on Telnyx SIM cards via the Wireless SIM card APIs, with voice features configured through the Mobile Phone Number API and voice application routing via the Mobile Voice Connection API.

## Overview

Mobile Voice is enabled on the SIM via the Wireless SIM card APIs. Once enabled, features on the assigned number are configured via the Mobile Phone Number API, and the voice application is configured via the Mobile Voice Connection API.

Enable native cellular voice on Telnyx SIMs. The assigned number is pre-provisioned: customers cannot select or change it today, and only +1 (US) numbers are supported — international numbers and number selection are coming.

## Requirements and limitations

- All SIMs are eligible for Mobile Voice.
- The device must be VoLTE-capable and register on IMS before native calling works.
- Mobile Voice is currently supported in the US on the major carriers — AT&T, T-Mobile, and Verizon. It may work on other networks, but this is not guaranteed.

## Enable and disable voice

Mobile Voice is enabled per-SIM. The following actions are available:

| Action | Endpoint |
|:-------|:---------|
| Enable Voice | `POST /sim_cards/{id}/actions/enable_voice` |
| Bulk Enable Voice | `POST /sim_cards/actions/bulk_enable_voice` |
| Disable Voice | `POST /sim_cards/{id}/actions/disable_voice` |
| Bulk Disable Voice | `POST /sim_cards/actions/bulk_disable_voice` |

Enable and disable actions run asynchronously as SIM Card Actions. Bulk actions target a SIM card group (`sim_card_group_id`). Check the resulting status via [Get SIM card](https://developers.telnyx.com/api-reference/sim-cards/get-sim-card) (or the SIM Card Action itself).

`enable_voice` accepts an optional `connection_id`. If omitted, a default Mobile Voice Connection is created and assigned automatically — so an enable always ends up tied to a connection (routing and webhooks apply once you configure that default connection, or pass your own `connection_id`).

Once voice is enabled, native calling works on the SIM: inbound calls ring the device, and outbound calls present the assigned number as caller ID.

## Configure features and voice application

Configure features on the assigned number and the voice application:

- Features on the number (forwarding, recording, screening, noise suppression): see Mobile Phone Numbers and Forwarding, Recording & Screening.
- The voice application behind the number (webhooks, routing): configure via the Mobile Voice Connection API. Outbound call recording is configured on the Outbound Voice Profile attached to the connection.

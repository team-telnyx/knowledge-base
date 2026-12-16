---
title: IoT SIM Mobile Phone Numbers and Voice
summary: Telnyx assigns a real +E.164 mobile phone number to each IoT SIM. Enabling
  Mobile Voice activates native calling with inbound rings and caller ID presentation;
  voice is toggled per-SIM via dedicated action endpoints (single and bulk) rather
  than field patches, and the assigned number can be listed, retrieved, and updated
  along with configurable call settings alongside an optional Mobile Voice Connection.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/mobile-phone-numbers
updated_at: 2026-12-15T16:11:41Z
---

# IoT SIM Mobile Phone Numbers and Voice

Telnyx assigns a real +E.164 mobile phone number to each IoT SIM. Enabling Mobile Voice activates native calling with inbound rings and caller ID presentation; voice is toggled per-SIM via dedicated action endpoints (single and bulk) rather than field patches, and the assigned number can be listed, retrieved, and updated along with configurable call settings alongside an optional Mobile Voice Connection.

## Mobile Phone Number Overview

Telnyx assigns a Mobile Phone Number to each IoT SIM — a real +E.164 number. Enabling Mobile Voice activates native calling for that number: inbound calls ring the device natively, and outbound calls present the number as caller ID. The List Numbers endpoint returns all numbers assigned to SIMs in your fleet, regardless of Mobile Voice state; the Mobile Voice enabled/disabled status itself is returned by the Get SIM card and Get SIM cards endpoints.

## Enabling Voice

Voice is enabled per-SIM via action endpoints, not by patching a field.

| Action | Endpoint |
|:-------|:---------|
| [Enable Voice](/api-reference/sim-cards/request-enabling-voice-on-a-sim-card) | `POST /sim_cards/{id}/actions/enable_voice` |
| [Disable Voice](/api-reference/sim-cards/request-disabling-voice-on-a-sim-card) | `POST /sim_cards/{id}/actions/disable_voice` |
| [Bulk Enable Voice](/api-reference/sim-cards/request-bulk-enabling-voice-on-sim-cards) | `POST /sim_cards/actions/bulk_enable_voice` |
| [Bulk Disable Voice](/api-reference/sim-cards/request-bulk-disabling-voice-on-sim-cards) | `POST /sim_cards/actions/bulk_disable_voice` |

The `enable_voice` action accepts an optional `connection_id` to associate with a Mobile Voice Connection. If omitted, a default Mobile Voice Connection is created and assigned automatically — an enable is never connectionless.

## Managing Phone Numbers

Once voice is enabled, manage the assigned number via these endpoints:

| Action | Endpoint |
|:-------|:---------|
| [List Numbers](/api-reference/mobile-phone-numbers/list-mobile-phone-numbers) | `GET /mobile_phone_numbers` |
| [Get Number](/api-reference/mobile-phone-numbers/retrieve-a-mobile-phone-number) | `GET /mobile_phone_numbers/{id}` |
| [Update Number](/api-reference/mobile-phone-numbers/update-a-mobile-phone-number) | `PATCH /mobile_phone_numbers/{id}` |

### Configurable Number Settings

| Setting | Description |
|:--------|:------------|
| `call_forwarding` | Forward calls always or on failure |
| `call_recording` | Record inbound calls |
| `caller_id_name_enabled` | Enable CNAM lookup on outbound calls |
| `cnam_listing` | Register business name for inbound CNAM display |
| `noise_suppression` | AI noise reduction on calls |
| `inbound_call_screening` | Filter inbound calls before connecting |
| `connection_id` | Associate with a Mobile Voice Connection (optional; omitting it on an update leaves the current association unchanged) |
| `customer_reference` | Your own reference string |
| `tags` | Arbitrary tags for filtering |
| `inbound` / `outbound` | Routing configuration per direction |

## Mobile Voice Connection

The voice application attached to a number — controls webhooks, API version, and routing.

| Action | Endpoint |
|:-------|:---------|
| [List Connections](/api-reference/mobile-voice-connections/list-mobile-voice-connections) | `GET /mobile_voice_connections` |
| [Create Connection](/api-reference/mobile-voice-connections/create-a-mobile-voice-connection) | `POST /mobile_voice_connections` |
| [Get Connection](/api-reference/mobile-voice-connections/retrieve-a-mobile-voice-connection) | `GET /mobile_voice_connections/{id}` |
| [Update Connection](/api-reference/mobile-voice-connections/update-a-mobile-voice-connection) | `PATCH /mobile_voice_connections/{id}` |
| [Delete Connection](/api-reference/mobile-voice-connections/delete-a-mobile-voice-connection) | `DELETE /mobile_voice_connections/{id}` |

### Connection Settings

| Setting | Description |
|:--------|:------------|
| `webhook_event_url` | Where call events are sent |
| `webhook_event_failover_url` | Backup URL if primary fails |
| `webhook_timeout_secs` | How long to wait for webhook response |
| `outbound` / `inbound` | Routing configuration per direction |
| `active` | Whether the connection is active |

For full field details and request schemas, see the Telnyx API reference at https://developers.telnyx.com/docs/iot-sim/mobile-phone-numbers

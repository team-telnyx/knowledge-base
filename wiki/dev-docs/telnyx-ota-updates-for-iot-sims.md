---
title: Telnyx OTA Updates for IoT SIMs
summary: OTA (Over-The-Air) updates allow Telnyx to remotely push SIM-level configuration
  changes—such as IMSI profile switches, network preference changes, and applet settings—to
  IoT SIMs without requiring physical access. Updates are delivered to the SIM's on-card
  applet when the device next connects to the network.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/ota-updates
updated_at: 2026-12-15T16:11:53Z
---

# Telnyx OTA Updates for IoT SIMs

OTA (Over-The-Air) updates allow Telnyx to remotely push SIM-level configuration changes—such as IMSI profile switches, network preference changes, and applet settings—to IoT SIMs without requiring physical access. Updates are delivered to the SIM's on-card applet when the device next connects to the network.

## What Gets Updated

OTA updates handle SIM-level configuration only — not device firmware. Supported changes include IMSI profile switches, network preference changes, and applet settings. Each update includes a `type` field describing the operation source and what changed, along with a `settings` JSON object containing the specific modifications applied.

## Tracking Updates

List all updates for your fleet with `GET /ota_updates`, or inspect a specific update using `GET /ota_updates/{id}`. Each update object includes:

| Field | Description |
|:------|:------------|
| `sim_card_id` | Target SIM identifier |
| `type` | Operation type — relates to the source of the request |
| `status` | Current state of the update (e.g. pending, complete, failed) |
| `settings` | JSON object with the specific changes applied |
| `created_at` | Timestamp when the update was initiated |

For the complete, current API response format, see the [Get OTA Updates](https://developers.telnyx.com/docs/api/ota-updates/get-ota-updates) and [Get OTA Update](https://developers.telnyx.com/docs/api/ota-updates/get-ota-update) reference endpoints.

## How It Works

1. Telnyx queues the update for the target SIM.
2. On the next device network attach, the SIM's on-card applet receives the update.
3. The update applies automatically, and the `status` transitions from pending to complete (or failed) if applicable.

Immediate delivery cannot be forced — it depends on when the device next connects. For always-on devices, delivery is near-instant. For devices that sleep or power cycle, the update is applied on the next wake cycle.

## Multi-IMSI Context

The most common OTA operation is IMSI profile switching. Telnyx SIMs carry multiple IMSIs, and the on-card applet auto-selects the best profile per location. OTA updates can override this auto-selection or push new IMSI profiles when Telnyx adds carrier partnerships. This lets fleets adapt to coverage or partner changes without physical SIM replacement.

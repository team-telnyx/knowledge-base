---
title: IoT SIM Data Usage Notifications
summary: Configure and monitor data usage alerts for Telnyx IoT SIM cards, including
  group and per-SIM data limits, per-SIM usage notifications via the API, and consumption
  monitoring across groups, individual SIMs, and the Telnyx portal.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/data-usage-notifications
updated_at: 2026-12-15T16:11:28Z
---

# IoT SIM Data Usage Notifications

Configure and monitor data usage alerts for Telnyx IoT SIM cards, including group and per-SIM data limits, per-SIM usage notifications via the API, and consumption monitoring across groups, individual SIMs, and the Telnyx portal.

## Data Limits

Data limits can be set at two levels:

- **Group level** — Set via `PATCH /sim_card_groups/{id}`. All SIMs in the group share the limit, and SIMs exceeding it enter the `data_limit_exceeded` state. Limits reset monthly. [Update a SIM Card Group](https://developers.telnyx.com/api-reference/sim-card-groups/update-a-sim-card-group)
- **SIM level** — Set via `PATCH /sim_cards/{id}`. Allows a per-SIM `data_limit` override. [Update a SIM Card](https://developers.telnyx.com/api-reference/sim-cards/update-a-sim-card)

## Per-SIM Usage Notifications

Set a threshold on individual SIMs to receive notifications before they hit their data limit.

| Action | Endpoint |
|:-------|:---------|
| [List Notifications](https://developers.telnyx.com/api-reference/sim-cards/list-sim-card-data-usage-notifications) | `GET /sim_card_data_usage_notifications` |
| [Create Notification](https://developers.telnyx.com/api-reference/sim-cards/create-a-new-sim-card-data-usage-notification) | `POST /sim_card_data_usage_notifications` |
| [Get Notification](https://developers.telnyx.com/api-reference/sim-cards/get-a-single-sim-card-data-usage-notification) | `GET /sim_card_data_usage_notifications/{id}` |
| [Update Notification](https://developers.telnyx.com/api-reference/sim-cards/updates-information-for-a-sim-card-data-usage-notification) | `PATCH /sim_card_data_usage_notifications/{id}` |
| [Delete Notification](https://developers.telnyx.com/api-reference/sim-cards/delete-sim-card-data-usage-notifications) | `DELETE /sim_card_data_usage_notifications/{id}` |

## Monitoring Consumption

- **Per group** — `GET /sim_card_groups/{id}` returns `consumed_data`.
- **Per SIM** — Visible in the SIM card detail response.
- **Portal** — The Settings page shows real-time consumption per group.

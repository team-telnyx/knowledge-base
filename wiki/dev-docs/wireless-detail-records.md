---
title: Wireless Detail Records
summary: Wireless Detail Records (WDRs) provide per-session usage data for SIM fleets,
  including session timing, data transferred, and network details. Reports are generated
  asynchronously via time-range requests.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/wireless-detail-records
updated_at: 2026-12-15T16:12:32Z
---

# Wireless Detail Records

Wireless Detail Records (WDRs) provide per-session usage data for SIM fleets, including session timing, data transferred, and network details. Reports are generated asynchronously via time-range requests.

Wireless Detail Records (WDRs) provide granular, per-session usage data for your SIM fleet. Each record captures a single data session, covering start and stop times, duration, bytes transferred, and the network used.

## Generating Reports

WDR reports are generated asynchronously. The process involves creating a report request, polling for completion, and then downloading the result.

1. **Create** a report by sending a `POST` request to `/wireless/detail/records/reports` with a time range specified via `start_time` and `end_time` parameters in ISO 8601 format.
2. **Poll** the report status by sending `GET` requests to `/wireless/detail/records/reports/{id}`, continuing until the `status` field returns `complete`.
3. **Download** the report when ready. The `report_url` field in the completed report response contains a pre-signed URL to the report file.

## Report Contents

Each record within a report includes the following fields:

| Field | Description |
|:------|:------------|
| `sim_card_id` | Identifies which SIM the session belongs to |
| `start_time` / `stop_time` | Session start and end timestamps defining duration |
| `radio_access_technology` | Radio technology used, such as LTE or 3G |
| `mobile_country_code` + `mobile_network_code` | Carrier identification via MCC and MNC |
| `apn` | Access Point Name used for the session |
| `ipv4` / `ipv6` | IP address assigned to the device during the session |
| `cell_id` | Cell tower identifier where the session connected |

## Connectivity Logs

For real-time session visibility rather than batch reporting, use the connectivity logs endpoint. Send a `GET` request to `/sim_cards/{id}/wireless_connectivity_logs` to retrieve recent sessions for a specific SIM. These logs include IMSI, IMEI, radio technology, and connection state, making them useful for debugging connection issues or determining which network a device attached to.

## Use Cases

- **Billing reconciliation** — Match data usage against invoices for accurate billing
- **Anomaly detection** — Spot SIMs consuming unexpected data volumes
- **Coverage analysis** — See which carriers devices attach to by region
- **Troubleshooting** — Correlate connectivity issues with specific cells or networks

For full API details and parameter specifications, refer to the [Telnyx Wireless Detail Records documentation](https://developers.telnyx.com/docs/iot-sim/wireless-detail-records).

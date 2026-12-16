---
title: IoT SIM Connectivity Troubleshooting
summary: A step-by-step guide to troubleshoot Telnyx IoT SIM connectivity issues,
  covering device configuration, connectivity log inspection, and diagnosis of common
  registration and data session problems.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/connectivity-troubleshooting
updated_at: 2026-12-15T16:11:18Z
---

# IoT SIM Connectivity Troubleshooting

A step-by-step guide to troubleshoot Telnyx IoT SIM connectivity issues, covering device configuration, connectivity log inspection, and diagnosis of common registration and data session problems.

## Device Configuration

1. Enable cellular data.
2. Set the network to 3G/LTE or 4G/LTE only — first registration requires at least 3G.
3. Enable roaming.
4. Set the APN:
   - **Name:** `Telnyx`
   - **APN:** `data00.telnyx`
   - Leave all other fields blank.
5. Update the device firmware, then reboot.

**Android:** `Settings → Mobile Networks → Access Point Names → Add`

**iOS:** `Settings → Cellular → Mobile Data → APN`

## Connectivity Logs

View logs via the [Telnyx Portal](https://portal.telnyx.com/#/app/wireless/sim-cards) (click the SIM ICCID → Connectivity Logs) or programmatically using the API:

```
GET /sim_cards/{id}/wireless_connectivity_logs
```

In the logs, the `type` column shows `Registration` or `Data`. The MCC identifies the country, and the MNC identifies the carrier.

## Diagnosing Patterns

### No Connectivity Logs at All
- The connection is not reaching Telnyx. The device may be on a network Telnyx cannot access, misconfigured, or the SIM may be deactivated.
- **Fix:** Scan networks and manually select one. Verify the device configuration (see [Device Configuration](#device-configuration)). Check the SIM status in the portal — it may be disabled due to a data limit or billing issue.

### Multiple Registration Attempts, No Data
- The SIM is not authenticating.
- **Fix:** Enable data roaming. Verify the APN is set to `data00.telnyx`.

### Registration Succeeds but No Data Sessions
- Data sessions are not being created.
- **Fix:** Enable data roaming. Verify the APN is set to `data00.telnyx`.

If issues persist, contact support via the Mission Control Portal.

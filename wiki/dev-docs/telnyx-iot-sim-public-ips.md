---
title: Telnyx IoT SIM Public IPs
summary: Telnyx IoT SIMs are assigned dynamic private IPs by default, which are only
  reachable outbound. You can assign a public static IP to a SIM for inbound connectivity
  at $3 per month per SIM, enabling use cases like inbound access, firewall allowlists,
  and device-as-server scenarios. The API supports getting, setting, removing, and
  bulk-setting public IPs.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/public-ips
updated_at: 2026-12-15T16:11:59Z
---

# Telnyx IoT SIM Public IPs

Telnyx IoT SIMs are assigned dynamic private IPs by default, which are only reachable outbound. You can assign a public static IP to a SIM for inbound connectivity at $3 per month per SIM, enabling use cases like inbound access, firewall allowlists, and device-as-server scenarios. The API supports getting, setting, removing, and bulk-setting public IPs.

## Overview

By default, Telnyx IoT SIMs receive dynamic private IP addresses that are reachable outbound only — they cannot be directly accessed from the internet. To make a SIM reachable from the internet, a public static IP can be assigned, which costs $3 per month per SIM.

## API Actions

| Action | Endpoint |
|:-------|:---------|
| Get Public IP | `GET /sim_cards/{id}/public_ip` |
| Set Public IP | `POST /sim_cards/{id}/actions/set_public_ip` |
| Remove Public IP | `POST /sim_cards/{id}/actions/remove_public_ip` |
| Bulk Set Public IPs | `POST /sim_cards/actions/bulk_set_public_ips` |

Refer to the [Telnyx API Reference](https://developers.telnyx.com/api-reference/sim-cards/) for full parameter details and example requests.

## When to Use Public IPs

- **Inbound access** — connect *to* your SIM from anywhere (SSH, remote management, server-initiated requests)
- **Firewall allowlists** — use the stable static IP for access control rules
- **Device-as-server** — run services on the device that external systems call into

## See Also

- SIM Cards
- Telnyx IoT Overview

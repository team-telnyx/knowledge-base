---
title: Telnyx Edge Network Coverage
summary: Reference of Telnyx Edge network regions and the services available in each,
  including how to list regions and filter by service using the telnyx-edge CLI.
sources:
- url: https://developers.telnyx.com/docs/network/coverage
updated_at: 2026-12-15T16:18:09Z
---

# Telnyx Edge Network Coverage

Reference of Telnyx Edge network regions and the services available in each, including how to list regions and filter by service using the telnyx-edge CLI.

## Network Regions Overview

Networking resources are not available at every Telnyx location. The `telnyx-edge network regions` command lists each region along with the services that can be created there:

```bash
telnyx-edge network regions
```

The output includes the region code, a human-readable name, and the set of available services:

| CODE | NAME | SERVICES |
|------|------|----------|
| silicon_valley-ca | San Jose CA, US | virtual_cross_connect |
| frankfurt-de | Frankfurt, DE | private_wireless_gateway, virtual_cross_connect, public_internet_gateway, wireless_pcef, ng_private_wireless_gateway |
| chicago-il | Chicago IL, US | virtual_cross_connect, cloud_vpn |
| sydney-au | Sydney, AU | private_wireless_gateway, ng_private_wireless_gateway |
| ashburn-va | Ashburn VA, US | private_wireless_gateway, virtual_cross_connect, cloud_vpn, ng_private_wireless_gateway, tailscale_subnet_router, dns_server |
| prod-ld6 | London, GB | cloud_vpn, tailscale_subnet_router, dns_server |



- `CODE` is the value accepted by every `--region` flag.
- `cloud_vpn` refers to a WireGuard Interface.
- `dns_server` is a Telnyx Edge DNS Resolver.

## Filtering Regions by Service

Use the `--service` flag to keep only the regions that offer one specific service. For example, to list regions that support `cloud_vpn`:

```bash
telnyx-edge network regions --service cloud_vpn
```

Resulting output:

| CODE | NAME | SERVICES |
|------|------|----------|
| chicago-il | Chicago IL, US | virtual_cross_connect, cloud_vpn |
| ashburn-va | Ashburn VA, US | private_wireless_gateway, virtual_cross_connect, cloud_vpn, ng_private_wireless_gateway, tailscale_subnet_router, dns_server |
| prod-ld6 | London, GB | cloud_vpn, tailscale_subnet_router, dns_server |

## Additional Notes

A Virtual Cross Connect (VXC) also requires a cloud provider region at its other end. For cloud-side coverage details, see VXC Coverage.

For the most up-to-date and exhaustive listing, run the `telnyx-edge network regions` command directly. Source: [Telnyx Network Coverage](https://developers.telnyx.com/docs/network/coverage).

---
title: Telnyx Network Routes
summary: A Telnyx Network contains static and attachment routes that direct traffic
  through tunnels, WireGuard peers, or WireGuard interfaces. Routes use canonical
  IPv4 CIDRs with uniqueness and overlap constraints, and Telnyx reserves several
  IP ranges on every network.
sources:
- url: https://developers.telnyx.com/docs/network/routes
updated_at: 2026-12-15T16:18:32Z
---

# Telnyx Network Routes

A Telnyx Network contains static and attachment routes that direct traffic through tunnels, WireGuard peers, or WireGuard interfaces. Routes use canonical IPv4 CIDRs with uniqueness and overlap constraints, and Telnyx reserves several IP ranges on every network.

## Route Types

A [Network](https://developers.telnyx.com/docs/network/overview) holds two kinds of route:

- A `static` route is one the user adds. Its next hop is a [Tunnel](https://developers.telnyx.com/docs/network/tunnel/features/routes) or a WireGuard peer that routes the CIDR.
- An `attachment` route is one that an attachment installs, such as the subnet of a [WireGuard Interface](https://developers.telnyx.com/docs/network/wireguard-interfaces). It cannot be deleted on its own.

For example, the routes of `acme-prod` hold one of each. The attachment route names its WireGuard Interface as its next hop:

```bash
telnyx-edge network route list acme-prod
```

```text
ID                                     CIDR            NEXT HOP                                                   ORIGIN       STATUS
------------------------------------   -------------   --------------------------------------------------------   ----------   ------
38aa69b4-9a4a-4181-bb92-e1571cc14533   10.20.0.0/16    tunnel chicago-dc                                          static       active
03aefa24-609b-4fce-b88a-0dc9afeed95d   172.27.0.0/24   wireguard_interface 03aefa24-609b-4fce-b88a-0dc9afeed95d   attachment   active
```

## CIDR Rules

Each route takes a canonical IPv4 CIDR, such as `10.20.0.0/16`. A Network holds each CIDR once, and the API refuses a second route for the same CIDR. It also rejects a route that overlaps a subnet already on the Network, such as the subnet of its WireGuard Interface.

## Reserved Ranges

Telnyx reserves these ranges on every Network. The API rejects a route that overlaps any of them, and so does a [Tailscale Subnet Router](https://developers.telnyx.com/docs/network/tailscale-subnet-router/concepts/routes) for the subnets it advertises:

- `0.0.0.0/8`, and with it the default route
- `127.0.0.0/8`, loopback
- `169.254.0.0/16`, link-local
- `224.0.0.0/3`, multicast and reserved
- `100.64.0.0/10`, shared address space. Telnyx uses it on the Network, for example for [Private Wireless Gateway](https://developers.telnyx.com/docs/network/gateways/private-wireless-gateway) ranges, and Tailscale uses it for tailnet addresses.
- `172.27.254.0/24` and `198.18.0.0/20`, the addresses of Tailscale Subnet Routers

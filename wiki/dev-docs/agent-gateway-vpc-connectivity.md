---
title: Agent Gateway VPC Connectivity
summary: 'An Agent Gateway instance connects to on-premises targets through the user''s
  Network using one of three approaches: WireGuard peers, subnet routers, or tunnels.
  Targets may be referenced by IP address or by DNS hostname, and HTTPS targets require
  a trusted CA certificate uploaded to the instance.'
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/vpc
- url: https://developers.telnyx.com/docs/agent-gateway/vpc/dns
- url: https://developers.telnyx.com/docs/agent-gateway/vpc/tunnel
- url: https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/subnet-router
- url: https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/target-as-peer
updated_at: 2026-12-15T16:33:19Z
---

# Agent Gateway VPC Connectivity

An Agent Gateway instance connects to on-premises targets through the user's Network using one of three approaches: WireGuard peers, subnet routers, or tunnels. Targets may be referenced by IP address or by DNS hostname, and HTTPS targets require a trusted CA certificate uploaded to the instance.

## Overview

An Agent Gateway instance sits on the user's [Network](https://developers.telnyx.com/docs/network/overview) and connects to [targets](https://developers.telnyx.com/docs/agent-gateway/targets) at the user's site in one of three ways, each adding the target by address (or by hostname when DNS is configured):

| Approach | What Runs at the User's Site |
| --- | --- |
| [Target as a WireGuard peer](https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/target-as-peer) | The target's host, as a WireGuard peer of the Network. |
| [Target behind a subnet router](https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/subnet-router) | A WireGuard peer of the Network that routes the target's subnet. |
| [Target behind a tunnel](https://developers.telnyx.com/docs/agent-gateway/vpc/tunnel) | One or more hosts running a Tunnel, with a route sending the target's subnet to it. |

## Target as WireGuard Peer

The target's host joins the instance's Network as a WireGuard peer, and the instance reaches the target at the host's address.

**Add the host** to the instance's WireGuard Interface on the workstation:

```bash
# Workstation
telnyx-edge network peer create acme-hq-ashburn-va tools-host
```

The output includes the host's address (e.g. `172.27.0.3`) and writes a `tools-host.conf` file (mode `0600`). On the host, bring the tunnel up:

```bash
# Tools host
wg-quick up ./tools-host.conf
```

See [WireGuard Peer Configuration](https://developers.telnyx.com/docs/network/wireguard-peer-config/linux) for each operating system.

**Add the target** via [`POST /v2/agent_gateways/{id}/mcp_servers`](https://developers.telnyx.com/api-reference/agent-gateway-mcp-servers/add-an-mcp-server), open to [every key](https://developers.telnyx.com/docs/agent-gateway/authorization/tool-permissions) on the instance:

```json
{
  "name": "orders",
  "url": "http://172.27.0.3:9000/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" },
  "open_to_every_key": true
}
```

Only the host joins the Network. The systems its tools use stay at the user's site.

## Subnet Router

A WireGuard peer of the Network routes a subnet at the user's site, and the instance reaches the targets behind it at their own addresses.

**Add the router** the same way as a [target's host](https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/target-as-peer#add-the-host). On the router, turn on IP forwarding and masquerade traffic from the Network onto the subnet:

```bash
# Router
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 172.27.0.0/24 -o eth0 -j MASQUERADE
```

`172.27.0.0/24` is the Network's subnet, and `eth0` is the router's interface toward the targets. Each target sees requests from the router's address.

**Route the subnet** via [`POST /v2/network_routes`](https://developers.telnyx.com/api-reference/network-routes/create-a-network-route):

```json
{
  "network_id": "f34f3c3a-c3a2-4fc9-a2bc-c4c739fa1739",
  "cidr": "10.60.0.0/16",
  "next_hop": { "type": "wireguard_peer", "id": "b26a6774-f07c-4c1b-b3a1-c1eedd09290c" }
}
```

**Add the target** with the same API call, using the target's own address:

```json
{
  "name": "orders",
  "url": "http://10.60.3.7:9000/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" },
  "open_to_every_key": true
}
```

## Tunnel

One or more hosts at the user's site run a [Tunnel](https://developers.telnyx.com/docs/network/tunnel) out to Telnyx, and the instance reaches targets behind them at their own addresses. Each target sees requests from the tunnel host's address.

**Run the tunnel** — create it on the workstation (the output carries the token once), then run on each host:

```bash
# Workstation
telnyx-edge tunnel create acme-hq-dc

# Tunnel host
telnyx-edge tunnel run --token tnl_…
```

Every host that runs the token serves the tunnel.

**Route the subnet** with a [route](https://developers.telnyx.com/docs/network/tunnel/features/routes) on the instance's Network:

```bash
# Workstation
telnyx-edge network route add acme-hq 10.60.0.0/16 --tunnel acme-hq-dc
```

**Add the target** with the same `mcp_servers` API call:

```json
{
  "name": "orders",
  "url": "http://10.60.3.7:9000/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" },
  "open_to_every_key": true
}
```

## DNS for Target Hostnames

Instead of an IP address, a target can be a hostname from the user's own DNS (e.g. `orders.corp.internal`). The Network needs two things for the hostname to resolve:

1. The Network's [DNS resolver](https://developers.telnyx.com/docs/network/dns) forwards the user's zone (e.g. `corp.internal`) to the user's DNS. See [Forward a Zone](https://developers.telnyx.com/docs/network/dns/users-names#forward-a-zone).
2. The user's DNS is routable on the Network — as a [WireGuard peer](https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/target-as-peer), behind a [subnet router](https://developers.telnyx.com/docs/agent-gateway/vpc/wireguard-peers/subnet-router), or behind a [Tunnel](https://developers.telnyx.com/docs/agent-gateway/vpc/tunnel).

Add the target by hostname with the same [`POST /v2/agent_gateways/{id}/mcp_servers`](https://developers.telnyx.com/api-reference/agent-gateway-mcp-servers/add-an-mcp-server) call:

```json
{
  "name": "orders",
  "url": "http://orders.corp.internal:9000/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" },
  "open_to_every_key": true
}
```

The instance resolves the hostname through the Network's [DNS resolver](https://developers.telnyx.com/docs/network/dns) and sends the request to the address the user's DNS answered. A DNS resolver added after the instance takes effect with no recreate, and a target in the same zone needs no change on Telnyx.

The same mechanism works for an [API](https://developers.telnyx.com/docs/agent-gateway/targets/tools#apis) with a hostname in its `base_url`, and for a [private function](https://developers.telnyx.com/docs/edge-compute/private-ingress) by its private name.

## HTTPS and CA Certificates

To reach a target over HTTPS, add the user's CA to the instance via [`POST /v2/agent_gateways/{id}/ca_certificates`](https://developers.telnyx.com/api-reference/agent-gateway-ca-certificates/add-a-ca-certificate):

```json
{
  "name": "corp-ca",
  "certificate": "-----BEGIN CERTIFICATE-----\nMIIB...\n-----END CERTIFICATE-----\n"
}
```

The response carries the certificate's fingerprint and expiry. Then add the target with an `https` URL:

```json
{
  "name": "orders",
  "url": "https://orders.corp.internal:9443/mcp",
  "auth": { "type": "api_key", "value": "example-orders-key" },
  "open_to_every_key": true
}
```

The instance validates the target's certificate against the CAs on the instance and refuses a target whose certificate chains to none of them. A certificate from a public CA needs no entry.

- One CA list applies to the entire instance (up to 10 certificates, no per-target CA) and is trusted for every outbound HTTPS call the gateway makes.
- Adding or removing a certificate restarts the gateway once and takes effect within about two minutes. Instances created before chart `0.3.21` need an upgrade first.
- Use [`GET /v2/agent_gateways/{id}/ca_certificates`](https://developers.telnyx.com/api-reference/agent-gateway-ca-certificates/list-ca-certificates) to list an instance's CAs and [`DELETE /v2/agent_gateways/{id}/ca_certificates/{certificate_id}`](https://developers.telnyx.com/api-reference/agent-gateway-ca-certificates/delete-a-ca-certificate) to remove one.

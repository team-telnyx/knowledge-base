---
title: Telnyx Network Overview
summary: A Network in Telnyx is an isolated virtual routing and forwarding (VRF) domain
  with its own routes and DNS resolver. Various Telnyx resources such as Edge Compute
  functions, Agent Gateways, and Private Wireless Gateways can join or use a Network,
  and sites and clouds connect through Virtual Private Cloud.
sources:
- url: https://developers.telnyx.com/docs/network/overview
updated_at: 2026-12-15T16:18:23Z
---

# Telnyx Network Overview

A Network in Telnyx is an isolated virtual routing and forwarding (VRF) domain with its own routes and DNS resolver. Various Telnyx resources such as Edge Compute functions, Agent Gateways, and Private Wireless Gateways can join or use a Network, and sites and clouds connect through Virtual Private Cloud.

## What is a Network

A **Network** is the user's virtual routing and forwarding (VRF) domain in Telnyx, with its own Network Routes and Network DNS, and with routing tables, IP rules, and firewall rules coming soon. Each *Network* is isolated from every other *Network*.

The user's Telnyx resources can join or use a *Network* from their respective product suites.

| Resource | How It Uses the *Network* |
|---|---|
| Edge Compute Network Binding | A network binding makes it a WireGuard peer of the *Network* when it deploys. |
| Agent Gateway | It becomes a WireGuard peer of the *Network* when it is created. |
| Private Wireless Gateway | It is created on the *Network* and routes the traffic of a SIM Card Group into it. |
| CPU Sandbox (Preview) | It attaches by *Network* UUID to reach private TCP destinations routed to a Tunnel, without becoming a member or a WireGuard peer. |

The user's sites and clouds join the same *Network* through the connectors of a Virtual Private Cloud, with IPsec connections coming soon.

## Create a Network

```bash
telnyx-edge network create acme-prod
```

Commands that act on the *Network* take its name or its ID. Renaming it keeps the ID:

```bash
telnyx-edge network rename acme-prod acme-production
```

## Delete a Network

```bash
telnyx-edge network delete acme-prod
```

A *Network* that still has a WireGuard Interface or a Tailscale Subnet Router is refused. `telnyx-edge network interface list acme-prod` and `telnyx-edge network router list acme-prod` list them, and each has its own `delete`.

---
title: Private Wireless Gateways
summary: Private Wireless Gateways (PWGs) provide a secure tunnel for IoT SIM traffic
  through your own private network, keeping connected devices off the public internet
  and addressable on your corporate network. PWGs connect to a VRF on Telnyx's MPLS
  backbone and support static or dynamic IP assignment modes, with API endpoints for
  management and configurable regional availability.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/private-wireless-gateways
updated_at: 2026-12-15T16:12:21Z
---

# Private Wireless Gateways

Private Wireless Gateways (PWGs) provide a secure tunnel for IoT SIM traffic through your own private network, keeping connected devices off the public internet and addressable on your corporate network. PWGs connect to a VRF on Telnyx's MPLS backbone and support static or dynamic IP assignment modes, with API endpoints for management and configurable regional availability.

## Why Private Wireless Gateways

Private Wireless Gateways (PWGs) route all SIM traffic through your own private network. SIMs connected via a PWG sit inside your private IP space rather than on the public internet.

- **Security** — SIMs are not directly exposed to the internet
- **Control** — route traffic through your own firewall or DLP platform
- **Direct access** — devices are addressable on your corporate network like any other host

## Architecture

PWGs connect to a VRF-defined network on Telnyx's MPLS backbone. Virtual Cross Connects (VXC) or WireGuard interfaces (Cloud VPNs) bridge this to your corporate network. All interfaces on the same VRF can see each other.

![Private Wireless Gateways](/assets/images/edge_device_deployment__1_.svg)

## IP Assignment

A PWG's `address_mode` determines how IPs are assigned to SIMs in its group. PWGs are dynamic by default. To create a static PWG, set `address_mode` to `static` via the [Create PWG API](https://developers.telnyx.com/api-reference/private-wireless-gateways/create-a-private-wireless-gateway). You can view an existing PWG's mode via the [Get PWG](https://developers.telnyx.com/api-reference/private-wireless-gateways/get-a-private-wireless-gateway) endpoint:

- **Static** — each SIM gets a fixed IP from the PWG's IP range, preserved across sessions. The device must use the `data00.telnyx` APN.
- **Dynamic** — IPs are assigned by the network at attach time and may change between sessions. The device must use the `data.net` APN.

## API

| Action | Endpoint |
|:-------|:---------|
| [List PWGs](https://developers.telnyx.com/api-reference/private-wireless-gateways/get-all-private-wireless-gateways) | `GET /private_wireless_gateways` |
| [Create PWG](https://developers.telnyx.com/api-reference/private-wireless-gateways/create-a-private-wireless-gateway) | `POST /private_wireless_gateways` |
| [Get PWG](https://developers.telnyx.com/api-reference/private-wireless-gateways/get-a-private-wireless-gateway) | `GET /private_wireless_gateways/{id}` |
| [Delete PWG](https://developers.telnyx.com/api-reference/private-wireless-gateways/delete-a-private-wireless-gateway) | `DELETE /private_wireless_gateways/{id}` |

Assign a PWG to a SIM Card Group via [SIM Card Groups](sim-card-groups.md). All SIMs in the group route through the PWG.

## Limitations

- **Region** — PWGs are available in multiple regions including Washington DC (`dc2`), Frankfurt (`fr5`), and Sydney (`sy1`).
- **IP range** — Static PWGs are limited to a `/18` subnet. Dynamic PWGs assign IPs at attach time with a higher capacity.
- **Internet access** — PWGs have no internet access by default. Contact support to open your VRF to the internet.

## Setup

See Private Gateway Setup for step-by-step instructions.

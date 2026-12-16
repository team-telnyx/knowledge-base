---
title: Private Wireless Gateway (PGW)
summary: A Private Wireless Gateway (PGW) routes traffic between a group of Telnyx
  SIMs and the rest of its Network. This guide covers creating a PGW, checking coverage,
  attaching SIM groups, and use cases like combining PGW with WireGuard interfaces.
sources:
- url: https://developers.telnyx.com/docs/network/gateways/private-wireless-gateway
updated_at: 2026-12-15T16:18:15Z
---

# Private Wireless Gateway (PGW)

A Private Wireless Gateway (PGW) routes traffic between a group of Telnyx SIMs and the rest of its Network. This guide covers creating a PGW, checking coverage, attaching SIM groups, and use cases like combining PGW with WireGuard interfaces.

## Introduction

A Private Wireless Gateway (PGW) routes traffic between a group of Telnyx SIMs and the rest of its [*Network*](Network Overview). Refer to [Private Wireless Gateways](private-wireless-gateways.md) for more information on PGW.

## Creating a PGW

### Step 1: Create a Network

Follow Network Overview#Create-a-Network.

### Step 2: Check for Coverage

Follow Coverage. Use `filter[available_services][contains]=private_wireless_gateway` to look for a desired site at which to create the PGW.

Private Wireless Gateways are available in multiple regions including Washington DC (`dc2`), Frankfurt (`fr5`), and Sydney (`sy1`).

### Step 3: Create a PGW

Once a PGW is created on a specific network, it cannot be "migrated" to another one; it needs to be recreated on the other network. Double check the correct network_id is used in the following API request.

```
POST /v2/private_wireless_gateways HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer XXX
Content-Length: 115

{
  "network_id": "f09e6854-fdef-4581-b3bc-63c2008fc4b5",
  "name": "pgw-08160937",
  "region_code": "dc2"
}
```

It's not yet ready to be used immediately after the creation since its status is `provisioning`.

### Step 4: Wait for Status Transition

The expected time for `status.value` to transition to `provisioned` is approximately 15 minutes. You can poll the PGW to check for status.

```
GET /v2/private_wireless_gateways/2280aa63-b9b8-4d8a-867a-ff153e5ec422 HTTP/1.1
Host: api.telnyx.com
Authorization: Bearer XXX
```

### Step 5: Attach a SIM Group

The PGW is of little use when there is no SIMs are attached to it. Individual SIM must be added to a SIM group which then can be attached to the PGW. This is easily accomplished on the Mission Control Portal.

PGW will show the SIM group after a successful attachment.

## Use Cases

In the following examples, abbreviations are consistently used for brevity.
* PGW = Private Wireless Gateway
* VXC = Virtual Cross Connect

### Use Case 1: PGW + WireGuard Interface

We will construct this architecture which is useful when
1. Traffic to and from SIMs needs to be segmented and private, and
2. They do not need high bandwidth connection back to the user's internal services.

![PGW + WireGuard Interface Architecture](/assets/images/pgw-wgw.png)

In the following example
* The connected device is an iPhone.
* It only has access to the peers attached to the WireGuard Interface; there exists no default route for them.
* Internal Service Peer is a Droplet on DigitalOcean that runs an toy Apache web server.
* Admin Peer is a local host.

Detailed WireGuard Interface and Peer setup guide can be found WireGuard Interfaces Quick Start.

On both peers, ensure that both the WireGuard Interface subnet and the PGW subnet are on the `AllowedIPs` of the `[Peer]` config.

```
[Peer]
PublicKey = XXX
AllowedIPs = 172.27.0.0/24, 100.64.199.0/24
Endpoint = XXX
PersistentKeepalive = XXX
```

![Connection to Apache](/assets/images/ping-apache-1.png)

## Costs

[Contact our team for a pricing quote](https://telnyx.com/contact-us).

## API References

* [PGW](https://api.telnyx.com/api-reference/private-wireless-gateways/create-a-private-wireless-gateway)

---
title: Telnyx WireGuard Interfaces on Networks
summary: WireGuard Interfaces on Telnyx Networks allow hosts to connect as peers over
  an encrypted tunnel, enabling private ingress to Edge Compute functions, cross-cloud
  connectivity, and SIP trunking. Pricing is $10/month per interface, with peers at
  no cost.
sources:
- url: https://developers.telnyx.com/docs/network/wireguard-interfaces
- url: https://developers.telnyx.com/docs/network/wireguard-interfaces/quick-start
- url: https://developers.telnyx.com/docs/network/wireguard-interfaces/use-cases/multi-cloud
- url: https://developers.telnyx.com/docs/network/wireguard-interfaces/use-cases/sip
updated_at: 2026-12-15T16:19:13Z
---

# Telnyx WireGuard Interfaces on Networks

*Part 1 of 2 — see also: [Part 2](telnyx-wireguard-interfaces-on-networks--part-2.md)*

WireGuard Interfaces on Telnyx Networks allow hosts to connect as peers over an encrypted tunnel, enabling private ingress to Edge Compute functions, cross-cloud connectivity, and SIP trunking. Pricing is $10/month per interface, with peers at no cost.

## Overview

A WireGuard Interface is an interface on a [Network](/docs/network/overview). Any host can connect to it as a peer over a WireGuard tunnel, and an Edge Compute function joins as a peer through a [network binding](/docs/edge-compute/runtime/bindings/network). Peers send HTTP requests to Edge Compute functions through [Private Ingress](/docs/edge-compute/private-ingress). Peers reach each other, and the rest of the Network, via the interface.

## Interface and Peers

The interface and its peers share one subnet. The interface takes the first address, and each peer gets the next free one.

Each peer opens its own tunnel to the interface's public endpoint, so a peer needs no inbound firewall rule.

Each peer has its own WireGuard key pair. Telnyx generates the pair and returns the private key once, or the peer keeps its private key and registers only the public key.

## Pricing

| Resource            | Monthly recurring charge (USD) |
| ------------------- | ------------------------------ |
| WireGuard Interface | 10                             |
| Peer                | Free                           |

## Quick Start

### Prerequisites

- `telnyx-edge` v0.5.17 or later, authenticated with an API key.
- A host with WireGuard installed: [Linux](/docs/network/wireguard-peer-config/linux), [macOS](/docs/network/wireguard-peer-config/macos), or [Windows](/docs/network/wireguard-peer-config/windows).

### Create the Network

```bash
telnyx-edge network create acme-prod
```

### Create the Interface

`telnyx-edge network regions --service cloud_vpn` lists the regions that offer WireGuard Interfaces. Create one in `ashburn-va` and wait until it is provisioned, which takes a few minutes:

```bash
telnyx-edge network interface create acme-prod --region ashburn-va --wait
```

```text
Created WireGuard Interface acme-prod-ashburn-va (749de8c6-bbd0-42dd-9a16-770a519b565d) in ashburn-va, status provisioning
Waiting up to 30m0s for 749de8c6-bbd0-42dd-9a16-770a519b565d to provision...
  status: provisioned

Bind a function to it in telnyx.toml:

[network.ACME_PROD]
id = "749de8c6-bbd0-42dd-9a16-770a519b565d"
```

An interface cannot move to another Network. Confirm the Network before running the command.

`telnyx-edge network interface get` shows the values that peers use, `Address`, `Endpoint`, and `Public Key`:

```bash
telnyx-edge network interface get acme-prod-ashburn-va
```

```text
FIELD        VALUE
----------   --------------------------------------------
Name         acme-prod-ashburn-va
ID           749de8c6-bbd0-42dd-9a16-770a519b565d
Network      0de011ae-ee53-4df4-ba96-754728eb5aad
Region       ashburn-va
Status       provisioned
Address      172.27.0.1/24
Endpoint     64.16.243.3:5134
Public Key   dM4BrhaKqRVoq+mMD+4mmQ5KTFkcutixfN2Ztk+3Sw=
...
```

### Create a Peer

Add the host as a peer of the interface. The command writes the host's configuration with its private key filled in:

```bash
telnyx-edge network peer create acme-prod-ashburn-va laptop
```

```text
Created WireGuard peer laptop (79701b5e-9d7f-4dd1-8b80-45bae4304856) on interface 749de8c6-bbd0-42dd-9a16-770a519b565d
Wrote laptop.conf (mode 0600)
Connect with: wg-quick up ./laptop.conf
```

Telnyx generates the key pair and returns the private key once, and the CLI writes it only to `laptop.conf`. To keep the private key on the host instead, generate the key pair there and pass only the public key. The configuration then leaves `PrivateKey` to fill in.

```bash
umask 077
wg genkey | tee peer.key | wg pubkey
```

```bash
telnyx-edge network peer create acme-prod-ashburn-va laptop --public-key <public key>
```

### Configure the Host

`laptop.conf` reads:

```ini
[Interface]
PrivateKey = ...
Address = 172.27.0.2/32

[Peer]
PublicKey = dM4BrhaKqRVoq+mMD+4mmQ5KTFkcutixfN2Ztk+3Sw=
AllowedIPs = 172.27.0.0/24
Endpoint = 64.16.243.3:5134
PersistentKeepalive = 1
```

The file describes the WireGuard tunnel from the host's side: `[Interface]` is the local host itself, and `[Peer]` is the WireGuard Interface in Telnyx.

| Section       | Field                 | Value                                                                                                                 |
| ------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `[Interface]` | `PrivateKey`          | The host's private key.                                                                                                |
| `[Interface]` | `Address`             | The host's address on the WireGuard Interface's subnet. The first host gets the address after the WireGuard Interface. |
| `[Peer]`      | `PublicKey`           | The WireGuard Interface's `Public Key`.                                                                                |
| `[Peer]`      | `AllowedIPs`          | The prefixes that the host routes via the WireGuard tunnel, starting with the WireGuard Interface's subnet. Add `172.27.254.0/24` when a Tailscale Subnet Router serves the Network. |
| `[Peer]`      | `Endpoint`            | The WireGuard Interface's `Endpoint`.                                                                                  |
| `[Peer]`      | `PersistentKeepalive` | How often, in seconds, the host sends a keepalive to the WireGuard Interface.                                         |

Bring the WireGuard tunnel up:

```bash
sudo wg-quick up ./laptop.conf
```

### Verify

`sudo wg show` lists the local host as `interface` and the WireGuard Interface in Telnyx as `peer`, with a recent handshake:

```text
interface: laptop
  public key: mOlLNRWGCiSkXpBXKMeC6QvTNRTb7lVMaa/GrOIskm8=
  private key: (hidden)
  listening port: 48065

peer: dM4BrhaKqRVoq+mMD+4mmQ5KTFkcutixfN2Ztk+3Sw=
  endpoint: 64.16.243.3:5134
  allowed ips: 172.27.0.0/24
  latest handshake: 1 second ago
  transfer: 124 B received, 180 B sent
  persistent keepalive: every 1 second
```

The WireGuard Interface answers on its address:

```bash
ping -c 3 172.27.0.1
```

`telnyx-edge network peer get laptop` reports the peer's `Last Seen` time.

## Peers Across Clouds

A WireGuard Interface forwards traffic between its peers. Hosts in different clouds that join the same interface reach each other on the interface subnet, even when their cloud firewalls block all inbound traffic except SSH.

### Setup

1. Create a WireGuard Interface and wait for `provisioned`, as in the Quick Start.
2. Create one peer for each host and load each configuration with WireGuard on Linux. Both configurations route `172.27.0.0/24` through the tunnel.
3. Leave inbound HTTP closed in both cloud firewalls. Each peer opens its tunnel to the interface endpoint, so WireGuard needs no inbound rule.

### Result

Both instances run a web server and allow only inbound SSH, so neither answers from the internet. Over the interface subnet, each instance reaches the other.

Add more peers in other clouds or data centers the same way. Every peer on the interface reaches every other peer on `172.27.0.0/24`.

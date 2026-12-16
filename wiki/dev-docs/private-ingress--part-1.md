---
title: Private Ingress
summary: Private Ingress exposes an Edge Compute function to a user's own [*Network*]
  only, with no public URL on the internet. Devices on the Network request the function
  by its private name, and nothing public can reach it.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/how-it-works/ingress
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/how-it-works/private-names
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/how-it-works/settings
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/how-it-works/status
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/how-it-works/tailscale
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/pricing
- url: https://developers.telnyx.com/docs/edge-compute/private-ingress/quick-start
updated_at: 2026-12-15T15:59:05Z
---

# Private Ingress

*Part 1 of 2 — see also: [Part 2](private-ingress--part-2.md)*

Private Ingress exposes an Edge Compute function to a user's own [*Network*] only, with no public URL on the internet. Devices on the Network request the function by its private name, and nothing public can reach it.

## Overview

Private Ingress runs an Edge Compute function for the user's own [*Network*] only. The function has no public URL — devices connected to a Network request it by name, and nothing on the public internet reaches it.

**What it enables:**
- Internal tools, admin APIs, and back ends run on Edge Compute without internet exposure.
- Any WireGuard Interfaces peer on the Network reaches the function.
- Each function has a stable private name, such as `hello-private-16b97074-7.private.telnyxcompute.com`.
- Additional functions join the same Network with no new network setup.

## Function Settings

Four settings in `func.toml` control how a function is reached. `private` lives in the `[edge_compute]` block; `id`, `peer`, and `ingress` live in a Network Binding block.

```toml
[edge_compute]
func_id = "16b97074-7393-4a21-b95f-c8fec4a0138e"
func_name = "hello-private"
private = true

[network.PRIVATE_NET]
id = "241b79f1-c159-4fbd-b6da-41a77c731904"
peer = false
ingress = true
```

- `private` decides whether the function has a public URL. `false` (default) = public URL; `true` = public URL returns 404, function answers only through the ingress.
- `id` is the UUID of a WireGuard Interface on the Network (the Network UUID is not accepted).
- `peer` and `ingress` pick which way traffic flows between the function and the Network.
- `telnyx-edge ship` rejects `peer = false` without `ingress = true`.

### Common Setups

| Goal | `private` | `peer` | `ingress` |
| --- | --- | --- | --- |
| Internal service reached only from the Network | `true` | `false` | `true` |
| Internal service that also reaches the Network | `true` | `true` | `true` |
| Public function that also answers on the Network | `false` | `false` | `true` |
| Public function that reaches the Network | `false` | `true` | `false` |

## How Ingress Works

The ingress receives requests from the [*Network*] and hands each one to a function. Each WireGuard Interface on the Network has one ingress, and every function bound to that interface with `ingress = true` sits behind that one address.

- The ingress accepts HTTP on port 80.
- The ingress is a WireGuard peer named `ingress-<id>` on the Interface named in the binding.
- The first function with `ingress = true` creates the ingress; deleting the last one removes it. Functions in between join and leave without interrupting the others.

### Function Selection

The `Host` header names the function — either its private name or its public host name, which the ingress also accepts. A `Host` with no function behind it returns `404` with body `no private function is bound to this host`.

### Forwarding Headers

| Header | Value |
| --- | --- |
| `X-Forwarded-For` | Starts with the address of the host that sent the request, as the Network sees it |
| `X-Forwarded-Host` | The name the request was sent to |

## Private Names

Each function with `ingress = true` has a private name:

```text
{func-name}-{func-id-prefix}.private.telnyxcompute.com
```

`func-id-prefix` is the first 10 characters of the function's ID, as in its Routing public URL. A host that uses the Network's DNS Resolver requests the function by name:

```bash
curl http://hello-private-16b97074-7.private.telnyxcompute.com/
```

## Status

`telnyx-edge inspect <function>` and `GET /v2/compute/funcs/{id}` report the ingress of a function with `ingress = true`:

```json
"private_access": {
  "network_interface_id": "241b79f1-c159-4fbd-b6da-41a77c731904",
  "wireguard_peer_id": "de7c7281-4d06-4202-931f-e915a6793304",
  "address": "172.27.0.2",
  "hostnames": [
    "hello-private-16b97074-7.private.telnyxcompute.com",
    "hello-private-16b97074-7.telnyxcompute.com"
  ],
  "status": "active"
}
```

| Field | Description |
| --- | --- |
| `network_interface_id` | The WireGuard Interface named in the binding |
| `wireguard_peer_id` | The ingress peer on that interface |
| `address` | The ingress address |
| `hostnames` | Names the ingress accepts for the function; the first is its private name |
| `status` | `provisioning` until the ingress routes to the function, then `active`. `error` means setup is failing and being retried. |

A function without `ingress = true` has no `private_access` field.

## Tailscale Integration

A [Tailscale Subnet Router](tailscale-subnet-router.md) on the Network lets every device on a tailnet request private functions by their private names, with no WireGuard peer per device. Set up the router as in the Tailscale Subnet Router Quick Start, in the region of the Network's DNS resolver. Private names then need two more things on the tailnet: the resolver's route and split DNS.

| Tailnet setting | Value |
| --- | --- |
| Route | The WireGuard Interface subnet, such as `172.27.0.0/24`, which holds the ingress address |
| Route | The DNS resolver's address as a `/32`, such as `172.27.240.14/32` |
| Split DNS | `private.telnyxcompute.com` → the DNS resolver's address |

The resolver auto-adds its `/32` to the advertised routes of every router on the Network, whether the router or the resolver came first. You advertise only the interface subnet:

```bash
telnyx-edge network router create pi-demo --region ashburn-va \
    --route 172.27.0.0/24 --auth-key-file key.txt --wait
```

Approve the `/32` on the router's machine in the [Machines](https://login.tailscale.com/admin/machines) page of the admin console and grant access to it as for the interface subnet in the Tailscale Subnet Router Quick Start. To cover it in advance, add the resolver's address to the `autoApprovers` routes and the access rule's `dst`. Resolvers currently get addresses in `172.27.240.0/21`.

### Split DNS

Open the [DNS](https://login.tailscale.com/admin/dns) page of the Tailscale admin console and add a nameserver under **Nameservers**:

- **Nameserver**: the resolver's address, `172.27.240.14`.
- **Restrict to domain**: on, with the domain `private.telnyxcompute.com`.

Tailscale calls this a [restricted nameserver](https://tailscale.com/docs/reference/dns-in-tailscale#restricted-nameservers). Devices keep their own DNS for every other name. Linux devices need to accept Tailscale's DNS and routes with:

```bash
tailscale set --accept-routes --accept-dns
```

macOS, Windows, iOS, and Android accept both by default.

### Request the Function by Name

```bash
curl http://internal-api-5aca61c5-4.private.telnyxcompute.com/
```

The function sees the router's Source Address as the sender, at the start of `X-Forwarded-For`.

### Multiple Networks in One Tailnet

By default, Tailscale sends each route to one primary router (active-passive failover). Networks often reuse addresses: a first WireGuard Interface is usually `172.27.0.0/24`, and resolvers in different regions can share an address. If routers of two Networks in one tailnet advertise the same route, requests reach whichever router is primary, which may be the other Network. Route Approval shows how to read which machine serves a route. Give each Network its own interface subnet with `telnyx-edge network interface create --subnet`. For a shared resolver address, turn the route off on the other router in its **Edit route settings** under [Machines](https://login.tailscale.com/admin/machines); removing its machine logs that router out for good.

### Troubleshooting

| Symptom | Cause |
| --- | --- |
| Private name does not resolve | Split DNS missing, device does not accept Tailscale DNS, or resolver `/32` not approved |
| Requests time out or reach another service | Another router is primary for the route |
| `Host is unreachable` on first request | Ingress WireGuard peer still connecting; retry after a minute |
| `404` with empty body | Function route not ready; retry a few minutes after `ship` |
| `404 no private function is bound to this host` | `Host` header is not a private name on this ingress |

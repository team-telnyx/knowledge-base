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

*Part 2 of 2 — see also: [Part 1](private-ingress--part-1.md)*

Private Ingress exposes an Edge Compute function to a user's own [*Network*] only, with no public URL on the internet. Devices on the Network request the function by its private name, and nothing public can reach it.

## Pricing

Private Ingress is billed as a monthly recurring charge (MRC) of $50 per ingress.

| Resource | MRC |
| --- | --- |
| Ingress | $50 per ingress |

An account has one ingress per WireGuard Interfaces, shared by every function bound to that interface with `ingress = true`. Adding functions to an existing ingress adds no ingress charge. A Network with ingress functions on two WireGuard Interfaces has two ingresses. Functions, the Network, its WireGuard Interfaces, and its DNS resolver are billed at their own rates — see Edge Compute Pricing.

## Quick Start

This guide connects a laptop to a Network over WireGuard, deploys a private function on the same Network, and requests the function by its private name.

**Requirements:** `telnyx-edge` v0.5.17 or later authenticated with an API key, and a laptop with WireGuard installed.

1. **Create the Network:**
   ```bash
   telnyx-edge network create pi-demo
   ```
2. **Create the WireGuard Interface** (list regions with `telnyx-edge network regions --service cloud_vpn`):
   ```bash
   telnyx-edge network interface create pi-demo --region ashburn-va --wait
   ```
   Use the printed Interface UUID in the function binding.
3. **Add a DNS Resolver** in the same region:
   ```bash
   telnyx-edge network dns create pi-demo --region ashburn-va --wait
   ```
   The command prints the resolver's address (e.g. `172.27.240.14`).
4. **Create the function:**
   ```bash
   telnyx-edge new-func -l js -n internal-api
   cd internal-api
   ```
   Set `private = true` in `[edge_compute]` and bind the Interface with `peer = false, ingress = true`:
   ```toml
   [edge_compute]
   func_id = "5aca61c5-4010-4edc-8f88-554e06372194"
   func_name = "internal-api"
   private = true

   [network.PI_DEMO]
   id = "3805266d-b535-419b-ac6e-baeb4199e074"
   peer = false
   ingress = true
   ```
5. **Ship** the function:
   ```bash
   telnyx-edge ship
   ```
   After deployment, output shows the ingress address, private host name, and WireGuard peer.
6. **Connect the laptop** as a WireGuard peer:
   ```bash
   telnyx-edge network peer create pi-demo-ashburn-va laptop
   sudo wg-quick up ./laptop.conf
   ```
   The config points `DNS` at the resolver and routes the interface subnet and resolver through the tunnel.
7. **Request the function:**
   ```bash
   curl http://internal-api-5aca61c5-4.private.telnyxcompute.com/
   ```
   ```json
   {"message":"Hello from Telnyx Edge Compute!"}
   ```
   The public URL returns `404 page not found`.

To reach the function from every Tailscale device instead of one WireGuard peer per device, add a [Tailscale Subnet Router](tailscale-subnet-router.md).

**Clean up** (use `--yes` to skip prompts in CI):

```bash
telnyx-edge delete-func internal-api --yes
telnyx-edge network peer delete laptop --yes
telnyx-edge network dns delete pi-demo-dns-ashburn-va --yes
telnyx-edge network interface delete pi-demo-ashburn-va --yes
telnyx-edge network delete pi-demo --yes
```

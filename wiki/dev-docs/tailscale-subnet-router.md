---
title: Tailscale Subnet Router
summary: A Telnyx Tailscale Subnet Router is a managed gateway that connects a Network
  to a user's Tailscale tailnet, letting tailnet devices reach Network resources through
  WireGuard without installing anything on tailnet devices. The router is billed at
  $20 USD per month.
sources:
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/concepts/addresses
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/concepts/lifecycle
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/concepts/routes
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/limitations
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/quick-start
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/auth-key
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/isolation
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/one-way
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/route-approval
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/source-address
- url: https://developers.telnyx.com/docs/network/tailscale-subnet-router/security/tailnet-control
updated_at: 2026-12-15T16:18:39Z
---

# Tailscale Subnet Router

A Telnyx Tailscale Subnet Router is a managed gateway that connects a Network to a user's Tailscale tailnet, letting tailnet devices reach Network resources through WireGuard without installing anything on tailnet devices. The router is billed at $20 USD per month.

## Overview

A Tailscale Subnet Router connects a [Network](/docs/network/overview) to a Tailscale tailnet. Telnyx runs the router and joins it to the user's tailnet. Tailnet devices (laptops, phones, servers) use the router as their gateway to the Network. Traffic flows one way: from tailnet devices through the router into the Network, then to applications or SIM fleets.

### Pricing

| Resource | Monthly Charge (USD) |
| --- | --- |
| Tailscale Subnet Router | 20 |

## Addresses

Each router has two addresses:

- **Tailnet address** (`tailscale_ips`): a Tailscale IP shown in the router's machine entry in the admin console.
- **Network address** (`customer_address`): an address from `172.27.254.0/24` (e.g., `172.27.254.1`). Hosts and functions on the Network always see this address as the source of inbound traffic, never the calling device's own address. This is due to Tailscale SNAT, the default for subnet routers.

Each router on a Network gets its own `customer_address`; additional routers get `.2`, `.3`, etc.

## Lifecycle

 Routers pass through these statuses:

| Status | Meaning |
| --- | --- |
| `provisioning` | Telnyx is creating the router or applying a change. |
| `provisioned` | The router is on the tailnet and advertises its routes; the tailnet still approves them. |
| `failed` | Enrollment did not complete. The router keeps its addresses. Retry with `PATCH` and a new key. |
| `deleting` | Telnyx is removing the router. The record disappears once removal completes. |

The auth key is used at enrollment. Telnyx stores it encrypted until enrollment succeeds, then discards it. A router stays on the tailnet it enrolled in; to join another tailnet, create a new router. Deleting a router logs its machine out of the tailnet, where it remains listed (expired) until an admin removes it.

## Security

### Auth Key

The key is sent in the create request or in a `PATCH` after a failed enrollment. Telnyx stores it encrypted until enrollment succeeds and never returns it in any response. Count routers with an auth key to verify: `curl "$API/tailscale_subnet_routers" -H "$AUTH" | grep -c auth_key` returns `0` if no keys are stored.

### Isolation

- Each router serves one Network and is isolated from all others.
- The Network gains no internet access through the router.
- The router's own Tailscale connection carries no Network traffic.
- Traffic between a device behind the router and the router is a WireGuard tunnel; inside Telnyx it stays on the Network.

### One-Way Traffic

Flows start only from devices behind the router. Replies return via the same path. The router accepts no routes from the tailnet and installs no route toward the tailnet on the Network. Nothing on the Network can initiate a connection to a tailnet device. A function that receives such a call sees the router's `customer_address` as the caller (e.g., `::ffff:172.27.254.1`).

### Route Approval

`provisioned` means the router is enrolled and advertising; it does not mean routes are approved. A device routes a subnet through the router only after a tailnet admin approves the route. Use `tailscale status --json | jq '.Peer[] | select(.HostName == "tsh<router-id>") | .PrimaryRoutes'` to check. Before approval, `PrimaryRoutes` is `null`; after approval, it lists the subnet (e.g., `["172.27.0.0/24"]`).

### Source Address

Traffic from tailnet devices enters the Network from the router's `customer_address`. Functions and hosts on the Network see only that address as the source, never the device's own address.

### Tailnet Control

The router joins with an auth key the user issues and carries the tag the key carries, under the key's owner. The tailnet's policy file controls route approval, access rules, device approval, key expiry, and removal. The router is not an exit node, accepts no routes from the tailnet, and uses no DNS from the tailnet. Telnyx holds no access to the tailnet's admin API, so deleted router machines stay listed until an admin removes them.

## Routes

The router advertises subnets of the Network to the tailnet as subnet routes. After approval, devices behind the router reach those subnets. The API rejects routes that overlap [reserved ranges](/docs/network/routes#reserved-ranges). A `PATCH` with a new `advertised_routes` list replaces the advertisement; the router keeps its machine on the tailnet. Changing routes returns the router to `provisioning` for about four minutes.

## Limitations

- **No site-to-site networking**: flows start only on the tailnet. Reverse connections from the Network to tailnet devices are not available.
- **Network bindings reached by address**: a function with a [network binding](/docs/edge-compute/runtime/bindings/network) is reached by address, and each deploy moves it to a new address. Look the address up again after each deploy. [Private Ingress](/docs/edge-compute/private-ingress) provides a stable private name instead.
- **Bindings keep public URL**: a network-binding function keeps its public URL and also answers on the Network. A Private Ingress function with `private = true` has no public URL.
- **One site, one revision**: a network-binding function runs at one site with one revision on the Network at a time.
- **Always running**: a network-binding function runs one instance at all times; it does not scale to zero because Network requests cannot wake a stopped function.
- **Every open port reachable**: the Network has no firewall. Every port a function opens is reachable from the Network and from tailnet devices the policy allows.

## Quick Start

**Prerequisites:**

- Admin access to the tailnet (to edit policy, generate keys, approve routes)
- A function project and the `telnyx-edge` CLI
- A region offering routers: `telnyx-edge network regions --service tailscale_subnet_router` (e.g., `ashburn-va`)

**Workflow:**

1. Create a [Network](/docs/network/overview) and a WireGuard Interface in the router's region. Note its subnet (e.g., `172.27.0.0/24`).

2. Prepare the tailnet: define a tag (e.g., `tag:telnyx`), set an `autoApprovers` entry for the interface subnet, and add a grant so members can reach it. Generate a pre-approved, tagged, non-ephemeral auth key.

3. Create the router: `telnyx-edge network router create <name> --region <region> --route <subnet> --auth-key-file key.txt --wait`. The router name becomes `tsh<router-id>`. It cannot move to another Network, region, or tailnet after creation.

4. Approve the route (or let the auto-approver handle it). `provisioned` confirms enrollment, not approval.

5. Bind the function: add a network binding to `func.toml` with the interface `id`, then `telnyx-edge ship`.

6. Find the function address: `telnyx-edge network peer list <router>` and `telnyx-edge network peer config <peer-id>` print the peer's `Address`. Look it up after every deploy.

7. Call from a tailnet device: ensure the device accepts subnet routes (`tailscale set --accept-routes` on Linux). `curl http://<function-address>:8080/` returns the response. The function sees the router's `customer_address` as the caller.

8. Delete when done: `telnyx-edge network router delete <router>`. Clean up the tag, auto-approver, and ACL entry. Delete routers before deleting a Network.

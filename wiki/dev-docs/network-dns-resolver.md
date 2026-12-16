---
title: Network DNS Resolver
summary: The Network DNS resolver resolves Telnyx private names, forwards user-defined
  zone queries to the user's own DNS, and otherwise resolves names as on the public
  internet. It is provisioned per region, billed monthly, and configured via the DNS
  servers API.
sources:
- url: https://developers.telnyx.com/docs/network/dns
- url: https://developers.telnyx.com/docs/network/dns/telnyx-names
- url: https://developers.telnyx.com/docs/network/dns/users-names
updated_at: 2026-12-15T16:18:13Z
---

# Network DNS Resolver

The Network DNS resolver resolves Telnyx private names, forwards user-defined zone queries to the user's own DNS, and otherwise resolves names as on the public internet. It is provisioned per region, billed monthly, and configured via the DNS servers API.

## Overview

A DNS resolver is the DNS of a Network Overview. Hosts on the Network send it their queries, and it resolves three kinds of name:

- Telnyx Names, such as the private name of a private function. The resolver answers them itself.
- The User's Names, in zones such as `corp.internal`. The resolver forwards them to the user's own DNS.
- Every other name. It resolves as it does on the public internet.

## Create the Resolver

Create the Network’s DNS resolver with [`POST /v2/dns_servers`](https://api.telnyx.com/v2/dns_servers).

A DNS resolver runs in one region. The region must have a WireGuard Interface of the Network and offer `dns_server` in Coverage. Provisioning takes minutes, and `--wait` prints the resolver's address on the Network once it is provisioned:

```bash Workstation
telnyx-edge network dns create acme-hq --region ashburn-va --wait
```

The resolver gets an address in `172.27.240.0/21`. `telnyx-edge network dns get` shows it:

```bash
telnyx-edge network dns get acme-hq-dns-ashburn-va
```

```text
FIELD        VALUE
----------   ------------------------------------
Name         acme-hq-dns-ashburn-va
ID           018e5b00-4718-47f7-b53b-9afc6c16ad82
Network      abd91c8d-579b-4f1f-9937-02165749de20
Region       ashburn-va
Status       provisioned
Address      172.27.240.14
Zones        private.telnyxcompute.com
Forwarders   public resolvers
Created At   Nov 4, 2026, 19:16
Updated At   Nov 5, 2026, 18:55
```

`Zones` lists the zones the resolver answers itself, and `Forwarders` where it sends a name outside every zone. [`GET /v2/dns_servers/{id}`](https://api.telnyx.com/v2/dns_servers/{id}) also returns the zones the resolver Forward a Zone. `telnyx-edge network dns list`, `delete`, and `retry` manage the resolvers of an account, and `retry` deploys a resolver whose status is `failed` again.

## Pricing

A DNS resolver is billed as a monthly recurring charge (MRC).

| Resource | MRC |
| --- |
| DNS resolver | $50 per DNS resolver |

The Network and its WireGuard Interfaces are billed at their own rates.

---
title: 'Telnyx Tunnel: Private Network Connectivity'
summary: Telnyx Tunnel connects a Network to services behind a user's router/firewall
  via an outbound TLS process, without modifying network infrastructure. It relays
  specific flows declared through routes or private services Only.
sources:
- url: https://developers.telnyx.com/docs/network/tunnel
- url: https://developers.telnyx.com/docs/network/tunnel/concepts/connections
- url: https://developers.telnyx.com/docs/network/tunnel/concepts/lifecycle
- url: https://developers.telnyx.com/docs/network/tunnel/concepts/what-it-is
- url: https://developers.telnyx.com/docs/network/tunnel/concepts/what-it-is-not
- url: https://developers.telnyx.com/docs/network/tunnel/features/private-services
- url: https://developers.telnyx.com/docs/network/tunnel/features/routes
- url: https://developers.telnyx.com/docs/network/tunnel/limitations
- url: https://developers.telnyx.com/docs/network/tunnel/operations/run-as-a-service
- url: https://developers.telnyx.com/docs/network/tunnel/operations/test-a-destination
- url: https://developers.telnyx.com/docs/network/tunnel/quick-start
updated_at: 2026-12-15T16:19:23Z
---

# Telnyx Tunnel: Private Network Connectivity

Telnyx Tunnel connects a Network to services behind a user's router/firewall via an outbound TLS process, without modifying network infrastructure. It relays specific flows declared through routes or private services Only.

## Overview

A Tunnel connects a [Network](/docs/network/overview) to the user's site without modifying its router or firewall. A tunnel process runs on a host within the user's network and opens an outbound TLS connection to Telnyx.

Traffic flows from clients on the Network to destinations behind the tunnel. Routes send entire CIDRs to the tunnel, while private services (Preview) target individual services under private hostnames.

## What It Is

### From the User's Network

- **A Process on One Host**: Opens one outbound TLS connection to Telnyx (`tunnel-relay.telnyx.com:8443`). Requires no public IP, port forward, or firewall rule changes.
- **No Root**: Runs as a normal user. Creates no interfaces or routes.
- **Streams on That Connection**: Sends token on connect; Telnyx confirms it. Opens a stream per flow with a connect request naming the destination.
- **A Client Like Any Other**: Dials destinations as any local program would. Web services see requests coming from the tunnel host.

### From the Network

- **The Next Hop of a Route**: Routes name the tunnel as next hop for CIDRs.
- **Telnyx Terminates the Client's Connection**: Terminates client TCP connection and opens a stream to the process. On refusal, resets the client connection.

## What It Is Not

- Does not join two networks (unlike a VPN).
- Does not add interfaces, routes, or listening ports to the tunnel host.
- Hosts behind the tunnel cannot initiate connections toward the Network.
- Does not carry arbitrary IP packets; re-originates TCP connections and forwards supported UDP/ICMP datagrams only.
- Destinations see the tunnel host address, not the original client.

## Connections

1. Tunnel process opens outbound TLS connection and sends token; Telnyx confirms it.
2. Client opens TCP connection A to destination; route brings it to Telnyx.
3. Telnyx opens a stream on the tunnel process connection with a connect request (protocol, destination, Network, client address).
4. Process dials the destination as connection B (ordinary local connection).
5. Process answers or refuses; refusal resets connection A.
6. Bytes flow across A, stream, and B until closure.

Each flow is a separate connect request per tunnel process. With multiple processes, flows are spread in turn.

### One Connect Request per Flow

Each flow becomes its own connect request naming one destination. With two processes and three requests, the web service sees connections from both tunnel hosts.

Debug logging available with `-v`:

```
{"level":"DEBUG","msg":"tunnel: relaying","dest":"10.20.3.7:8080"}
{"level":"INFO","msg":"tunnel: dial failed","dest":"10.20.3.7:9999","error":"connection refused"}
```

## Lifecycle

| Status | Meaning |
| --- | --- |
| inactive | No tunnel process connected. |
| healthy | One or more processes connected. |
| degraded (Preview) | Connected process fails to reach destinations. |

| Route Status | Meaning |
| --- | --- |
| pending | Route installing on Network. |
| active | Route carries traffic. |
| inactive | Tunnel has no connected process. |
| failed (Preview) | Route failed to install. |

### Replicas

Multiple hosts can run the same token. Flows spread across connected processes. Failover does not migrate in-flight flows. Reconnects automatically within seconds.

### Tunnel Token

- Shown once at creation/rotation; stored as hash by Telnyx.
- Not an API key; cannot create/change/delete resources.
- `[Rotation](/api-reference/tunnels/rotate-a-tunnel-token)` invalidates old token.
Old token processes keep running until reconnect, then exit:

```
Error: tunnel: token rejected (rotate-token issued a new one?)
```

### Deletion

Cannot delete a tunnel named by a route. CLI reports blocking routes.

## Features

### Routes

Attaches a Network, CIDR, and tunnel next hop. Traffic in the CIDR goes via the tunnel.

```
telnyx-edge network route add acme-prod 10.20.0.0/16 --tunnel chicago-dc
```

One tunnel serves multiple Networks; each Network reaches only its own CIDRs.

### Private Services (Preview)

Registers one destination behind a tunnel under a Network-only hostname.

```
telnyx-edge network service add acme-prod wiki --tunnel chicago-dc --service https://10.20.3.7:8443 --hostname wiki.corp.internal
```

Bindings fix the destination, so requests set only their path:

```ts
const page = await env.WIKI.fetch("/runbooks/deploys");
```

## Limitations

### Functions and CPU Sandboxes

Functions with network binding reach tunnel routes without redeploy. CPU sandboxes (Preview) reach private TCP destinations only.

### One Tunnel per Network

All tunnel routes on a Network must point to the same tunnel. Adding a route to a different tunnel returns HTTP 422.

### Protocol Support

Supports TCP, UDP, and ICMP echo (ping) with CLI v0.8.0+. Not a general-purpose IP tunnel. CPU sandboxes support TCP only.

### One Relay Region

All tunnel processes connect to one US relay at `tunnel-relay.telnyx.com:8443`.

## Operations

### Quick Start

Requirements: Network with WireGuard Interface, function with network binding, tunnel host with outbound connectivity, and telnyx-edge CLI v0.5.14+.

Steps:
1. Create tunnel: `telnyx-edge tunnel create chicago-dc`
2. Run process: `telnyx-edge tunnel run --token tnl_…` (set `TELNYX_TUNNEL_TOKEN` env to omit)
3. Check status: `telnyx-edge tunnel get chicago-dc`
4. Route subnet: `telnyx-edge network route add acme-prod 10.20.0.0/16 --tunnel chicago-dc`
5. Reach from function:

```ts
const response = await env.PRIVATE_NET.fetch("http://10.20.3.7:8080/");
```

### Run as a Service (Preview)

Installs as systemd/launchd service:

```
sudo telnyx-edge tunnel service install --token tnl_…
```

Starts at boot, restarts on failure. Token written to root-readable file.

### Test a Destination (Preview)

Dials destination from tunnel host without Telnyx involvement:

```
telnyx-edge tunnel test https://10.20.3.7:8443
```

Output:
```
ok — TLS handshake completed in 4 ms
```

## Diagram Reference

See `_images/tunnel-diagram.png` for network topology visualization.

## See Also

- [Quick Start](/docs/network/tunnel/quick-start)
- [Limitations](/docs/network/tunnel/limitations)
- [Connections](/docs/network/tunnel/concepts/connections)
- [Lifecycle](/docs/network/tunnel/concepts/lifecycle)
- [What It Is](/docs/network/tunnel/concepts/what-it-is)
- [Routes](/docs/network/tunnel/features/routes)
- [Private Services](/docs/network/tunnel/features/private-services)

## External References

- [Telnyx Tunnel API](https://developers.telnyx.com/api-reference/tunnels)
- [Edge Compute Bindings](https://developers.telnyx.com/docs/edge-compute/runtime/bindings/network)

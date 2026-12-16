---
title: Telnyx Virtual Cross Connect (VXC)
summary: A Virtual Cross Connect (VXC) provides dedicated Layer 2 connectivity between
  a Telnyx Point of Presence and AWS, GCP, or Azure clouds. The API endpoint is /v2/network_agents_gateway/vxc.
  This page covers pricing, coverage, the full API reference, and step-by-step setup
  guides for all three cloud providers.
sources:
- url: https://developers.telnyx.com/docs/network/vxc/api
- url: https://developers.telnyx.com/docs/network/vxc/aws
- url: https://developers.telnyx.com/docs/network/vxc/azure
- url: https://developers.telnyx.com/docs/network/vxc/cost
- url: https://developers.telnyx.com/docs/network/vxc/coverage
- url: https://developers.telnyx.com/docs/network/vxc/gcp
- url: https://developers.telnyx.com/docs/network/vxc/intro
updated_at: 2026-12-15T16:19:44Z
---

# Telnyx Virtual Cross Connect (VXC)

*Part 2 of 2 — see also: [Part 1](telnyx-virtual-cross-connect-vxc--part-1.md)*

A Virtual Cross Connect (VXC) provides dedicated Layer 2 connectivity between a Telnyx Point of Presence and AWS, GCP, or Azure clouds. The API endpoint is /v2/network_agents_gateway/vxc. This page covers pricing, coverage, the full API reference, and step-by-step setup guides for all three cloud providers.

## GCP Setup

![GCP Architecture](/assets/images/vxc-gcp-architecture.png "GCP Architecture")

### Prerequisites (GCP)

1. **VLAN Attachment**: Create a "Partner Interconnect Connection" / "Set up unencrypted Interconnect" in the Google Cloud Console. Choose the network, region (matching a Telnyx PoP), and set MTU to 8896. Create or choose a router.
2. **Pairing Key**: After creating the attachment, Google displays a pairing key in the format `<uuid>/<region>/<n>` (e.g., `718639df-e02e-49ba-856b-0d86b17e77f4/us-central1/1`). Copy it. For redundant connections, create two attachments and collect both keys.

### Prerequisites (Telnyx)

If you don't have a Network Overview, create one. Note the `network_id` — required when creating a VXC.

### Create VXC Resource (Telnyx)

For a **single** connection:

```http request
POST /v2/network_agents_gateway/vxc HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "customer_name": "my-company",
    "network_id": "<network-id>",
    "type": "single",
    "csp": "GCP",
    "region": "us-central1",
    "location": "Chicago IL, US",
    "speed": "50M",
    "primary_pairing_key": "<uuid>/<region>/1",
    "bgp_key_primary": "<optional-md5-auth-key>"
}
```

For a **redundant** connection, set `type` to `"redundant"`, add `secondary_pairing_key`, and include `bgp_key_secondary`.

**Key notes for GCP**:
- `csp_account` is not required (unlike AWS).
- `cross_connect` CIDRs are optional on create — GCP assigns BGP peering IPs. Supply `/29` to pre-configure, or set via PATCH after provisioning.
- If you supply `bgp_key_primary`, configure the same MD5 key on the Google Cloud Router BGP session — both peers must match.
- Poll `GET /v2/network_agents_gateway/vxc/{vxc_id}` to track provisioning (`pending` → `created` or `failed`).

### Activate Connection (GCP)

Set "Peer ASN" to 63440 (Telnyx) in the Google Cloud Console.

### Set Cross-Connect CIDRs (Telnyx)

After activation, Google assigns BGP peering IPs. Configure P2P `/29` subnets via PATCH:

```http request
PATCH /v2/network_agents_gateway/vxc/{vxc_id} HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "cross_connect": {
        "primary": "169.254.2.0/29",
        "secondary": "169.254.2.8/29"
    }
}
```

GCP uses `/29` subnets. The first usable IP goes to the GCP router; the second to Telnyx.

### Enable Routing (Telnyx)

```http request
PATCH /v2/network_agents_gateway/vxc/{vxc_id} HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "bgp_enabled": true
}
```

On Google, the "Status" will show as "Up."

### Validate Connection (GCP)

Verify routes in VPC networks → cloud router. SSH into a VM and run `traceroute sip.telnyx.com`.

## Azure Setup

![Azure Architecture](/assets/images/vxc-azure-architecture.png "Azure Architecture")

### Prerequisites (Azure)

1. **Create ExpressRoute Circuit**: In the Azure Portal, create a circuit with the matching region from the coverage API, Port Type `Provider`, Provider `Equinix`, matching peering location, available bandwidth, and SKU `Standard`. "Provider status" should show "Not provisioned."

### Prerequisites (Telnyx)

If you don't have a Network Overview, create one first.

### Create VXC Resource (Telnyx)

```http request
POST /v2/network_agents_gateway/vxc HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "customer_name": "my-company",
    "network_id": "<network-id>",
    "type": "single",
    "csp": "AZU",
    "primary_service_key": "<expressroute-service-key>",
    "region": "germanywestcentral",
    "location": "Frankfurt, DE",
    "speed": "50M",
    "bgp_asn": 12076,
    "bgp_key_primary": "<optional-md5-auth-key>"
}
```

Take note of from the response:
- `id`
- `primary_cloud_ip`
- `primary_bgp_key`

If you supply `bgp_key_primary`, configure the same MD5 key on the Azure ExpressRoute private peering — both peers must match.

### Enable Routing (Telnyx)

```http request
PATCH /v2/network_agents_gateway/vxc/{vxc_id} HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "bgp_enabled": true
}
```

Poll `GET /v2/network_agents_gateway/vxc/{vxc_id}` until `bgp_enabled` is `true`.

### Azure Private Peering (Azure)

"Provider status" must show "Provisioned" before this step. Configure:
- **Peer ASN**: 63440 (Telnyx)
- **Subnets**: IPv4
- **IPv4 Primary subnet**: `/30` block including `primary_cloud_ip`
- **IPv4 Secondary subnet**: next `/30` block
- **VLAN ID**: valid VLAN range
- **Shared key**: `primary_bgp_key`
- **Public IP address**: Create new (Standard SKU)

After saving, wait for deployment. View the route table — Telnyx IPs should be advertised.

### Virtual Network and Gateway (Azure)

Create a Virtual Network in the same region, add a Gateway subnet, then create a Virtual Network Gateway (ExpressRoute type, Standard SKU). This may take 20+ minutes. While it deploys, create a Virtual Machine in the same VNet.

### Add Gateway Connection (Azure)

Create a connection of type "ExpressRoute" linking the Virtual Network Gateway and the ExpressRoute circuit. Set routing weight to 0.

### Validate Connection (Azure)

Ensure all resources are deployed: ExpressRoute, Virtual Network, Virtual Network Gateway & connection, Virtual Machine. SSH into the VM and run `traceroute sip.telnyx.com` and `sip.telnyx.eu`.

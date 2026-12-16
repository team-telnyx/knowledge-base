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

*Part 1 of 2 — see also: [Part 2](telnyx-virtual-cross-connect-vxc--part-2.md)*

A Virtual Cross Connect (VXC) provides dedicated Layer 2 connectivity between a Telnyx Point of Presence and AWS, GCP, or Azure clouds. The API endpoint is /v2/network_agents_gateway/vxc. This page covers pricing, coverage, the full API reference, and step-by-step setup guides for all three cloud providers.

## Overview

A Virtual Cross Connect (VXC) is a dedicated Layer 2 connection between a Telnyx Point of Presence (PoP) and a cloud service provider (AWS, GCP, or Azure), providing private, low-latency connectivity without traversing the public internet. The API endpoint is `/v2/network_agents_gateway/vxc`.

## Pricing

VXCs are billed by both Telnyx and the cloud provider. Telnyx Monthly Recurring Charge (MRC) per VXC:

| Speed | AWS | GCP | Azure |
|-------|-----|-----|-------|
| 50 Mbps | 100 | 100 | 200 |
| 100 Mbps | 125 | 125 | 250 |
| 200 Mbps | 150 | 150 | 300 |
| 300 Mbps | 175 | 175 | 400 |
| 400 Mbps | 200 | 200 | 500 |
| 500 Mbps | 225 | 225 | 600 |
| 1 Gbps | 450 | 450 | 1000 |

Cloud provider charges are separate — see the respective provider's documentation.

## Coverage and Availability

A VXC connects a Telnyx PoP (e.g., `CH1` in Chicago) to a cloud provider region. Use the coverage API to discover available pairings and bandwidths:

```http
GET /v2/network_agents_gateway/vxc/coverage?filter[cloud_provider]=<aws|gcp|azu>
```

Supported filters: `filter[cloud_provider]`, `filter[location.pop]`, `filter[location.code]`, `page[number]`, `page[size]`. The response includes `cloud_provider`, `cloud_provider_region`, `location` (with `pop`, `site`, `name`, `code`), and `available_bandwidth` in Mbps. Each VXC connects a Telnyx end (see Network Coverage) to a cloud provider region.

## API Reference

### Required Parameters (All Providers)

| Parameter | Description |
|-----------|-------------|
| `customer_name` | Human-readable identifier for the customer or connection. |
| `network_id` | UUID of the Network Overview the VXC attaches to. Required on create. |
| `type` | `single` or `redundant`. |
| `csp` | Cloud service provider: `AWS`, `GCP`, or `AZU`. |
| `region` | Cloud provider region (e.g., `us-east-1`). |
| `location` | Telnyx PoP location name (e.g., `Ashburn VA, US`). |
| `speed` | Connection speed: `50M`, `100M`, `200M`, `500M`, or `1G`. |

### Provider-Specific Parameters

| Parameter | AWS | GCP | Azure | Description |
|-----------|-----|-----|-------|-------------|
| `csp_account` | Required | Optional | Optional | AWS account ID. |
| `cross_connect` | Required | Optional | Optional | P2P BGP peering CIDR(s). AWS `/30`; GCP `/29`; Azure `/30`. |
| `primary_pairing_key` | — | Required | — | GCP VLAN attachment pairing key (`<uuid>/<region>/<n>`). |
| `secondary_pairing_key` | — | Required (redundant) | — | GCP secondary pairing key. |
| `primary_service_key` | — | — | Required | Azure ExpressRoute circuit service key. |
| `secondary_service_key` | — | — | Required (redundant) | Azure secondary service key. |
| `bgp_asn` | Optional | Optional | Optional | BGP ASN (0–65535). |
| `bgp_key_primary` | Optional | Optional | Optional | MD5 BGP auth key for primary. |
| `bgp_key_secondary` | Optional | Optional | Optional | MD5 BGP auth key for secondary (redundant only). |

### Cross-Connect CIDRs

- **AWS**: `/30` required on create, e.g. `{"primary": "169.254.0.0/30"}`. Add `secondary` for redundant.
- **GCP**: `/29`, e.g. `{"primary": "169.254.2.0/29", "secondary": "169.254.2.8/29"}`. Optional on create; set via PATCH. GCP takes the first usable IP, Telnyx the second.
- **Azure**: `/30`. Optional on create; set via PATCH.

### PATCH Fields

All fields optional; omit to leave unchanged.

| Field | Description |
|-------|-------------|
| `cross_connect` | Set/update P2P CIDRs. GCP requires `/29`; Azure requires `/30`. |
| `bgp_key_primary` | Update primary BGP MD5 auth key. |
| `bgp_key_secondary` | Update secondary BGP MD5 auth key. |
| `bgp_enabled` | `true` = enable routing (routes advertised); `false` = disable (BGP stays up, no routes). |
| `private_ips` | Customer VPC IPs for static NAT entries. |

### Polling and Listing

After create or update, poll `GET /v2/network_agents_gateway/vxc/{vxc_id}` — reports `pending`, then `created` or `failed`. To list:

```http
GET /v2/network_agents_gateway/vxc?filter[network_id]=<uuid>
Host: api.telnyx.com
Authorization: Bearer ***
```

Supports `filter[network_id]`, `filter[customer_name]`, `page[number]`, `page[size]`.

## AWS Setup

![AWS Architecture](/assets/images/vxc-aws-architecture.png "AWS Architecture")

### Prerequisites (AWS)

1. **VPC**: Create a VPC in the intended region (e.g., `eu-central-1`) with an RFC1918 IPv4 CIDR (e.g., `10.10.11.0/24`), no IPv6, default tenancy.
2. **Virtual Private Gateway**: Create and attach a VPG to the VPC. Note the default AWS ASN (64512) — needed for VXC creation.
3. **Route Table**: Configure VPC route table.
4. **Internet Gateway** (optional): Create and attach an IGW.
5. **Subnet**: Create a subnet within the VPC CIDR block.
6. **EC2**: Spin up an EC2 instance with a public IP for SSH.
7. **Account ID**: Note the AWS account ID.

### Prerequisites (Telnyx)

If you don't have a Network Overview, create one first.

### Create VXC Resource

```http request
POST /v2/network_agents_gateway/vxc HTTP/1.1
Host: api.telnyx.com
Content-Type: application/json
Authorization: Bearer ***

{
    "customer_name": "my-company",
    "network_id": "<network-id>",
    "type": "single",
    "csp": "AWS",
    "csp_account": "<aws-account-id>",
    "region": "eu-central-1",
    "location": "Frankfurt, DE",
    "speed": "50M",
    "cross_connect": {"primary": "169.254.0.0/30"},
    "bgp_asn": 64512,
    "bgp_key_primary": "<optional-md5-auth-key>"
}
```

Take note of the VXC ID returned.

### Direct Connect (AWS)

Accept the connection in your AWS account within 1 hour of VXC creation, or the VXC is deleted.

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

The AWS connection will show as "available."

### Virtual Interface (AWS)

Create a **Private** virtual interface:
- **Gateway Type**: Virtual Private Gateway (the one created earlier).
- **BGP ASN**: 63440 (Telnyx ASN).
- **Your router peer IP**: `primary_telnyx_ip`
- **Amazon router peer IP**: `primary_cloud_ip`
- **BGP authentication key**: `primary_bgp_key`

### Validate Connection (AWS)

SSH into an EC2 instance and ping/traceroute to verify traffic routes over the VXC.

---
title: Telnyx Virtual Private Cloud Overview
summary: A Virtual Private Cloud (VPC) in Telnyx is built around a Network (the user's
  VRF domain) with routes, DNS, and interfaces connecting private sites and clouds.
sources:
- url: https://developers.telnyx.com/docs/virtual-private-cloud
updated_at: 2026-12-15T16:21:22Z
---

# Telnyx Virtual Private Cloud Overview

A Virtual Private Cloud (VPC) in Telnyx is built around a Network (the user's VRF domain) with routes, DNS, and interfaces connecting private sites and clouds.

## Core Components

A Virtual Private Cloud (VPC) is built from several components. The first three shape the Network itself, while the rest connect it to the user's sites and clouds.

### Network
The Network is the user's virtual routing and forwarding (VRF) domain in Telnyx. It is the core around which all other VPC resources are organized.

### Routes
Routes determine where the Network sends each subnet. They define the forwarding behavior of the Network.

### DNS Resolver
The DNS Resolver serves as the DNS for the Network, providing resolution for the user's hosts and for Telnyx resources on the Network.

## Connection Components

These components connect the Network to the user's on-premises sites and cloud environments.

### WireGuard Interface
Connects hosts, sites, and clouds to the Network over WireGuard. Peers require no inbound firewall port.

### Tunnel
Connects hosts at the user's site to the Network through a Tunnel process, with no changes needed to the site's router or firewall.

### Tailscale Subnet Router
Connects a tailnet to the Network through a router operated by Telnyx. Devices on the tailnet need to install nothing new.

### Virtual Cross Connect (VXC)
Connects AWS, Google Cloud, and Azure VPCs to the Network through each provider's direct connection, keeping traffic off the public internet.

For more detailed information on each component, refer to the respective documentation pages linked above.

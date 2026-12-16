---
title: Edge Device Deployment with Telnyx Private Wireless Gateway
summary: Tutorial for securely deploying a Cradlepoint IBR200 router at the edge of
  a corporate network using a Telnyx IoT SIM, a WireGuard Cloud VPN, a Private Wireless
  Gateway, and SSH management over a private IP address.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/edge-deployment
updated_at: 2026-12-15T16:11:35Z
---

# Edge Device Deployment with Telnyx Private Wireless Gateway

Tutorial for securely deploying a Cradlepoint IBR200 router at the edge of a corporate network using a Telnyx IoT SIM, a WireGuard Cloud VPN, a Private Wireless Gateway, and SSH management over a private IP address.

## Overview
This tutorial deploys a Cradlepoint IBR200 router at the edge of a corporate network hosted on Digital Ocean. The SIM card is restricted to the corporate network only (no direct public internet access) and is managed via SSH over a private IP address.

The architecture connects a Digital Ocean Droplet (Linux server) to a VRF-defined network on the Telnyx MPLS backbone via a WireGuard client. A Private Wireless Gateway (PWG) — a dedicated Dockerized packet gateway in the Telnyx mobile core — is associated with the same VRF network so that the SIM receives a private IP reachable from the Droplet. Once end-to-end reachability is confirmed, SSH is enabled on the Cradlepoint for direct CLI access.

![Edge Device Deployment with Private Wireless Gateways](/assets/images/edge_device_deployment__1_.svg)

## Prerequisites
* Cradlepoint IBR200 cellular router with an inserted Telnyx SIM card
* Digital Ocean Droplet running Ubuntu Server
* Access to the Telnyx Mission Control Portal
* Network resource in the portal for the Cloud VPN

## Step 1: SIM Card Setup
Order and register a Telnyx SIM card via the Wireless section of the [Mission Control Portal](https://portal.telnyx.com). SIM cards are ordered in the portal and registered through the wireless registration flow. See the [IoT SIM quickstart guide](https://developers.telnyx.com/docs/iot-sim/get-started) for full registration details.

When the SIM is inserted into the Cradlepoint, set the APN to `data00.telnyx`. This is the only custom configuration required for the SIM to connect.

## Step 2: Cloud VPN Setup
Configure a WireGuard client on a Digital Ocean Ubuntu Droplet to connect into a Cloud VPN on the Telnyx MPLS backbone. Follow the Digital Ocean Ubuntu Server to Cloud VPN tutorial for the complete procedure.

Validate the configuration by pinging the server endpoint on the Telnyx network from the Droplet. Once the ping succeeds, proceed to the next step.

## Step 3: Cradlepoint IBR200 Setup
Before creating the Private Wireless Gateway, briefly connect the Telnyx SIM to the public internet through the Cradlepoint to confirm basic cellular connectivity. Follow the [Cradlepoint IBR200 Cellular Router Setup Guide](https://developers.telnyx.com/docs/iot-sim/cradlepoint-ibr200-cellular).

Connect a device to the Cradlepoint network and verify public internet access. Once confirmed, move to the next step.

## Step 4: Private Wireless Gateway Setup
A Private Wireless Gateway (PWG) must be associated with a Network resource in the portal. Create the PWG in the [Private Wireless Gateways subsection](https://portal.telnyx.com/#/app/wireless/private-wireless-gateways) of the Wireless section.

Click **Create PWG**, enter a name, and select the Network resource used for the Cloud VPN in Step 2.

![Create a Private Wireless Gateway using an existing Network](/assets/images/create-pwg-details.png)

The PWG may take up to 15 minutes to provision as it deploys a new Dockerized PGW instance in the mobile core.

When the PWG status changes to __provisioned__, associate it with a SIM Group:
1. Navigate to the relevant SIM Group in the portal.
2. Set the PWG to the one just created.
3. Associate only the SIM inserted into the Cradlepoint (recommended for this tutorial).

Adding a SIM group to a new PBG by default removes the SIMs’ access to the public internet, restricting them to the private VRF network.

Now verify reachability between the Droplet and the SIM:
1. Log into the Digital Ocean Ubuntu Server.
2. Find the SIM card’s IP address in the portal drill-down view.
3. Run `ping [SIM_CARD_IP]` from the Droplet.

Once the ping succeeds, proceed to SSH configuration.

## Step 5: Cradlepoint SSH Configuration
Enable SSH access on the Cradlepoint device via the configuration console:
1. Connect to the Cradlepoint WiFi network and open a browser to the LAN IP (`192.168.0.1` by default) or hostname (`cp`).
2. Navigate to __System__ → __Administration__.
3. For local management: select __Local Management__ and check __Enable SSH Server__. Click **Save**.
4. For remote management: select __Remote Admin__ and check __Allow Remote SSH Access__. Click **Submit**.

> **Allow Weak Cipher Support** is off by default. Enable it under __System > Administration > Local Management > Allow Weak Cipher Support__ if your SSH client uses an older cipher or encryption algorithm.

### Connect via SSH
From the Digital Ocean Droplet, run:

```bash
ssh admin@[SIM_CARD_IP]
```

Enter the same password used for the Cradlepoint management console. You now have CLI access to the Cradlepoint over the private VRF network with no public internet access.

## Notes and Next Steps
This deployment restricts the SIM to the corporate network only. A follow-up tutorial will demonstrate how to open the SIM to the public internet. For troubleshooting, verify WireGuard tunnel health, PWG provisioning status, and that the SIM has received an IP within the VRF network before attempting SSH.

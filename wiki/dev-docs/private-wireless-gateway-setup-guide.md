---
title: Private Wireless Gateway Setup Guide
summary: Instructions for setting up a Telnyx Private Wireless Gateway including Cloud
  VPN configuration, PWG interface creation, SIM group assignment, and routing setup.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/private-wireless-gateway-how-to
updated_at: 2026-12-15T16:11:55Z
---

# Private Wireless Gateway Setup Guide

Instructions for setting up a Telnyx Private Wireless Gateway including Cloud VPN configuration, PWG interface creation, SIM group assignment, and routing setup.

## Overview

This guide walks through the three-step process for configuring a Private Wireless Gateway (PWG) on the Telnyx platform, enabling secure private connectivity for IoT SIM cards.

![Private Wireless Gateways 1](/assets/images/pwg-stepbystep-1.svg)

## Step 1: Set up Cloud VPN

1. Navigate to the [Network section](https://portal.telnyx.com/#/app/next/networking/networks) in the portal and select "Create Network".
2. Set the network name and click "Create".
3. Add a VPN Interface, enter a name, and click "Create".
4. Wait for provisioning to complete, then click "Next Step".
5. Add a peer for the VPN by choosing a name and clicking "Create Peer".
6. Store the Private Key safely.
7. Skip "Buy global IP" if not needed.

## Step 2: Create a Private Wireless Gateway

![Private Wireless Gateways 1](/assets/images/pwg-stepbystep-3.svg)

1. Select "Create PWG Interface" in the Wireless section of the portal.
2. Name it and select the network from Step 1. The region must match the VPN interface.
3. Accept the MRC charge.
4. Wait for status to transition from Provisioning to Provisioned.
5. Create a SIM Group, then edit it and click "Connect PWG" to assign the PWG.
6. Add SIM cards to the group individually or via the bulk action "Manage SIM Cards Setting".

## Step 3: Configure routing

![Private Wireless Gateways 1](/assets/images/pwg-stepbystep-4.svg)

The network default gateway must be set up manually by the Telnyx Network team. Contact support via the Mission Control Portal chat.

Once configured, you can control which external destinations are reachable from devices connected through the PWG and which are blocked.

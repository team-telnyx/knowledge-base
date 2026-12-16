---
title: Cradlepoint IBR200 Cellular Router Setup with Telnyx SIM
summary: Guide to setting up the Cradlepoint IBR200 LTE router with a Telnyx Wireless
  SIM card for secure, cloud-managed IoT networking.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/cradlepoint-ibr200-cellular
updated_at: 2026-12-15T16:11:32Z
---

# Cradlepoint IBR200 Cellular Router Setup with Telnyx SIM

Guide to setting up the Cradlepoint IBR200 LTE router with a Telnyx Wireless SIM card for secure, cloud-managed IoT networking.

## Overview

The Cradlepoint IBR200 is a compact, semi-ruggedized LTE router designed for secure, cloud-managed IoT networking. It enables use of low-cost M2M/IoT data plans via the Telnyx Wireless SIM, and with NetCloud Perimeter, provides advanced security for PCI-compliant networking of vulnerable IoT devices. This guide walks you through setting up the Cradlepoint IBR200 cellular router with a Telnyx SIM card.

![Cradlepoint IBR200](/assets/images/rtaimage.jpg)

## Prerequisites

1. A Telnyx Portal account and active Telnyx SIM card with data plan. Check out the Quickstart Guide to get set up.
2. The Cradlepoint IBR200 device.
3. A Netcloud Essentials Cloud subscription is required for full functionality of this Cradlepoint modem. Without this, many features will be disabled. This guide covers basic connectivity which does **not** require the subscription.

## Setup Instructions

1. **Insert the Telnyx SIM card** into your Cradlepoint device. The device only accepts the standard SIM card (the largest size from your Telnyx SIM card kit).
2. **Power on the device** by connecting it to its charging adapter.
3. **Access the web interface**: Open a web browser and navigate to `192.168.0.1` (the router's default gateway). Log in with:
   - Username: `admin`
   - Password: the serial number on the label at the bottom of the device.

   ![Cradlepoint login screen](/assets/images/cradlepoint1.png)

4. Click the **"Connection Manager"** tab.

   ![Connection Manager tab](/assets/images/capture.jpeg)

5. Click **"Add"**.

   ![Add WAN profile](/assets/images/capture-1-.jpeg)

6. **Specify the WAN Interface Profile**:
   - Profile name: `Telnyx SIM`
   - Type: `Modem`
   - Leave everything else unchecked.

   ![WAN Interface Profile configuration](/assets/images/capture3.png)

7. On the next page, click **"SIM/APN/Auth"** and configure the APN:
   - SIM Card Lock: `No Pin Required`
   - Access Point Name (APN): `Default Override`
   - APN value: `data00.telnyx`

   ![SIM/APN/Auth configuration](/assets/images/capture8.png)

8. Click **"Save"**. The device may take a few minutes to establish a connection.

## Verifying Connectivity

After saving, verify connectivity by returning to the "Connection Manager" tab.

![Connection Manager verification](/assets/images/capture-2-.jpeg)

## First Network Attach

The Telnyx SIM has access to all network types and many different operators, so it can take time to attach to a network for the first time. Once it connects to a network, that network is added to the list of priority operators to ensure a fast connection going forward. The first attach can take up to 30 minutes.

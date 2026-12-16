---
title: Pepwave MAX BR1 Mini LTE Setup with Telnyx SIM
summary: The Pepwave MAX BR1 Mini is an industrial-grade 4G LTE router from Peplink,
  suitable for vehicle, M2M, and Out of Band Management deployments. This guide covers
  the standalone setup of the device with a Telnyx Wireless SIM card, without using
  the InControl Cloud Controller.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/pepwave-max-br1-mini-lte
updated_at: 2026-12-15T16:12:09Z
---

# Pepwave MAX BR1 Mini LTE Setup with Telnyx SIM

The Pepwave MAX BR1 Mini is an industrial-grade 4G LTE router from Peplink, suitable for vehicle, M2M, and Out of Band Management deployments. This guide covers the standalone setup of the device with a Telnyx Wireless SIM card, without using the InControl Cloud Controller.

## About the Pepwave MAX BR1 Mini

The Pepwave MAX BR1 Mini is the latest industrial-grade, 4G LTE router from Peplink. It features a lightweight, small footprint suitable for installation in vehicles, M2M deployments, or as cellular backup / Out of Band Management for home or office. It works seamlessly with Telnyx Wireless SIMs.

**Original location:** Wireless > IoT > pepwave-max-br1-mini-lte

![Pepwave Max BR1 Mini ](/assets/images/31jymm9lhnl._ac_.jpg)

## Prerequisites

1. A Telnyx Portal account and active Telnyx SIM card with data plan. See the IoT SIM Quickstart Guide to get set up.
2. The Pepwave MAX BR1 Mini LTE device.
3. A computer.
4. The latest firmware, available from [Peplink downloads](https://www.peplink.com/support/downloads).

## Setup Instructions

### Insert SIM and Power On

Insert the Telnyx SIM card into either SIM A or SIM B slot on the device and power on. The device only accepts the standard size SIM card (the largest SIM card included in the kit).

### Connect to the Device

Connect via the WiFi credentials listed on the unit below the device, or via the WAN/LAN Ethernet port on the back.

### Access the Admin Interface

Navigate to `192.168.50.1` (the default gateway). Log in with default credentials: username `admin`, password `admin`.

![Pepwave MAX BR1 Mini LTE login screen](/assets/images/capture.jpeg)

### Update Firmware

Navigate to `System` > `Firmware` and upload the firmware file. This may take up to 8 minutes.

![Updating the Pepwave Max BR1 Mini LTE Device firmware](/assets/images/pepwave2.png)

### Configure Cellular Settings

Once the update is complete, you will be directed to the `Dashboards` tab. Click `Details` under WAN Connection Status, then scroll down to `Cellular Settings` and configure:

- **SIM Card:** Specified in Step 1 of this guide
- **LTE/3G:** Auto
- **Band Selection:** Auto
- **Data Roaming:** Checked, Any Countries
- **APN:** Custom, `data00.telnyx`
- **Username:** Leave blank
- **Password:** Leave blank

![Update the cellular settings of your Pepwave Max BR1 Mini LTE device.](/assets/images/pepwave5.png)

### Save and Apply

Scroll to the end of the page and press `Save and Apply`.

## Verify Connectivity

It takes about 2 minutes to connect. Verify by checking `WAN Connection Status` under the `Dashboards` tab, which will show connection to Telecom Italia Mobile.

![Verify the connectivity of your Pepwave MAX BR1 Mini](/assets/images/capture-1-.jpeg)

That's it! You've set up your Pepwave MAX BR1 Mini LTE cellular router with a Telnyx SIM card.

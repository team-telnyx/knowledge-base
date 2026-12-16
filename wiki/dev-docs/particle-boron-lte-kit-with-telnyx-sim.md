---
title: Particle Boron LTE Kit with Telnyx SIM
summary: A step-by-step guide for pairing a Particle Electron Boron LTE development
  kit (LTE Cat M1 or 2G/3G) with a Telnyx SIM card, covering hardware setup, mobile
  app configuration, firmware flashing via Particle CLI, and final network connectivity
  verification.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/particle-boron-lte-kit
updated_at: 2026-12-15T16:12:11Z
---

# Particle Boron LTE Kit with Telnyx SIM

A step-by-step guide for pairing a Particle Electron Boron LTE development kit (LTE Cat M1 or 2G/3G) with a Telnyx SIM card, covering hardware setup, mobile app configuration, firmware flashing via Particle CLI, and final network connectivity verification.

## Overview

The Particle Electron Boron LTE is a development kit based on the Nordic nRF52840 that supports LTE Cat M1 or 2G/3G cellular networks and Bluetooth LE (BLE). It includes built-in battery charging circuitry for Li-Po batteries, making it easy to deploy a local network. This guide walks through pairing the device with a Telnyx SIM card.

## Prerequisites

- A Telnyx Portal account and active Telnyx SIM card with a data plan — see the Get Started with IoT SIM guide.
- An Android or iOS device with internet access.
- The Particle Electron Boron device.
- A computer with CLI.

![Particle Boron LTE CAT-M1 Starter Kit](/assets/images/boron-lte-kit-min_600x.jpg)

## Hardware Setup

1. Connect the LTE antenna to the port on the front of the Particle Electron Boron device.
2. Connect the device to power. It will automatically enter pairing mode.

## Mobile Application Setup

3. Download and install the [Particle mobile app](https://docs.particle.io/quickstart/boron/) for [Android](https://docs.particle.io/quickstart/boron/) or [iOS](https://apps.apple.com/us/app/particle-iot/id991459054/).
4. Open the Particle app and follow these steps:
   - Click "Get Started."
   - Log into your Particle.io account or create a new one.
   - Press the + button at the top right and select your device name (e.g., `boron-ij3`).

   The device will activate its eSIM. You can view it at [console.particle.io](https://console.particle.io). Particle.io includes a 3-month free trial with limited data.

## Enabling Third-Party SIM Support

5. Insert the Telnyx SIM card into the device.
6. Set up your CLI environment using the [Particle CLI guide](https://docs.particle.io/tutorials/developer-tools/cli).
7. Place the device in DFU mode — this mode allows you to interact with the device using a computer. To do so:
   - Press and hold the "Mode" button, then press the "Reset" button once.
   - Keep holding the "Mode" button until the device flashes yellow.
8. Connect the device to your computer via the provided micro-USB cable.
9. Run the following commands:
   - `particle update` — updates the device firmware (1.5.2 as of this guide).
   - `particle flash --usb tinker` — allows your computer to control the device instead of the Particle Cloud.

## Flashing Telnyx SIM Firmware

10. Re-enter DFU mode (repeat Step 7).
11. Download the [TelnyxSIM.cpp file](https://assets.ctfassets.net/4b49ta6b3nwj/2UDzHa6KD1Uf6OkKidxtxD/a620b9e24f5c0997be7e593ae39180ec/TelnyxSIM.cpp) and navigate to the saved location in your CLI.
12. Run the following commands:
   - `particle compile boron` — compiles the source file into a binary.
   - `particle compile boron TelnyxSIM.cpp --saveTo firmware.bin` — creates the firmware.bin file for Telnyx SIM usage.
   - `particle flash --usb firmware.bin` — flashes the firmware onto the device. The device will start using the Telnyx SIM card on the next reboot.

## Restoring Device Control

13. Re-enter DFU mode (repeat Step 7) and run:
   - `particle flash --usb tinker` — restores the device's default behavior.

## Final Network Connection

14. Connect your device to a power adapter. It will connect to the Telnyx network, which may take up to 2 minutes to reflect connectivity.
15. Verify connectivity by viewing your device at [console.particle.io](https://console.particle.io).

That's it! Your Particle Electron Boron LTE device is now set up and running with a Telnyx SIM card.

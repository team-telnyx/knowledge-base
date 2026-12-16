---
title: SIM7600-A 4G HAT for Raspberry Pi Setup Guide
summary: Guide to setting up the SIM7600A 4G HAT on a Raspberry Pi for LTE connectivity
  and GNSS positioning using a Telnyx IoT SIM card.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/sim7600-a-rasp-pui-hat
updated_at: 2026-12-15T16:12:26Z
---

# SIM7600-A 4G HAT for Raspberry Pi Setup Guide

Guide to setting up the SIM7600A 4G HAT on a Raspberry Pi for LTE connectivity and GNSS positioning using a Telnyx IoT SIM card.

## Overview

The SIM7600A 4G HAT is a 4G communication and GNSS positioning module that supports LTE CAT4 with up to 150 Mbps downlink data transfer. It attaches to a Raspberry Pi to provide connectivity for IoT applications, and can also be connected directly to a computer for internet access, SMS, global positioning, and high-speed 4G connections.

## Prerequisites

1. Sign up for a [free Telnyx Portal account](https://telnyx.com/sign-up) and purchase an active Telnyx SIM card with a data plan. Follow the Quickstart Guide to get set up.
2. Raspberry Pi 3 Model B or Raspberry Pi 4 (steps below were developed for Pi 4).
3. Internet connection for initial setup and configuration.

## Preparation Steps

Update the Raspberry Pi by running the following commands:

```bash
sudo apt update -y
sudo apt dist-upgrade -y
sudo rpi-update
```

You may encounter a prompt during `rpi-update`; press `Y` and hit `Enter`.

![Preparation steps](/assets/images/capture.jpeg)

After updates complete, reboot with `sudo reboot`.

Install prerequisite software and libraries (`libqmi-utils` and `udhcpc`):

```bash
sudo apt install libqmi-utils && udhcpc
```

- **libqmi-utils** provides libraries for interacting with Qualcomm-based modems. The SIM7600 uses a Qualcomm MDM9607 chipset.
- **udhcpc** handles modem DHCP leasing, giving the HAT a unique IP from the cellular network separate from the Pi's IP.

Enable UART communication with the device:

```bash
sudo raspi-config
```

- Choose **Interfacing Options (5)**:

![raspi-config menu](/assets/images/capture-1-.jpeg)

- Choose **P6 Serial**:

![serial menu](/assets/images/capture-2-.jpeg)

- Press **No** to the login shell prompt, then reboot:

![disable serial console](/assets/images/screen_shot_2020-03-27_at_8.55.05_am.png)

## Configuring the SIM7600 Module

Activate the module using qmicli commands for Qualcomm devices:

```bash
sudo qmicli -d /dev/cdc-wdm0 --dms-set-operating-mode='online'
```

Verify the module is online with these commands:

```bash
qmicli -d /dev/cdc-wdm0 --dms-get-operating-mode        # Returns Online or Offline
qmicli -d /dev/cdc-wdm0 --nas-get-signal-strength       # Returns signal strength and quality
qmicli -d /dev/cdc-wdm0 --nas-get-home-network          # Returns carrier name or PLMN
```

A WWAN0 interface should now appear in `ifconfig`. Unless otherwise specified, WWAN0 is the default interface.

## Configuring Raw-IP Protocol

Set the module to use raw-ip protocol:

```bash
sudo ip link set wwan0 down
echo 'Y' | sudo tee /sys/class/net/wwan0/qmi/raw_ip
sudo ip link set wwan0 up
```

## Connecting to a Mobile Network

Connect to the Telnyx mobile network using the Telnyx APN:

```bash
sudo qmicli --device=/dev/cdc-wdm0 --device-open-proxy --wds-start-network="ip-type=4,apn=data00.telnyx" --client-no-release-cid
```

After pasting the command, check for and remove any extra newline characters.

## Obtaining an IP Address via DHCP

Set the default route and obtain an IP address:

```bash
sudo udhcpc -i wwan0
```

Tell udhcpc to receive a DHCP lease from the network via the WWAN0 interface:

```bash
ip a s wwan0
```

## Notes

The Telnyx SIM has access to all network types and multiple operators. The first network attach can take up to 30 minutes. After connecting, the network is added to the priority list for faster connections in the future.

You are now connected to the internet. Open a web browser to verify.

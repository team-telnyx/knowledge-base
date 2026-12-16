---
title: Sixfab Raspberry Pi 3G-4G LTE Base HAT Setup Guide
summary: The Sixfab 3G/4G & LTE Base HAT adds mini PCIe cellular connectivity to a
  Raspberry Pi or 40-pin compatible SBC for IoT use cases such as location tracking
  and remote LTE Wi-Fi hotspots. Using a Telnyx SIM with the APN `data00.telnyx`,
  the guide covers system updates, installing the Sixfab QMI quickstart script, bringing
  the modem online, and configuring auto-reconnect for troubleshooting.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/sixfab-rasp-pi-hat
updated_at: 2026-12-15T16:12:45Z
---

# Sixfab Raspberry Pi 3G-4G LTE Base HAT Setup Guide

The Sixfab 3G/4G & LTE Base HAT adds mini PCIe cellular connectivity to a Raspberry Pi or 40-pin compatible SBC for IoT use cases such as location tracking and remote LTE Wi-Fi hotspots. Using a Telnyx SIM with the APN `data00.telnyx`, the guide covers system updates, installing the Sixfab QMI quickstart script, bringing the modem online, and configuring auto-reconnect for troubleshooting.

## Overview

The Sixfab 3G/4G & LTE Base HAT grants your Raspberry Pi or 40-pin Pi-compatible single-board computer a super-simple interface bridge between mini PCIe cellular modems. From low-power LTE-M to ultra-high-speed LTE-Advanced mini PCIe cards supported by this HAT. Both UART and USB communication with modules are available on the shield. This add-on also allows you to create a remote controllable LTE Wi-Fi Hotspot, high-speed GPS tracking and more.

The guide assumes a fresh Raspbian OS installation. Parts of this guide were obtained from [Sixfab's official tutorial website](https://sixfab.com/shop/).

## Initial system setup

Start by ensuring the Raspberry Pi is fully up to date:

```bash
sudo apt update && sudo apt upgrade
sudo apt dist-upgrade
sudo apt install raspberrypi-kernel-headers
reboot
```

## Installing the Sixfab QMI quickstart script

Download the required repository from the Sixfab quickstart script:

```bash
wget https://raw.githubusercontent.com/sixfab/Sixfab_RPi_3G-4G-LTE_Base_Shield/master/tutorials/QMI_tutorial/qmi_install.sh
```

Take ownership of the script and run it. You may be prompted to enter an APN — use `data00.telnyx` for the Telnyx SIM:

```bash
chmod +x qmi_install.sh
sudo ./qmi_install.sh
```

Reboot the device, then get connected.

## Connecting to the network

Navigate to the Quectel directory and bring the modem online:

```bash
cd /files/quectel-CM
sudo ./quectel-CM -s internet
```

> The Telnyx SIM has access to all network types and many different operators. Because of this, the first network attach can take up to 30 minutes. Once it connects, that network is added to the priority operator list so future connections are faster.

## Troubleshooting and auto-connect

If the device doesn't connect to the internet, it either doesn't know the correct APN or the Raspberry Pi has trouble communicating with the modem. An auto-connect process lets the device handle disconnect/reconnect automatically.

1. Make sure the Sixfab HAT is connected.
2. Obtain the auto-connect repository:

```bash
wget https://raw.githubusercontent.com/sixfab/Sixfab_RPi_3G-4G-LTE_Base_Shield/master/tutorials/QMI_tutorial/install_auto_connect.sh
```

3. Take ownership of the script and install it:

```bash
chmod +x install_auto_connect.sh
sudo ./install_auto_connect.sh
```

4. When prompted, enter the APN and double-check the spelling to avoid connectivity issues.
5. Verify the module is active and online:

```bash
sudo systemctl status qmi_reconnect.service
```

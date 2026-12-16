---
title: AT Commands for IoT SIM and Raspberry Pi Cellular HAT
summary: Reference guide for using AT commands with Raspberry Pi HAT cellular modules
  on Telnyx IoT SIMs, covering serial port setup, terminal software, common commands,
  and troubleshooting.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/at-commands
updated_at: 2026-12-15T16:11:23Z
---

# AT Commands for IoT SIM and Raspberry Pi Cellular HAT

Reference guide for using AT commands with Raspberry Pi HAT cellular modules on Telnyx IoT SIMs, covering serial port setup, terminal software, common commands, and troubleshooting.

## Prerequisites

Before running AT commands on a Raspberry Pi HAT cellular module, complete these setup steps:

### Enable the serial port
1. Ensure your Raspberry Pi is up-to-date.
2. Run `sudo raspi-config` and follow the prompts.
3. Choose **Interfacing Options (5)**.
4. Select **P6 Serial**.
5. Press **No** at the prompt, then **Reboot**.

![SIM7600 Raspberry Pi 4G HAT setup - updating your raspberry pi](https://images.ctfassets.net/4b49ta6b3nwj/32lZLsQpn9op9PThdYrl6Z/5829e3aee75954bcc6689d88a7c7fd7a/Capture.JPG)

![SIM7600 Raspberry Pi 4G HAT setup - serial port selection](https://images.ctfassets.net/4b49ta6b3nwj/1bBmYlMDoyZHeDHqdLdwBE/11a315fab3af636cbfc55305119dfa58/Capture.JPG)

![SIM7600 Raspberry Pi 4G HAT setup - reboot confirmation](https://images.ctfassets.net/4b49ta6b3nwj/3mExSWu0Gr1FoT8BFXDRSl/26f1f110483a0617d6ef1be43d660e5d/Screen_Shot_2020-03-27_at_8.55.05_AM.png)

### Install terminal software
The `screen` package is typically installed by default on Linux distros. If not, install it via:

- Debian/Ubuntu: `sudo apt install screen`
- RHEL/CentOS: `sudo yum install screen`

Alternatively, use `minicom` for additional customization. `screen` defaults to `ttyS0` unless otherwise specified.

### Connect to the serial port
- Sample command: `screen ttyUSB3` or `screen ttyS0`
- To identify the device port: `ls -l /dev`
- Debian package repository for `screen`: [packages.debian.org/bullseye/screen](https://packages.debian.org/bullseye/screen)
- `minicom` source: [launchpad.net/ubuntu/+source/minicom](https://launchpad.net/ubuntu/+source/minicom)

## Common AT Commands

| Command | Description | Sample Response |
|---|---|---|
| `AT` | Check if you can communicate with the device ("Hey!" equivalent). | `OK` |
| `AT+COPS=?` | List all available carriers (filters out incompatible ones for your SIM). | `0, 1, "T-Mobile"` or `0, 4, "AT&T"` |
| `AT+COPS=(#, #)` | Check the current network. Obtain two numbers from `AT+COPS=?`. Example: T-Mobile is `AT+COPS=(0,1)`. | `"T-Mobile"` or `"AT&T"` |
| `AT+CCID` | Check the SIM card ID / IMEI number. | `OK` |
| `AT+CREG?` | Check network registration status. Use `AT+CREG=?` for available flags. | `OK` |
| `AT+COPS=1,0,"Carrier Name"` | Manually connect to a specific network (also known as PLMN selection). On success returns `OK`; on failure returns `CME ERROR`, usually because the SIM does not support the carrier. | `OK` or `CME ERROR` |
| `AT+BANDS` | Manually select a cellular band. Use only when experiencing network congestion. Values vary per device. | `OK 0100004000 B12 045000000 B5` |

## Troubleshooting

Raspberry Pi 4 has intermittent issues recognizing which USB port to use for serial communication. Even when explicitly specifying `ttyUSB3` or `ttyS0`, the Pi may incorrectly assume there is a separate serial port. To mitigate this confusion, use a Bluetooth keyboard and mouse during setup.
Source: [Telnyx IoT SIM AT Commands](https://developers.telnyx.com/docs/iot-sim/at-commands)

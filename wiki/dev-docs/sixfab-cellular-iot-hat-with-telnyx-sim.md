---
title: Sixfab Cellular IoT HAT with Telnyx SIM
summary: Configure a Sixfab Cellular IoT HAT on a Raspberry Pi for LTE-M connectivity
  using a Telnyx SIM card, with step-by-step setup instructions and troubleshooting
  guidance.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/sixfab-cellular-iot-hat
updated_at: 2026-12-15T16:12:27Z
---

# Sixfab Cellular IoT HAT with Telnyx SIM

Configure a Sixfab Cellular IoT HAT on a Raspberry Pi for LTE-M connectivity using a Telnyx SIM card, with step-by-step setup instructions and troubleshooting guidance.

## Overview
The Sixfab Raspberry Pi Cellular IoT HAT enables LTE-M (Cat M1) data transmission via the Telnyx SIM without needing gateways. The Quectel BG96 module on the HAT supports LTE Cat M1/NB1/EGPRS with up to 375 Kbps downlink and uplink and worldwide coverage. It also supports GNSS and GPS for location-based applications.

## Prerequisites
1. A Telnyx Portal account with an active Telnyx SIM card and data plan — see [Telnyx IoT SIM Quick Start](telnyx-iot-sim-quick-start.md) for setup.
2. Raspberry Pi 3 Model B or Raspberry Pi 4.
3. Updated firmware and software on the Pi.
4. The Sixfab IoT HAT installed on the Pi's 40-pin connector with a USB connection to the Pi.

![Raspi_Sixfab_IoT_HAT](/assets/images/raspberry_pi_iot.png)

## Setup Instructions
1. Enable UART to communicate with the device via AT commands:
   - Run `sudo raspi-config`
   - Choose Interfacing Options (5) → P6 Serial
   - Select *No* to the prompt, then reboot
2. Clone the Sixfab repository:
   `git clone https://github.com/sixfab/Sixfab_RPi_CellularIoT_Library.git`
3. Install dependencies:
   ```bash
   cd Sixfab_RPi_CellularIoT_Library
   sudo python3 setup.py install
   ```
4. Activate the module and configure the APN:
   ```bash
   wget https://raw.githubusercontent.com/sixfab/Sixfab_PPP_Installer/master/ppp_install_standalone.sh
   sudo chmod +x ppp_install_standalone.sh
   sudo ./ppp_install_standalone.sh
   ```
5. During the installation prompts, select:
   - HAT: Cellular IoT HAT
   - Carrier APN: data00.telnyx
   - Username/password: n
   - Device communication PORT: ttyUSB3
   - Reconnect on boot: n (optional)

## Network Management
After reboot, manage the connection with:
- `sudo pon` to connect
- `sudo poff` to disconnect

> The Telnyx SIM supports all network types and operators. First network attach can take up to 30 minutes. Subsequent connections are faster as the network is prioritized.

## Troubleshooting
- Check `ifconfig` for the PPP0 interface. If missing, repeat step 3 of setup.
- If PPP0 exists but no data connection:
  1. Ping 8.8.8.8 (Google DNS)
  2. If unsuccessful, reboot and reset the interface:
     ```bash
     sudo reboot
     sudo ifconfig ppp0 down
     sudo ifconfig ppp0 up
     ```
  3. If that fails, rerun steps 3 and 4 with a blank APN, then reconfigure with `data00.telnyx`.
- Verify antenna connections (main & GPS) are properly seated.
- Confirm the antenna is compatible with your HAT model.
- Ensure sufficient power supply: Pi 3 needs at least 12W, Pi 4 needs at least 15W. The HAT itself uses 2–6W.
- Max theoretical speed is about 350 Kbps due to CATM1 limitations — this is normal.

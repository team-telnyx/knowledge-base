---
title: Mikrotik wAP LTE Kit with Telnyx SIM
summary: Guide to set up a Mikrotik wAP LTE Kit router using an active Telnyx SIM
  card, covering routerOS firmware update, LTE interface configuration with the Telnyx
  APN settings, and enabling roaming for network connectivity.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/mikrotik-wap-lte
updated_at: 2026-12-15T16:11:38Z
---

# Mikrotik wAP LTE Kit with Telnyx SIM

Guide to set up a Mikrotik wAP LTE Kit router using an active Telnyx SIM card, covering routerOS firmware update, LTE interface configuration with the Telnyx APN settings, and enabling roaming for network connectivity.

## Prerequisites

1. An active Telnyx SIM card
2. Mikrotik LTE Kit router
3. A computer
4. Latest routerOS firmware, obtainable from [Mikrotik Downloads](https://mikrotik.com/product/wap_lte_kit_us#fndtn-downloads)

## Firmware Update

> Note: Insert the SIM card into the router only when instructed in the final step.

- Update the routerOS firmware to the latest version before proceeding. As of the source material, version 6.48 was current.
- Remove the SIM card from the device.
- Connect your computer to the device via WiFi or Ethernet and log into the default gateway at `192.168.88.1`. The default credentials are:
    - Username: `admin`
    - Password: (blank)
- Once logged in, navigate to **Files → Browse** and upload the `.npk` firmware file.![Mikrotik RouterOS](/assets/images/capture.png)![Mikrotik Tutorial - Image 2](/assets/images/capture2.png)
- Reboot the device by clicking **System → Reboot**. The device automatically applies the firmware during the boot process.

## Router Configuration

### Configure the LTE APN

- Navigate to **Interfaces → LTE**.![Mikrotik Router Configuration](/assets/images/capture3.png)
- Click **LTE APNs → Add New** and enter the following settings:
    - Name: `Telnyx`
    - APN: `data00.telnyx`
    - IP Type: `IPv4`
    - Use Peer DNS: Check
    - Add Default Route: Check
    - Leave all other settings as default values.
- Click **Apply** then **OK**.

### Apply the APN and Enable Roaming

- Return to the LTE tab under Interfaces and click on the LTE module.
- Apply the APN created above using the dropdown menu and enable roaming by checking the **Allow Roaming** box.![Roaming options Mikrotik](/assets/images/capture6-1-.png)
- Click **Apply** then **OK**.

### Finalize Setup

- Insert the Telnyx SIM card. After roughly 45 seconds, the device attaches to the network.
- To verify connectivity, go to **Interfaces → LTE**, click the LTE module, and scroll down to the registration status. It will display "roaming".![Roaming Mikrotik](/assets/images/capture5.png)

---
title: Telnyx SIM Setup for Nordic nRF9160 DK
summary: Guide for connecting a Telnyx SIM to the Nordic nRF9160 development kit,
  covering firmware updates using nRF Connect and SIM card installation.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/nordic-semiconductor
updated_at: 2026-12-15T16:11:49Z
---

# Telnyx SIM Setup for Nordic nRF9160 DK

Guide for connecting a Telnyx SIM to the Nordic nRF9160 development kit, covering firmware updates using nRF Connect and SIM card installation.

## Updating the Firmware

1. Download the latest board and SIP modem firmware from the [Nordic nRF9160 DK download page](https://www.nordicsemi.com/Products/Development-hardware/nrf9160-dk/download).
2. Extract the board firmware zip (named `nrf9160dk_fw_0000-00-00_xxxxxxx.zip`). Do NOT extract the SIP modem firmware (`mfw_nrf9160_x.x.x.zip`).
3. Download and install the [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-desktop/download#infotabs) application.
4. Install the following modules in nRF Connect:
   - LTE Link Monitor
   - Programmer
   - Trace Collector
   ![Install the following modules on your nRF9160](/assets/images/nordic_image_2.png)
5. Ensure the device is in debug mode (switch on the front of the device).
   ![Ensure the nRF9160 device is in debug mode.](/assets/images/untitled_design__17_.jpg)
6. Connect the device to the computer via microUSB and power it on using the switch at the bottom left.
7. Open the Programmer application and select the device `PCA10090`.
8. Drag and drop the firmware file into the memory layout box, then select `Erase & write`. The left box shows patterns during the update and displays `Device is connected` when complete.
   ![The nRF9160 firmware update is complete](/assets/images/nordic_image_5.png)
9. Update the modem firmware: scroll the right toolbar to the bottom, select `Update modem` under Cellular Modem, choose the downloaded SIP modem firmware (`mfw_nrf9160_x.x.x.zip`), and click `Write`.
   ![Update nRF9160 modem firmware](/assets/images/nordic_image_7.png)
10. Power off the device and disconnect it from the computer.

## Connecting the Telnyx SIM

1. Insert the Telnyx SIM (nano-SIM) into the nRF9160, ensuring correct orientation as marked on the board.
   ![Insert the Telnyx SIM card into the nRF9160 device.](/assets/images/untitled_design__18_.jpg)
2. Connect the device to the computer and power it on.
3. Open nRF Connect and launch `LTE Link Monitor`.
4. In the `Select Device` dropdown, choose `PCA10090`. The monitor runs preselected AT commands automatically. Allow 10-15 seconds for network connection.
5. Verify connectivity in the information tab on the right side of the display.
   ![Verify connectivity of your nRF9160 device](/assets/images/nordic_image_8__1_.png)

That's it — the Telnyx SIM is now connected to the nRF9160 development kit.

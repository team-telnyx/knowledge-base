---
title: GL-MiFi 4G Smart Router Setup with Telnyx SIM
summary: Guide for pairing a GL-MiFi 4G Smart Router with a Telnyx SIM card, covering
  prerequisites and step-by-step configuration of cellular modem settings via the
  router's web interface.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/glmifi-router
updated_at: 2026-12-15T16:11:51Z
---

# GL-MiFi 4G Smart Router Setup with Telnyx SIM

Guide for pairing a GL-MiFi 4G Smart Router with a Telnyx SIM card, covering prerequisites and step-by-step configuration of cellular modem settings via the router's web interface.

## Prerequisites

- A Telnyx Portal account with an active SIM card and data plan. Refer to the IoT SIM Quickstart guide for initial account and SIM setup.
- A GL-MiFi 4G Smart Router device.
- A computer with a web browser.

## Step 1: Insert the SIM Card

Insert the Telnyx SIM card into the device. The gold contact chip should be facing up when properly seated.

![Insert the Telnyx SIM into your GL-MiFi device](/assets/images/capture.jpeg)

## Step 2: Power On and Connect

Power on the device and connect to it either via the Ethernet port or the default WiFi network. The default WiFi credentials are printed on a label at the bottom of the device.

## Step 3: Access the Router Gateway

Open a browser on your computer and navigate to `http://192.168.8.1`. Log in to the device. You may be prompted to set an administrative password on first access; if no prompt appears, the default password is `admin`.

## Step 4: Configure Cellular Settings

On the router dashboard, locate the **Cellular Modem Overview** section and click **manual setup**. Enter the following parameters exactly as shown, then click **Apply**:

- **Device:** `/dev/cdc-wdm0`
- **APN:** `data00.telnyx`

![Log into your GL-MiFi device](/assets/images/capture-1-.jpeg)

## Step 5: Verify Network Connection

After applying the settings, the device attaches to the Telnyx network. Confirm successful connectivity by viewing the router's front page. A connected device displays a **Disconnect** button along with the assigned IP address and current data usage statistics.

![Your GL-MiFi device will now connect to the Telnyx network](/assets/images/aab9a2d6-1f3c-4bd4-9fe9-1ee3fd3ff718.png)

## Step 6: Confirm Connectivity Status

Check the fourth icon in the overview diagram on the left side of the dashboard. A healthy connection is indicated by the status label `I TIM`.

![Check your connectivity to the Telnyx network on your GL-MiFi Router](/assets/images/347d34e3-0ea7-42e0-a711-64427d017658.png)

That's it! Your GL-MiFi 4G Smart Router is fully configured and operational with your Telnyx SIM card.

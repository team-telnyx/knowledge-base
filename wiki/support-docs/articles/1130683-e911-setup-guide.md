---
title: "E911 Setup Guide"
summary: "Set up standard E911 with a registered address, dynamic E911 with a location sent on each call, or both on the same number."
sources:
- url: "https://support.telnyx.com/en/articles/1130683-e911-setup-guide"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--1130683-e911-setup-guide.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--1130683-e911-setup-guide.md -->

# E911 Setup Guide

Set up standard E911 with a registered address, dynamic E911 with a location sent on each call, or both on the same number.




## Regular E911 vs. Dynamic E911

Choose based on where the caller will be when they dial 911.

| Option | When to use it | Where the emergency address comes from |
| --- | --- | --- |
| [Standard E911](#standard-e911) | A desk phone always calls from the same office. | You register the office address on the number in the Portal. Telnyx uses that address for emergency calls from the number. |
| [Dynamic E911 (PIDF-LO)](#enable-dynamic-emergency-calling-with-pidf-lo) | The same outbound number serves callers at different sites, or a caller moves between locations. | Your phone system sends the caller’s current address or GPS coordinates in the SIP INVITE and includes a `Geolocation` header. |

You can enable both services on the same number. See [what happens if the address is missing](#what-happens-if-the-address-is-missing) for when Telnyx uses the registered address.

## Before you begin

Make sure you have:

* A Telnyx phone number in your account.
* For standard E911, the fixed emergency service address for that number. For PIDF-LO, a phone system that can send the caller’s current address.
* Any suite, unit, floor, or room information that helps emergency responders locate the caller.
* Permission to accept the monthly emergency services charge shown in the Portal.

Do not use 911 to test emergency service. Use 933 after E911 is enabled and the number is ready.

## Standard E911

### Enable E911 for a Telnyx phone number

1. Sign in to the Telnyx Mission Control Portal.
2. Go to **Phone Numbers** and select the phone number you want to configure.
3. Open **Emergency Service**.

   * In some Portal views, this may appear as an ambulance icon on the number.
4. Select **Enable Emergency Service** to use a registered address.
5. Select an existing emergency address, or choose **New Address** to add one.
6. Enter the emergency service address carefully.

   * Include suite, unit, floor, room, or other location details when applicable.
   * If the Portal suggests or normalises the address, review the suggested version and use it if it is correct.
   * If the address is rejected or cannot be saved, contact [support@telnyx.com](mailto:support@telnyx.com) and include the phone number, address, and a screenshot or exact error message.
7. Click **Save Changes**.
8. Review the monthly charge confirmation.
9. Click **Accept** to enable emergency services for the number.

After the change is saved, confirm that the Portal shows the number as ready or active for emergency service before relying on it for emergency calls.

If the Portal shows a pending, failed, or error state, wait and refresh the number settings. If the status does not become ready/active, or if you are not sure whether the number is ready, contact [support@telnyx.com](mailto:support@telnyx.com) before testing or relying on emergency calling.

### Assign an emergency address in bulk or by API

If several numbers share one location, you can assign their registered address together in the Portal. Follow the [bulk emergency settings guide](https://support.telnyx.com/en/articles/2819213-bulk-edit-numbers-emergency-services).

If you manage numbers through the API, use the [enable emergency calling endpoint](https://developers.telnyx.com/api-reference/phone-number-configurations/enable-emergency-for-a-phone-number) to assign the registered address to each number. Confirm that emergency service is active before testing.

### Test with 933

To verify standard E911, wait until the registered address is active. Call **933** from the configured number with no `Geolocation` header, PIDF-LO attachment, or GPS coordinates. Confirm that the announcement reads back the registered address and reports active routing.

When testing, make sure the outbound call presents the Telnyx phone number that has E911 enabled.

Advanced SIP note: if you manage SIP identity headers, ensure the caller ID, From, P-Asserted-Identity, or any presented calling identity resolves to the E911-enabled Telnyx number.

---

## Enable dynamic emergency calling with PIDF-LO

If you use [Microsoft Teams](https://support.telnyx.com/en/articles/9718403-microsoft-teams-emergency-call-routing), check how your numbers connect to Telnyx before you start.

* **Operator Connect** — Telnyx enables PIDF-LO automatically when you assign an eligible number. Skip the Portal steps below. You still need to configure emergency locations in Teams.
* **Direct Routing** — Configure emergency routing in Teams and enable PIDF-LO on your session border controller (SBC). Then follow the steps below for each eligible number Teams presents as the emergency caller ID.

For dynamic E911, your phone system must include the `Geolocation` header in each emergency SIP INVITE and supply the caller’s current address or GPS coordinates. When it sends a PIDF-LO MIME attachment, the header must reference its `Content-ID`. [See the example SIP INVITE below](#example-sip-invite-with-a-pidf-lo-mime-attachment).

1. In **Phone Numbers**, select the US or Canadian number your phone system presents as the caller ID. Open **Emergency Service**.
2. Under **Dynamic emergency calling**, select **Enable dynamic emergency calling with PIDF-LO**. You can leave **Enable Emergency Service** selected if you also want to use the number’s registered address.

   ![Selected PIDF-LO checkbox and Portal warning explaining when Telnyx uses the registered address or routes the call to the national emergency call center.](_images/pidflo-mime-setting.png)

3. Click **Save Changes**. Accept the emergency-calling terms if prompted. If the monthly charge changes, review the **Confirm costs change** dialog and click **Accept** to save, or **Back** to return to the form. Standard E911 and PIDF-LO share one monthly emergency-service charge per number. The Portal shows the amount for your number.

   ![Example cost confirmation for a Canadian number showing one E911 charge and the Back and Accept buttons.](_images/pidflo-mime-confirm-cost.png)

4. Reopen **Emergency Service** and check that the option is selected. If Save fails, review the error. A pending number purchase or port must complete before you can enable the feature. If the option is missing on an active emergency-capable number, contact [Telnyx Support](mailto:support@telnyx.com) with the number and SIP connection ID.

### Verify the address and routing with 933

If you use Teams Direct Routing, confirm that your emergency call routing policy and voice route send **933** to Telnyx.

From the same device and SIP connection you will use for emergency calls, dial **933** using the enabled number as caller ID. Send the actual test location in the PIDF-LO attachment. Listen for the expected callback number, the correct address **and** confirmation that emergency routing is active.

If the callback number or address is wrong, the call goes unanswered, or the announcement says the device is unregistered or routing is inactive, contact Support with the number, connection ID, test time and result before relying on the service.

### What happens if the address is missing?

If only dynamic emergency calling is enabled and the `Geolocation` header is missing or does not identify a usable location, the call goes to the national emergency call center.

If standard emergency service is also active and the `Geolocation` header is missing, Telnyx uses the number’s registered address.

An unregistered emergency call may incur a separate charge.

### Turn off PIDF-LO

Clear **Enable dynamic emergency calling with PIDF-LO** and click **Save Changes**. Accept any displayed cost change. If standard emergency service stays active, the number keeps its registered address and its emergency-service monthly charge. Turning off the last active emergency service stops that recurring charge.

### Example SIP INVITE with a PIDF-LO MIME attachment

This example calls **933** from an example number. The first MIME part carries the audio offer (SDP). The second carries the caller’s street address and coordinates as PIDF-LO XML. The SIP header `Geolocation: <cid:location@example.com>` points to that second part through its matching `Content-ID: <location@example.com>`.

For your test, use your enabled Telnyx number, the caller’s actual location, and a current timestamp. Let your SIP stack generate the call identifiers, network addresses, and `Content-Length` for the message it sends.

```text
INVITE sip:933@sip.telnyx.com SIP/2.0
Via: SIP/2.0/UDP 192.0.2.10:5060;branch=z9hG4bK-933-example
Max-Forwards: 70
From: <sip:+13125550100@example.com>;tag=example933
To: <sip:933@sip.telnyx.com>
Call-ID: test933@example.com
CSeq: 1 INVITE
Contact: <sip:+13125550100@192.0.2.10:5060>
Geolocation: <cid:location@example.com>
Content-Type: multipart/mixed; boundary=boundary1
Content-Length: 1530

--boundary1
Content-Type: application/sdp

v=0
o=- 12345 12345 IN IP4 192.0.2.10
s=Emergency test
c=IN IP4 192.0.2.10
t=0 0
m=audio 49170 RTP/AVP 0
a=rtpmap:0 PCMU/8000

--boundary1
Content-Type: application/pidf+xml
Content-ID: <location@example.com>

<?xml version="1.0" encoding="utf-8"?>
<presence xmlns:xsd="http://www.w3.org/2001/XMLSchema"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          entity="sip:+13125550100@example.com"
          xmlns="urn:ietf:params:xml:ns:pidf">
  <tuple id="tuple0">
    <status>
      <geopriv xmlns="urn:ietf:params:xml:ns:pidf:geopriv10">
        <location-info>
          <Point srsName="urn:ogc:def:crs:EPSG::4326" xmlns="http://www.opengis.net/gml">
            <pos>41.881000 -87.674000</pos>
          </Point>
          <civicAddress xmlns="urn:ietf:params:xml:ns:pidf:geopriv10:civicAddr">
            <country>US</country>
            <A1>IL</A1>
            <A3>CHICAGO</A3>
            <PRD>W</PRD>
            <RD>MADISON</RD>
            <STS>ST</STS>
            <HNO>1901</HNO>
            <NAM>Acme Corp</NAM>
            <PC>60612</PC>
          </civicAddress>
        </location-info>
        <usage-rules>
          <retransmission-allowed xmlns="urn:ietf:params:xml:ns:pidf:geopriv10:basicPolicy">true</retransmission-allowed>
        </usage-rules>
        <method>LIS</method>
      </geopriv>
    </status>
    <timestamp>2026-10-13T10:30:00Z</timestamp>
  </tuple>
</presence>

--boundary1--
```

For supported location fields and coordinate formats, see the [Dynamic E911 developer guide](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911#pidf-lo-requirements).

## Enable emergency call notifications

Telnyx recommends setting up emergency call notifications, so your team can be alerted if a number places an emergency call.

1. In the Mission Control Portal, go to the account notification settings.
2. Create or select the notification channel your team monitors, such as email or webhook, depending on the options available in your account.
3. Enable the emergency call or E911-related notification event for that channel.
4. Save your changes.
5. Confirm separately that your notification channel works as expected.

Notification setup is separate from E911 routing. A successful notification setup does not replace the 933 test call, and a successful 933 test does not confirm that your notification channel is working.

## If activation gets complicated

Contact [support@telnyx.com](mailto:support@telnyx.com) if:

* The Portal rejects the emergency address.
* The number remains pending or does not show as ready/active.
* The 933 readback is incorrect.
* The call does not present the E911-enabled Telnyx number.
* You are configuring Dynamic E911, MLTS, WebRTC, mobile, IoT, or another advanced emergency-calling workflow.

Include the Telnyx phone number, the emergency service address, the approximate time of the test or attempted setup, and any screenshot or exact error message from the Portal.

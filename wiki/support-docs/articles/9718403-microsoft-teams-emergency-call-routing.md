---
title: "Microsoft Teams Emergency Call Routing"
summary: "Microsoft Teams can send the caller’s current location with an emergency call using PIDF-LO. How you enable it depends on how you connect Teams to Telnyx."
sources:
- url: "https://support.telnyx.com/en/articles/9718403-microsoft-teams-emergency-call-routing"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--9718403-microsoft-teams-emergency-call-routing.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--9718403-microsoft-teams-emergency-call-routing.md -->

# Microsoft Teams Emergency Call Routing

Microsoft Teams can send the caller’s current location with an emergency call using PIDF-LO. How you enable it depends on how you connect Teams to Telnyx.

* **[Operator Connect](#operator-connect)** — Telnyx enables PIDF-LO automatically when you assign eligible numbers.
* **[Direct Routing](#direct-routing)** — Configure your Teams session border controller (SBC) and enable PIDF-LO in the Telnyx Mission Control Portal for each eligible number you use for emergency calls.

Emergency routing depends on your country, calling service, and available location information. A call may first reach an emergency call center that confirms the caller's location before transferring it to the appropriate local emergency answering point (PSAP). See Microsoft's country-specific guidance for [Operator Connect](https://learn.microsoft.com/en-us/microsoftteams/considerations-operator-connect) and [Direct Routing](https://learn.microsoft.com/en-us/microsoftteams/considerations-direct-routing).

## Before you start

- Identify whether your users have **Operator Connect** or **Direct Routing** numbers.
- Confirm emergency calling and dynamic location support for your country and Telnyx service before deployment.
- Keep each user's emergency address and callback number up to date.
- Use a [supported Teams client](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#supported-clients). Dynamic emergency calling is not supported in the Teams web client.

## Configure emergency locations in Teams

Your Teams administrator must configure the emergency locations and network information Teams uses to identify a caller's location.

1. [Add and validate your emergency addresses](https://learn.microsoft.com/en-us/microsoftteams/add-change-remove-emergency-location-organization) in the Teams admin center.
2. In the Teams admin center, go to **Locations > Network topology > Trusted IPs** and add the public IP addresses or ranges your corporate network uses to reach the internet. Teams uses these addresses to recognize that a client is on the corporate network for IP-based location and policy lookups. See [Add a trusted IP address](https://learn.microsoft.com/en-us/microsoftteams/manage-your-network-topology#add-a-trusted-ip-address).
3. Associate the relevant subnets, wireless access points, switches, or ports with emergency locations in Microsoft's **Location Information Service (LIS)**.
4. If you need dynamic security-desk notifications, configure network sites in addition to trusted IPs. For **Direct Routing**, also configure network sites if Teams needs to enable emergency calling based on the user's site. An **emergency calling policy** controls security-desk notifications. A Direct Routing **emergency call routing policy** controls emergency numbers and routes. See [Microsoft's network settings guidance](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#configure-network-settings).

Assigning a network site or policy alone does not confirm that Teams has obtained an emergency location. Verify the location from the client and during testing.

See Microsoft's [dynamic emergency calling setup guide](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling) for the configuration steps and client requirements.

## Operator Connect

Telnyx automatically enables PIDF-LO when you assign an eligible number through Operator Connect. You don’t need to enable it separately in the Mission Control Portal.

You still need to [configure emergency locations in Teams](#configure-emergency-locations-in-teams). Follow the [Operator Connect guide](https://support.telnyx.com/en/articles/7260976-operator-connect-guide-microsoft-teams) to assign numbers and provide any required emergency addresses.

See Microsoft's [Operator Connect emergency calling guidance](https://learn.microsoft.com/en-us/microsoftteams/considerations-operator-connect) for country-specific routing behavior.

## Direct Routing

### Configure emergency routing in Teams

After you configure emergency locations, complete these steps in the Teams admin center.

1. Configure and assign an **emergency call routing policy** with the appropriate emergency numbers and PSTN usage records.
2. Ensure the corresponding voice routes send those calls to the intended emergency service. Teams sends emergency dial strings such as `911` without a leading `+`; the route must match that format.
3. Follow Microsoft's [PIDF/LO configuration instructions](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#change-pidflo-in-teams-admin-center) to enable **SBC supports PIDF/LO for emergency calls** on the appropriate Session Border Controller (SBC) under **Voice > Direct Routing**. This allows Teams to include location information in outgoing emergency calls.

See Microsoft's [Direct Routing emergency calling guidance](https://learn.microsoft.com/en-us/microsoftteams/considerations-direct-routing) and [emergency call routing policy instructions](https://learn.microsoft.com/en-us/microsoftteams/manage-emergency-call-routing-policies).

### Enable PIDF-LO in the Telnyx Portal

For dynamic emergency calling with Direct Routing, repeat these steps for each eligible US or Canadian number that Teams presents to Telnyx as the emergency caller ID.

1. In the Mission Control Portal, open **Phone Numbers** and select the number.
2. Open **Emergency Service**.
3. Under **Dynamic emergency calling**, select **Enable dynamic emergency calling with PIDF-LO**.
4. Click **Save Changes**. Review and accept any emergency calling terms or charges if prompted.
5. Reopen **Emergency Service** and confirm the option is selected.

See the [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide#enable-dynamic-emergency-calling-with-pidf-lo) for screenshots and billing details. Then [test your configuration](#test-before-deployment) from the Teams client.

## Location information in the SIP INVITE

Microsoft Teams includes emergency address details in a MIME part of the SIP INVITE. Telnyx processes this information to determine the appropriate emergency answering point in countries that support Dynamic Location Routing.

**PIDF-LO** (Presence Information Data Format Location Object) is the standard format used to carry this location information. The supported PIDF-LO location methods are `LIS` and `ASSIST`.

### Example: PIDF-LO data in the MIME part

The following example shows the location data included in a Microsoft Teams emergency call's SIP INVITE MIME part:

```xml
<?xml version="1.0" encoding="utf-8"?>
<presence xmlns:xsd="http://www.w3.org/2001/XMLSchema"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          entity="-"
          xmlns="urn:ietf:params:xml:ns:pidf">

  <tuple id="tuple0">
    <status>
      <geopriv xmlns="urn:ietf:params:xml:ns:pidf:geopriv10">

        <location-info>
          <Point srsName="urn:ogc:def:crs:EPSG::4326" xmlns="http://www.opengis.net/gml">
            <pos>33.38075 -111.75344</pos>
          </Point>
          <civicAddress xmlns="urn:ietf:params:xml:ns:pidf:geopriv10:civicAddr">
            <country>US</country>
            <A1>AZ</A1>
            <A3>Mesa</A3>
            <PRD/>
            <RD>South Val Vista Drive</RD>
            <STS/>
            <POD/>
            <HNO>1939</HNO>
            <HNS/>
            <LOC/>
            <NAM>Default Directory</NAM>
            <PC>85204</PC>
            <ELIN/>
          </civicAddress>
        </location-info>

        <usage-rules>
          <retransmission-allowed xmlns="urn:ietf:params:xml:ns:pidf:geopriv10:basicPolicy">
            true
          </retransmission-allowed>
        </usage-rules>

        <method>ASSIST</method>

        <confidence pdf="normal" xmlns="urn:ietf:params:xml:ns:geopriv:conf">
          low
        </confidence>

      </geopriv>
    </status>
  </tuple>

</presence>
```

## Test before deployment

In the US and Canada, use **933** to test emergency calling from the Teams client. With **Direct Routing**, first confirm that your emergency call routing policy and voice route send 933 to Telnyx.

Listen for the expected callback number, the caller’s current address, and confirmation that emergency routing is active. If the announcement reports an unregistered device or inactive routing, contact Telnyx Support even if the address is correct.

Use the same client, number, network, and configuration your users will use. Repeat testing for each location and relevant client type, and after changes to your network or emergency configuration. If the location is incorrect or unavailable, correct the configuration and test again before relying on dynamic emergency calling.

A successful test does not dispatch emergency services or verify every aspect of a live emergency response. Do not dial a live emergency number for routine testing; arrange any live test in advance.

See [How do I test E911 service?](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service) and Microsoft's [emergency testing guidance](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#test-emergency-calling).

## Troubleshooting

If a test fails or reports the wrong location, provide Telnyx Support with:

- The phone number and whether you use Operator Connect or Direct Routing.
- The country, Teams client type, dialed number, and test time with time zone.
- The expected location and the announcement or error you received.
- Any recent changes to addresses, network mappings, or emergency policies.

---
title: "Microsoft Teams Emergency Call Routing"
summary: "Microsoft Teams can include the caller's emergency location when placing an emergency call through Telnyx. This guide explains what to configure and test for Operator Connect and Direct Routing."
sources:
- url: "https://support.telnyx.com/en/articles/9718403-microsoft-teams-emergency-call-routing"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--9718403-microsoft-teams-emergency-call-routing.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--9718403-microsoft-teams-emergency-call-routing.md -->

# Microsoft Teams Emergency Call Routing

Microsoft Teams can include the caller's emergency location when placing an emergency call through Telnyx. This guide explains what to configure and test for Operator Connect and Direct Routing.

Emergency routing depends on your country, calling service, and available location information. A call may first reach an emergency call center that confirms the caller's location before transferring it to the appropriate local emergency answering point (PSAP).

## Before you start

- Identify whether your users have **Operator Connect** or **Direct Routing** numbers.
- Confirm emergency calling and dynamic location support for your country and Telnyx service before deployment.
- Keep each user's emergency address and callback number up to date.
- Use a [supported Teams client](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#supported-clients). Dynamic emergency calling is not supported in the Teams web client.

## Configure emergency locations in Teams

Your Teams administrator must configure the emergency locations and network information Teams uses to identify a caller's location.

1. Add and validate your emergency addresses in the Teams admin center. Include the building, floor, room, or other location details needed to find the caller.
2. Associate the relevant subnets, wireless access points, switches, or ports with emergency locations in Microsoft's **Location Information Service (LIS)**.
3. Configure the network settings and emergency policies required for your deployment. An emergency calling policy controls security-desk notifications; a Direct Routing emergency call routing policy controls emergency numbers and routes.

Assigning a network site or policy alone does not confirm that Teams has obtained an emergency location. Verify the location from the client and during testing.

See Microsoft's [dynamic emergency calling setup guide](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling) for the configuration steps and client requirements.

## Operator Connect

Teams sends emergency calls to the Operator Connect carrier associated with the user's number. Emergency address management depends on the capabilities assigned to that number.

For Telnyx number setup and emergency address assignment, follow the [Operator Connect guide](https://support.telnyx.com/en/articles/7260976-operator-connect-guide-microsoft-teams). Configure your Teams locations and notification policies as described above.

See Microsoft's [Operator Connect emergency calling guidance](https://learn.microsoft.com/en-us/microsoftteams/considerations-operator-connect) for country-specific routing behavior.

## Direct Routing

In addition to configuring locations, your Teams administrator must:

1. Configure and assign an **emergency call routing policy** with the appropriate emergency numbers and PSTN usage records.
2. Ensure the corresponding voice routes send those calls to the intended emergency service. Teams sends emergency dial strings such as `911` without a leading `+`; the route must match that format.
3. Enable **SBC supports PIDF/LO for emergency calls** on the appropriate Session Border Controller (SBC) in the Teams admin center under **Voice > Direct Routing**. This allows Teams to include location information in outgoing emergency calls.

PIDF-LO is the standard format used to carry location information with the call. Administrators do not need to create or edit an XML payload for each call.

See Microsoft's [Direct Routing emergency calling guidance](https://learn.microsoft.com/en-us/microsoftteams/considerations-direct-routing) and [emergency call routing policy instructions](https://learn.microsoft.com/en-us/microsoftteams/manage-emergency-call-routing-policies).

## Test before deployment

For **Operator Connect in the US and Canada**, dial `933` from the Teams client. Check the announced callback number, emergency address, and any routing information.

For **Direct Routing**, confirm the available test service and required route with Telnyx Support. If using `933`, ensure Teams routes the test call to that service.

Use the same client, number, network, and configuration your users will use. Repeat testing for each location and relevant client type, and after changes to your network or emergency configuration. If the location is incorrect or unavailable, correct the configuration and test again before relying on dynamic emergency calling.

A successful test does not dispatch emergency services or verify every aspect of a live emergency response. Do not dial a live emergency number for routine testing; arrange any live test in advance.

See [How do I test E911 service?](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service) and Microsoft's [emergency testing guidance](https://learn.microsoft.com/en-us/microsoftteams/configure-dynamic-emergency-calling#test-emergency-calling).

## Troubleshooting

If a test fails or reports the wrong location, provide Telnyx Support with:

- The phone number and whether you use Operator Connect or Direct Routing.
- The country, Teams client type, dialed number, and test time with time zone.
- The expected location and the announcement or error you received.
- Any recent changes to addresses, network mappings, or emergency policies.

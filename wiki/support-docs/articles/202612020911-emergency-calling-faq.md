---
title: "Emergency Calling with Telnyx — Frequently Asked Questions"
summary: "This guide covers emergency calling from SIP phones and WebRTC clients, including caller ID, outbound parking, location, notifications, and testing."
sources:
- url: "https://support.telnyx.com/en/articles/202612020911-emergency-calling-faq"
updated_at: 2026-12-01T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612020911-emergency-calling-faq.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612020911-emergency-calling-faq.md -->

# Emergency Calling with Telnyx — Frequently Asked Questions

This guide covers emergency calling from SIP phones and WebRTC clients, including caller ID, outbound parking, location, notifications, and testing.

## Calling emergency services

### Can I call emergency services from a SIP phone or WebRTC client?

Yes. SIP phones and WebRTC clients can dial supported emergency numbers directly, including US `911`.

Use the phone number registered for emergency calling as your caller ID. For WebRTC, set this number in `callerNumber` using `+E.164` format.

### How does my caller ID affect emergency calling?

The country of your caller ID (CLI) determines whether the number you dial is a supported emergency number for that country.

For example, dialing Spain's emergency number `112` with a US caller ID, or dialing `911` with a UK caller ID, does not qualify as an emergency call for that caller ID's country. The call may fail.

Use a caller ID from the country whose emergency service you need and dial that country's supported emergency number. [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers)

### Does the connection's Localization Country setting affect emergency calling?

Telnyx uses your caller ID to determine the emergency calling country. The Localization Country setting applies to ordinary local dialing. [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services)

### What number format should I use?

Dial the emergency number directly, such as `911` or `112`, without adding `+` or a country code.

Present your caller ID separately in `+E.164` format, such as `+12125550100`. [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services)

### Can I place an emergency call using the Voice API Dial command?

Emergency calls cannot be placed using the Voice API Dial command. Attempts return `D37`.

Dial the emergency number directly from your SIP phone or WebRTC client. [Dial API reference](https://developers.telnyx.com/api-reference/call-commands/dial) · [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes)

### What does error D59 mean?

`D59` means the short or special number is not supported from the originating number. This can happen when the destination is unsupported or no supported provider is available for the call.

For example, calling US `911` with a French caller ID (`+33`) may return `D59`. Use a caller ID from the country whose emergency service you need and dial a supported emergency number for that country. [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes)

## Outbound parking and restrictions

### Are emergency calls parked when Park Outbound Calls is enabled?

Calls recognized as emergencies bypass Park Outbound Calls and proceed without waiting for your application to send a command. This applies to SIP phones and WebRTC clients, even if the application's webhook is unavailable.

Use the correct caller ID for the country whose emergency service you need. [SIP Connection Settings](https://support.telnyx.com/en/articles/4351104-sip-connection-settings)

### Does my application need to dial a second leg or bridge the emergency call?

Telnyx handles a supported emergency call dialed directly from the phone or WebRTC client. Your application does not need to dial a second leg or issue a bridge command.

### Can outbound voice profile restrictions block an emergency call?

Calls recognized as supported emergencies are exempt from these restrictions. This includes supported emergency-test calls to `933` in the US and Canada.

| Setting | Emergency calling behavior |
| --- | --- |
| Allowed destinations — `whitelisted_destinations` | The destination allowlist does not block the emergency call. |
| Maximum destination rate — `max_destination_rate` | The maximum destination rate check is skipped. No per-minute rate is compared against the cap, so the cap does not cause a `D24` rejection. |
| Daily spend limit — `daily_spend_limit_enabled` | The emergency call can still be placed after the daily spend limit has been exceeded. |

These exemptions apply when the call is recognized as an emergency for your caller ID's country.

### What about account balance, concurrent-call limits, or calls-per-second limits?

These are separate account settings. Ask Support to confirm their emergency-calling behavior for your account before relying on them in a deployment.

### What happens to non-emergency special numbers such as 711?

Non-emergency special numbers, such as US `711`, remain parked when Park Outbound Calls is enabled. Your application handles them using its usual commands. [SIP Connection Settings](https://support.telnyx.com/en/articles/4351104-sip-connection-settings)

## Caller ID and emergency location

### What should I check if I use Caller ID Override?

Configure your phone or WebRTC client to send the phone number registered for emergency calling. Check your connection's Caller ID Override settings to ensure they use the intended emergency callback number.

Test using the same caller ID and connection your users will use. [Inbound & Outbound Settings](https://support.telnyx.com/en/articles/4404448-sip-connection-inbound-outbound-settings)

### Should I use a fixed emergency address or Dynamic E911?

Use regular per-number E911 when a phone number serves one fixed emergency location. You assign the address to that number in the Portal.

For callers who move between locations, or devices at different addresses sharing a callback number, review Dynamic E911. Availability and setup depend on the country and calling platform. [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide)

### Can different phones at the same property use different emergency locations?

For properties such as hotels or campuses, identify the location needed for each phone, including applicable building, floor, room, or unit information.

A fixed-address deployment can use separate emergency-enabled numbers for distinct locations. Dynamic E911 offers supported methods of supplying location for each call. Confirm the appropriate setup before deployment. [Dynamic E911](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911)

### Which number will emergency services call back?

For regular per-number E911, use the emergency-enabled number as the calling identity and make sure incoming calls to that number reach someone who can assist.

For Dynamic E911, verify the configured callback number. For WebRTC applications, configure incoming calls to reach the intended user or staff member. [WebRTC emergency calling guidance](https://team-telnyx.github.io/webrtc/classes/TelnyxRTC.html)

### How does Telnyx provide my location to emergency services?

For regular per-number emergency calling, Telnyx uses the emergency address registered to the number you present as caller ID.

Register the phone's physical service address and keep it up to date. For a supported Dynamic E911 setup, supply the caller's location using the method configured for your service.

## Testing and readiness

### How do I test emergency calling?

In the US and Canada, dial `933` using the number registered for emergency calling. Listen to the announcement and confirm that it reads the expected address.

With Park Outbound Calls enabled, the test should connect without your application sending commands.

Use `933` for routine testing. Live emergency tests require advance coordination. [How do I test E911 service?](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

### Does a successful address readback verify everything?

A successful `933` readback confirms the location associated with the test call. Also check that emergency provisioning is active, review any registration or routing warnings in the announcement, and verify your callback configuration.

If the service reports an unknown or unregistered device, or inactive emergency routing, contact Support before relying on the setup. [E911 testing guidance](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

### What if my address or endpoint is pending or rejected?

Check its current status before using it. Dynamic emergency resources can require provisioning after creation.

If provisioning remains pending, fails, or a call returns an error despite an active resource, provide Support with the resource IDs, connection ID, error message, and test time. [Dynamic E911](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911)

## Notifications, records, and charges

### Can I receive an alert when someone calls emergency services?

Use the **Emergency Number Dialed** notification for the configured phone number.

If the event is unavailable in your account, contact Support. Confirm the available delivery methods, recipients, timing, and included information for your setup. Test notification delivery separately from the emergency-address readback.

### Do emergency calls generate application webhooks and call records?

Use call detail records to review completed emergency calls.

If your application relies on `call.initiated`, answered, or hangup webhooks for emergency calls, ask Support to confirm those events for your connection. The dedicated emergency notification is configured separately from standard call webhooks.

### How is emergency service charged?

Review the emergency-service charge shown when enabling each phone number. For Dynamic E911, confirm the applicable address, endpoint, and calling charges before activation.

When multiple phones share a number, ensure their caller ID, emergency location, and callback configuration match the intended setup. [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide)

### When can an unregistered emergency-call charge apply?

In the US, calls made without the required emergency registration can incur a $100 unregistered-call charge.

Before testing, enable emergency service, register the address, and ensure the phone or client presents the correct emergency-enabled caller ID. Use `933` for routine address testing. [E911 testing guidance](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

## Managing emergency addresses

### How do I retrieve a number's emergency address through the API?

1. Call `GET /v2/phone_numbers/{id}` using the phone number's resource ID.
2. Read `emergency_address_id`, `emergency_enabled`, and `emergency_status`.
3. Call `GET /v2/addresses/{emergency_address_id}` to retrieve the address details.

[Retrieve a phone number](https://developers.telnyx.com/api-reference/phone-number-configurations/retrieve-a-phone-number) · [Retrieve an address](https://developers.telnyx.com/api-reference/addresses/retrieve-an-address)

### What should I do if address validation or Terms of Service acceptance fails?

Check the exact error message and any country-specific information requested.

If the Portal or API prevents you from completing the action, contact Support with the phone number, address or resource ID, request ID, and error message.

### What information should I provide when reporting a problem?

Include the phone number and caller ID used, country and dialed number, connection ID, device or SDK, test time with time zone, SIP Call-ID if available, and the error or announcement you received. Describe the address you expected and any recent configuration changes.

## Related articles

- [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers)
- [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide)
- [Register E911 addresses](https://support.telnyx.com/en/articles/1130647-register-e911-addresses)
- [Dynamic E911 developer documentation](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911)
- [Emergency Services and IPND in Australia](https://support.telnyx.com/en/articles/9039036-emergency-services-and-ipnd-in-australia)

---
title: "Emergency Calling with Telnyx — Frequently Asked Questions"
summary: "Setting up a phone for emergency calls? Start with two questions."
sources:
- url: "https://support.telnyx.com/en/articles/202612020911-emergency-calling-faq"
updated_at: 2026-12-18T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612020911-emergency-calling-faq.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612020911-emergency-calling-faq.md -->

# Emergency Calling with Telnyx — Frequently Asked Questions

Setting up a phone for emergency calls? Start with two questions.

- **Where should responders go?**
- **Which number should they call back?**

For a phone at a fixed location, enable emergency calling on its Telnyx number, register the phone’s physical address, and use that number as caller ID.

In the US and Canada, you can check your setup by dialing `933`. [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide)

## Choose a location and callback number

### Which address will emergency services use?

For a desk phone that stays in one place, assign its physical address to its number in the Portal. With fixed-address E911, Telnyx uses the address registered to the number the phone presents as caller ID.

If people move between sites, or phones at different addresses share one callback number, consider Dynamic E911. For example, two buildings on a campus can use separate numbers with fixed addresses, or a supported Dynamic E911 setup can supply each caller’s location.

If you register locations and endpoints through the Dynamic E911 API, do it in advance and confirm they are active. An update started when someone dials may finish after the call connects. [Dynamic E911 guide](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911)

### Will the emergency operator see my suite, unit, or floor?

Include the building, floor, suite, unit, or room responders need to find you when you register the address.

In the US and Canada, dial `933` to hear the address associated with the call. The details displayed to the operator can vary by emergency answering point. Be ready to give your exact location.

### Can I use a number assigned to another SIP connection?

Yes. A SIP phone can present an E911-enabled number assigned to another SIP connection on the same Telnyx account. With fixed-address E911, the registered address follows the number used as the emergency caller ID.

If you manage several customers on one account, assigning each customer a separate SIP connection does not by itself restrict which numbers they can present as caller ID.

### Can phones on one connection share an emergency callback number?

Yes. Phones can share a callback number even if each device signs in with different SIP credentials. With fixed-address E911, every device using that number shares the same registered address. If devices are at different locations, consider Dynamic E911.

For Dynamic E911, check the callback number configured on the endpoint. In either setup, callbacks follow the number’s inbound routing, including any Call Control application assigned to answer it.

Make an ordinary inbound call to the shared number. It should ring someone who can help emergency services reach the caller.

### Can I use a different caller ID for emergency calls?

Yes. For example, an employee can use the company’s main number for everyday calls and their own E911-enabled number for emergency calls.

The **Emergency Only** override applies to every credential on the SIP connection. If each employee needs a different override, give each employee a separate connection.

1. Enable emergency calling on the employee’s number and register their physical address.
2. In Mission Control, open the employee’s SIP connection and go to the outbound settings.
3. Set **Caller ID Override** to **Emergency Only** and enter the employee’s E911-enabled number.
4. Keep sending a valid caller ID from the phone. For regular calls, use the company’s main number.
5. In the US or Canada, dial `933` from the employee’s phone and check that you hear their callback number and address.

Telnyx applies the override when it recognizes an emergency call. [SIP connection inbound and outbound settings](https://support.telnyx.com/en/articles/4404448-sip-connection-inbound-outbound-settings)

---

## Dial an emergency number

### What do I dial from a SIP phone or WebRTC client?

Dial the local emergency number directly, such as `911` in the US. Leave off the plus sign and country code.

Your **caller ID** is the full emergency-enabled phone number, including the plus sign and country code, such as `+12125550100`. In a WebRTC client, set that number in `callerNumber`. [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services)

### Why does the country of my caller ID matter?

Use a caller ID from the country whose emergency service you need.

For example, dialing Spain’s `112` with a US caller ID, or dialing US `911` with a UK caller ID, can fail because Telnyx does not recognize that combination as an emergency call.

The connection’s **Localization Country** setting applies to ordinary local dialing. [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers)

### Does my application need to connect the call?

Dial directly from the phone or WebRTC client. Telnyx routes a recognized emergency call even when **Park Outbound Calls** is on and your webhook is unavailable. Your application does not need to release the call, dial a second leg, or bridge it. [SIP Connection Settings](https://support.telnyx.com/en/articles/4351104-sip-connection-settings)

If you receive **D37** when using the Voice API **Dial** command, place the emergency call directly from the device. That command does not support emergency calls.

If you receive **D59**, check whether the short number is supported for your caller ID’s country. For example, a French caller ID (`+33`) dialing US `911` may receive D59. It can also mean no supported provider is available for that destination. [Dial API reference](https://developers.telnyx.com/api-reference/call-commands/dial) · [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes)

### Can my outbound voice profile block 911?

A recognized emergency call bypasses the following three profile settings. These exemptions also apply to supported `933` test calls in the US and Canada.

| If your profile has… | What happens to the call? |
| --- | --- |
| A destination allowlist | The call can connect even if the destination is missing from the list. |
| A maximum destination rate | Telnyx skips the rate check. This cap will not reject the call with `D24`. |
| A daily spend limit | The call can connect even after you have reached the limit. |

For a billing or fraud hold, concurrent-call limit, calls-per-second limit, or reserved capacity question, contact Support with your account and connection details.

### How does 988 differ from 911 in the US?

Dial **911** for emergency police, fire, or ambulance services.

Dial **988** to reach the Suicide & Crisis Lifeline. You can call 988 without registering an E911 address.

Your usual outbound destination, rate, and spend restrictions apply to 988. If **Park Outbound Calls** is on, your application must handle the parked 988 call. US `711` also stays parked with this setting. [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers)

---

## Test your setup

### How do I test emergency calling?

1. In the US or Canada, dial **933** from the phone and connection your users will use. If outbound parking is on, the test should connect without your application sending a command.
2. Listen for the callback number and address. Check both against the phone’s actual location and the number where you expect a callback.
3. For Dynamic E911, also listen for confirmation that emergency routing is active. If you hear “unknown or unregistered device” or a warning that routing is inactive, contact Support even if the address sounds right.

A `933` call reaches an automated announcement. It cannot confirm what a live emergency operator will see or where a callback will ring. To check callback routing, call the number separately.

Any test involving a live emergency answering point requires advance coordination. [How do I test E911 service?](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

### Can I receive an alert when someone calls emergency services?

Enable **Emergency Number Dialed** for the phone number and select an email recipient. A US 933 test call can trigger the **Emergency Call Placed** email.

After the test, check the recipient’s inbox for the dialed number, calling phone number, connection name, and time in UTC.

![Emergency Call Placed email for a 933 test call showing the dialed number, redacted calling phone number, connection, and UTC timestamp.](_images/emergency-call-placed-email.png)

The calling number is redacted in this example. The email omits the caller’s name and street address. To verify the address, listen to the 933 announcement. [Notification Settings](https://support.telnyx.com/en/articles/4277896-notification-settings)

### Where can I find a record of the call?

Check your call detail records for completed emergency calls.

If your application relies on call events such as `call.initiated`, answered, or hangup, ask Support which events your connection receives. The **Emergency Number Dialed** alert has its own notification settings.

---

## Change a registered address

### What should I do while my US emergency address change is pending?

Wait until the new fixed address is active before relying on it. If you need to know how a live 911 call would route during the change, contact Support.

Once the update finishes, dial 933 from the affected number and listen for the new address. [E911 testing guide](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

### How can I tell when my API update has finished?

A `202 Accepted` response means the update is processing. Before you send another change for the same number:

1. Retrieve the number with `GET /v2/phone_numbers/{id}`, using its resource ID.
2. Check that `emergency_enabled` is `true`, `emergency_status` is `active`, and `emergency_address_id` matches the address you requested.
3. To see the address itself, use `GET /v2/addresses/{emergency_address_id}`.

These checks confirm the new address is active on the number. In the US and Canada, dial `933` to verify the address you hear.

For a bulk update, check the job status and each number’s result. [Retrieve a phone number](https://developers.telnyx.com/api-reference/phone-number-configurations/retrieve-a-phone-number) · [Retrieve an address](https://developers.telnyx.com/api-reference/addresses/retrieve-an-address) · [Retrieve a phone numbers job](https://developers.telnyx.com/api-reference/bulk-phone-number-operations/retrieve-a-phone-numbers-job)

### When can I delete the old address?

Keep it until the replacement is active. In the US or Canada, verify the new address with 933.

You can then delete the old address if no phone numbers use it and no pending updates reference it.

### What if my address or endpoint stays pending or is rejected?

Check the message for missing address details or a request to accept country-specific terms.

If an update stays pending, fails, or a test fails after activation, contact Support with the phone number, connection ID, address or endpoint ID, and the exact message.

Include the request ID for an API update. For a test call, include the device, caller ID, number dialed, time and time zone, expected address, announcement, and SIP Call-ID if available.

---

## Emergency calling charges

### What charges should I expect?

The Portal shows the emergency-service charge when you enable a number. For Dynamic E911, confirm the applicable address, endpoint, and calling charges before activation.

In the US, a call placed without the required emergency registration can incur a **$100 unregistered-call charge**.

Enable emergency service on your number, register the address, and check that your phone sends the correct caller ID. Use 933 for routine address testing. [E911 testing guide](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service)

## Related articles

- [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers)
- [E911 Setup Guide](https://support.telnyx.com/en/articles/1130683-e911-setup-guide)
- [Register E911 addresses](https://support.telnyx.com/en/articles/1130647-register-e911-addresses)
- [Dynamic E911 developer documentation](https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911)
- [Emergency Services and IPND in Australia](https://support.telnyx.com/en/articles/9039036-emergency-services-and-ipnd-in-australia)

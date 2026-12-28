---
title: "Dialing Emergency Services"
summary: "How to dial emergency services to the different countries we support. See Telnyx guidance and requirements."
sources:
- url: "https://support.telnyx.com/en/articles/8712528-dialing-emergency-services"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--8712528-dialing-emergency-services.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--8712528-dialing-emergency-services.md -->

# Dialing Emergency Services

How to dial emergency services to the different countries we support. See Telnyx guidance and requirements.




## Telnyx PSTN Replacement: Global Emergency Services Support

Telnyx offers PSTN replacement for several countries, this includes being able to dial to emergency services in each of those countries.

The complete global coverage Telnyx supports can be found here

<https://telnyx.com/global-coverage>

Here you can find the complete list of [Supported Emergency Numbers](https://support.telnyx.com/en/articles/8797623-supported-emergency-numbers) on our platform.

In this article we will touch on the emergency services feature of the countries we support emergency services for.

## How Does Telnyx decide what country to dial Emergency services to?

A sip connection on your account is meant to be able to use several numbers for both inbound and outbound calls. If you have one connection for all your numbers from different countries how does Telnyx decide where to dial to?

This is a particularly important question when dealing to emergency numbers that are shared among different countries like with 911.

---

### **Telnyx will use the caller ID of each call to determine the emergency number to be dialed to.**

So for instance if you dial 911 using a Canadian Caller ID, the call will be sent to Canada. But if you dial 911 using a Mexican Caller ID the call will be sent to Mexico.

This way you can setup a single connection with all your numbers and have whatever localization you want on the connection while still being able to dial into each and every country's emergency services.

It's important to note that the "Localization Settings" in the outbound section of your sip connection settings will not affect dialing into Emergency Services. Localization settings are only used for normal local calling and not for Emergency Services.

---

## Calling from a SIP phone or WebRTC client

You can dial supported emergency numbers directly from a SIP phone or WebRTC client. For example, a WebRTC client can dial `911` using a US caller ID.

Use the phone number registered for emergency calling as your caller ID. For WebRTC, set this number in `callerNumber` using `+E.164` format.

Use a caller ID from the country whose emergency service you need. Dialing Spain's `112` with a US caller ID, or `911` with a UK caller ID, does not qualify as an emergency call for that caller ID's country. The call may fail.

## Emergency calls and outbound parking

Emergency calls bypass Park Outbound Calls and proceed without waiting for a command from your application, even if its webhook is unavailable. Use a caller ID from the country whose emergency service you need.

## Calling through the Voice API

Emergency calls cannot be placed using the [Voice API Dial command](https://developers.telnyx.com/api-reference/call-commands/dial). Dial the emergency number directly from your SIP phone or WebRTC client.

## Outbound voice profile limits

On SIP trunking, calls Telnyx recognizes as emergency or emergency-test calls, including supported `911` and `933` calls, bypass the daily spend block and the maximum destination rate check. These calls can still be placed after the daily spend limit has been reached.

Concurrent call limits do not block these calls either. If your account, outbound voice profile or connection channel limit has been reached, the emergency call is still placed instead of being rejected with `D1`, `D2`, `D3` or `D22`. See [Limits on Concurrent Outbound Calls](https://support.telnyx.com/en/articles/1130717-limits-on-concurrent-outbound-calls).

See [More About Outbound Voice Profiles](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles) for details on both settings and [How do I test E911 service?](https://support.telnyx.com/en/articles/1130709-how-do-i-test-e911-service) for routine `933` testing.

## What number format should you use to dial Emergency Services?

Emergency service numbers are local numbers that were only planned to be available in each country and not available for international dialing. As such they do not support +E.164 or E.164 international formats.

**You should always dial the local emergency number by itself WITHOUT a + sign or country code.**

We'll return an invalid number error when you try to dial without the proper format.

So for instance, when dialing +1911 or 1911 your calls will fail with an invalid number error. The proper way to send the call is just dialing 911.

You can still use a tech prefix to dial so long as you're not including anything else. So for instance if your connection is setup to use the tech Prefix 1234, then you would dial 1234911.

---

## Make sure you register an Address on the number you'll be using as caller id to dial Emergency Services from.

**It's important to note that in some countries, calling emergency services from a number without a registered Emergency Service Address can result in being fined.**
​
​**The fine in the US, for example is $100 per call.**

So make sure you've registered an address for use in Emergency Services on all numbers you're going to use to use to dial Emergency Services from.

A missing registered emergency address does not, by itself, prevent a supported emergency call. You must still use a valid caller ID for the country whose emergency service you need. For security reasons you can't disable dialing to Emergency Numbers.

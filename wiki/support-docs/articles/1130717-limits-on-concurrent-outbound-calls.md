---
title: "Limits on Concurrent Outbound Calls"
summary: "Did you reach your limit for active concurrent outbound calls? See Telnyx guidance and requirements."
sources:
- url: "https://support.telnyx.com/en/articles/1130717-limits-on-concurrent-outbound-calls"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--1130717-limits-on-concurrent-outbound-calls.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--1130717-limits-on-concurrent-outbound-calls.md -->

# Limits on Concurrent Outbound Calls

Did you reach your limit for active concurrent outbound calls? See Telnyx guidance and requirements.




## How many concurrent outbound calls or channels can be active at once?

When you sign up to Telnyx's Mission Control Portal, your account starts with a global limit of 2 concurrent outbound calls. How this limit increases depends on which account framework your account uses.

**Legacy Level 1 / Level 2 framework.** Accounts created before June 2025 generally use this framework. Your limit increases to 10 concurrent calls once your Level 2 verification is approved. Accounts created before January 2025 started at 10 concurrent calls.

**Pretrial, Trial, Paid, Verified, Enterprise (TPVE) framework.** New signups from June 2025 onward may use this framework instead. Your limit is set by your account level:

* Pretrial: 2 concurrent calls
* Trial: 2 concurrent calls
* Paid: 5 concurrent calls
* Verified: 10 concurrent calls
* Enterprise: 10 concurrent calls

To check which framework you are on, open the portal. If you see an [Account Levels](https://portal.telnyx.com/#/account/account-levels) page, you are using TPVE. If you see a Verification tab instead, you are using the legacy framework. See [Account Verification](https://support.telnyx.com/en/articles/1130595-account-verification) for more on both.

Your limit is never lowered when your Level 2 verification is approved or your account level changes. If our support team has already raised your limit, you keep it.

We are happy to accommodate more based on your requirements. Once you are Level 2 verified, or at the Verified level or above, you can reach out to us at [support@telnyx.com](mailto:support@telnyx.com) to increase your limit. It is recommended to provide information on your use case should you wish to increase the channels beyond 100.

## Does this limit apply to my connections and applications?

This page covers the limit for your whole account, which counts **outbound** calls only. Each SIP connection and each Programmable Voice application (Call Control, TeXML or Fax) also has its own inbound and outbound channel limit, and each outbound voice profile can have its own outbound limit. A call is rejected when any of these limits is reached.

If you received an alert such as *"You have reached a maximum capacity of 3 inbound concurrent calls associated with your connection"*, it refers to the limit on that SIP connection or application, not your account limit. The ID in the alert is the ID of the SIP connection or application. You can change these limits yourself in the portal:

* SIP connections: [SIP Connection: Inbound & Outbound Settings](https://support.telnyx.com/en/articles/4404448-sip-connection-inbound-outbound-settings)
* Call Control and TeXML applications: [Configuring Call Control/TeXML Applications](https://support.telnyx.com/en/articles/4374050-configuring-call-control-texml-applications-voice-api)
* Fax applications: [Configuring Programmable Fax Applications](https://support.telnyx.com/en/articles/4394516-configuring-programmable-fax-applications)
* Outbound voice profiles: [More About Outbound Voice Profiles](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles)

A connection, application or profile limit set higher than your account limit does not raise your account limit.

## How will I know when the concurrent outbound call channel limit has been reached?

You will know when you have reached this limit as Telnyx returns the SIP error response: **D1 -** ***403 User channel limit exceeded D1***

The number of concurrent **outbound** calls for the account is over the limit. This relates to the global account concurrent call limit set in your [outbound voice profile](https://portal.telnyx.com/#/app/outbound-profiles) section.

You can find more information on all of our SIP responses [here](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes#h_a272894b39).

## Do concurrent call limits apply to emergency calls?

No. On SIP trunking, calls Telnyx recognizes as emergency or emergency-test calls, including supported `911` and `933` calls, are not checked against your concurrent call limits. If your account, outbound voice profile or connection channel limit has been reached, the emergency call is still placed instead of being rejected with `D1`, `D2`, `D3` or `D22`.

This only applies to calls sent over a SIP connection. Emergency calls cannot be placed using the [Voice API Dial command](https://developers.telnyx.com/api-reference/call-commands/dial) and are rejected with `D37`, whether or not you are at your limit.

See [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services) for more on how emergency calls are handled.

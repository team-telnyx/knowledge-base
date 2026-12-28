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

When you have signed up to Telnyx's Mission Control Portal, by default you are set to a global value of 2 concurrent outbound calls. Upon approval for Level 2 verification, this will increase to 10 concurrent calls. We are happy to accommodate more based on your requirements, if you have been Level 2 verified you can reach out to us at [support@telnyx.com](mailto:support@telnyx.com) to increase your limit It is recommend to provide information on your use case should you wish to increase the channels beyond 100.

## How will I know when the concurrent outbound call channel limit has been reached?

You will know when you have reached this limit as Telnyx returns the SIP error response: **D1 -** ***403 User channel limit exceeded D1***

The number of concurrent **outbound** calls for the account is over the limit. This relates to the global account concurrent call limit set in your [outbound voice profile](https://portal.telnyx.com/#/app/outbound-profiles) section.

You can find more information on all of our SIP responses [here](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes#h_a272894b39).

## Do concurrent call limits apply to emergency calls?

No. On SIP trunking, calls Telnyx recognizes as emergency or emergency-test calls, including supported `911` and `933` calls, are not checked against your concurrent call limits. If your account, outbound voice profile or connection channel limit has been reached, the emergency call is still placed instead of being rejected with `D1`, `D2`, `D3` or `D22`.

This only applies to calls sent over a SIP connection. Emergency calls cannot be placed using the [Voice API Dial command](https://developers.telnyx.com/api-reference/call-commands/dial) and are rejected with `D37`, whether or not you are at your limit.

See [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services) for more on how emergency calls are handled.

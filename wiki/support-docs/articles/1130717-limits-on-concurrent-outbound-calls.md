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

**Legacy Level 1 / Level 2 framework.** Accounts created before June 2025 generally use this framework. Your limit increases to 10 concurrent calls once your Level 2 verification is approved.

**Trial, Paid, Verified, Enterprise (TPVE) framework.** New signups from June 2025 onward may use this framework instead. Your limit is set by your account level:

* Trial: 2 concurrent calls
* Paid: 5 concurrent calls
* Verified: 10 concurrent calls
* Enterprise: 10 concurrent calls

To check which framework you are on, open the portal. If you see an [Account Levels](https://portal.telnyx.com/#/account/account-levels) page, you are using TPVE. If you see a Verification tab instead, you are using the legacy framework. See [Account Verification](https://support.telnyx.com/en/articles/1130595-account-verification) for more on both.

If our support team has already raised your limit, it is not lowered when your account level changes.

We are happy to accommodate more based on your requirements. Once you are Level 2 verified, or at the Verified level or above, you can reach out to us at [support@telnyx.com](mailto:support@telnyx.com) to increase your limit. It is recommended to provide information on your use case should you wish to increase the channels beyond 100.

## How will I know when the concurrent outbound call channel limit has been reached?

You will know when you have reached this limit as Telnyx returns the SIP error response: **D1 -** ***403 User channel limit exceeded D1***

The number of concurrent **outbound** calls for the account is over the limit. This relates to the global account concurrent call limit set in your [outbound voice profile](https://portal.telnyx.com/#/app/outbound-profiles) section.

You can find more information on all of our SIP responses [here](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes#h_a272894b39).

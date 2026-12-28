---
title: "Telnyx - How to Handle Spam Scam Likely"
summary: "We will explain the spam likely flag and what to do in case your number has been flagged. See Telnyx guidance and requirements."
sources:
- url: "https://support.telnyx.com/en/articles/4088988-telnyx-how-to-handle-spam-scam-likely"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--4088988-telnyx-how-to-handle-spam-scam-likely.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--4088988-telnyx-how-to-handle-spam-scam-likely.md -->

# Telnyx - How to Handle Spam Scam Likely

We will explain the spam likely flag and what to do in case your number has been flagged. See Telnyx guidance and requirements.




## Telnyx - How to Handle Spam Likely

## Why calls show "Spam Likely"

"Spam Likely" and similar labels are added by the call-analytics engines that US carriers use (such as Hiya, TNS and First Orion). They are not added by Telnyx, and they are not caused by your STIR/SHAKEN attestation.

- **Attestation is already A.** Outbound calls from a phone number on your Telnyx account are signed with A (full) attestation. You do not need Branded Calling or any other product for that. Calls from numbers you do not own on Telnyx, and some transferred calls, can get a lower level (see [STIR/SHAKEN attestation behavior](https://developers.telnyx.com/docs/voice/stir-shaken/attestation-behavior)). Attestation proves the caller ID is not spoofed. It does not stop a number from being labelled.
- **Labels come from how calls behave.** Analytics engines watch short calls, unanswered calls, calls to many people who do not know the caller, and recipients marking calls as spam.
- **New numbers are labelled often.** A brand-new number has no call history, so analytics engines can label it within its first few calls, even when the calls are legitimate and even when you call your own phone to test it. This is common across all providers and is not a fault on the number. A new number needs to be warmed up with normal, answered calls before its reputation settles, much like a new IP address for email.

## Steps to follow to mitigate a "Spam or Scam Likely" flag on your phone number

If your phone number has been flagged as "Spam Likely" then:

1. Register your phone number with the FCR at <https://www.freecallerregistry.com/fcr/>. This is free.
2. Add CNAM by going to Mission Control Portal into the Real-Time Communications -> Numbers -> ["Manage Numbers"](https://portal.telnyx.com/#/numbers/my-numbers) section, find the "spam likely" phone number and click the pencil icon for advanced settings. Once in the advanced settings you can enable CNAM Listing and add a custom name under Voice tab. CNAM is not applicable for toll-free numbers. Having CNAM information is important to the engines that analyze and identify phone numbers as "spam likely".

   ![](_images/15c5c16951a3335e.png)
3. Be patient, start to make calls, and wait for numbers to be aged. Time for aging can vary by carrier depending on which carrier is marking the number as "spam likely". There is currently not a rule of thumb for aging length for "spam likely" numbers but 1 week of healthy calls has been enough in certain cases in the past for a number to heal its "spam likely" status. Making unsolicited calls is how numbers get flagged as "spam likely" to begin with.
4. Check and remediate the number with [Number Reputation](#check-and-fix-labels-with-number-reputation) (below). This is the Telnyx tool for seeing whether a number is labelled and asking the analytics networks to re-evaluate it.
5. Lastly, you can push to the specific carrier that is flagging your calls. This page has a very complete set of contact information or forms to submit to each different terminating carrier:

   <https://www.ustelecom.org/the-industry-traceback-group-itg/call-labeling-and-blocking-points-of-contact/>

## Check and fix labels with Number Reputation

[Number Reputation](https://developers.telnyx.com/docs/number-reputation/overview) shows whether your outbound numbers are labelled as spam and lets you ask for them to be re-evaluated. It works in the Mission Control Portal or by API.

- **See the label.** Each monitored number gets a spam risk level, a spam category when it is flagged, and scores for maturity, connection, engagement and sentiment. A low maturity score usually means the number is simply new.
- **Monitor automatically.** Numbers are re-checked on a schedule you choose (business days, daily, weekly, every two weeks or monthly).
- **Remediate.** Submit flagged numbers (up to 2,000 per request) and Telnyx sends the re-evaluation request to the call-analytics networks for you. See [Reputation Remediation](https://developers.telnyx.com/docs/number-reputation/remediation).
- **Set up once.** Register your business as an Enterprise, accept the Number Reputation terms, sign the Letter of Authorization, then add your numbers. See the [quickstart](https://developers.telnyx.com/docs/number-reputation/quickstart).

Pricing (see [Number Reputation pricing](https://developers.telnyx.com/docs/number-reputation/pricing)):

| Item | Cost |
| :-- | :-- |
| Reputation monitoring | $100 per month per Enterprise |
| Reputation check | $0.10 per check (cached results are free; fresh checks and scheduled refreshes are billed) |
| Remediation | $1.00 per number submitted |

Things to know:

- Number Reputation is available for **US numbers only**.
- Remediation is a request to re-evaluate, **not a guarantee**. A number can stay flagged, and even a remediated number can still be labelled or blocked by downstream carriers and spam filters that Telnyx does not control.
- Remediation does not replace warming up. A new number still needs normal, answered calls to build a good reputation.
- Branded Calling is a separate product that shows your business name and logo on supported devices. It is optional and is not needed for A attestation.

## **US Carrier Call Blocking**

Telnyx has become aware that major carriers in the US industry are actively flagging/blocking calls to their subscribers devices due to them deeming the calls as potentially fraudulent, where end users may see "**Fraud Risk**", "**Spam Risk**", "**Potential Spam**", "**Robocaller**", "**Scam Likely**" and other names which their carriers are prepending onto your caller IDs.

We are seeing that caller IDs placing a high volume of calls are experiencing a higher amount of user busy responses in the form of a *SIP 480/486 Busy Here.* Spreading the same traffic across more numbers does not fix this: new numbers start with no reputation, so the fix is call traffic that recipients answer and keep, plus the steps above.

In some cases, it's also being reported that the carriers of the destinations are using services that are categorising calls as "Potential Spam" on the user's devices.

## **SIP 608 Rejected**

SIP Code 608 is a specific status code used in the Session Initiation Protocol (SIP) to indicate that the terminating carrier has blocked a call due to suspected fraud, preventing it from reaching the intended end user. Here are some important points to know about this code:

1. **Not Used by All Carriers:** It's important to note that the 608 code is not universally used by all carriers. However, it has been observed to be used by major wireless carriers but this means other 6XX errors may appear as well.
2. **Under FCC Review:** The 608 code is currently under review by the Federal Communications Commission (FCC). As part of their ongoing efforts to improve call labelling and blocking practices, the FCC may introduce a 603+ variance in the future, potentially replacing the existing 608 code.
3. **Signifies Call Blocking:** When you encounter a SIP Code 608, it signifies that the call you initiated was blocked by the terminating carrier, and therefore, it did not reach the intended recipient. This code indicates that the call was rejected before it reached its destination because the terminating provider believes that call is suspected fraud.
4. **Suspicious Traffic and Corrective Measures:** Receiving multiple instances of SIP Code 608 suggests that there may be something suspicious about the traffic associated with your communications that needs to be corrected. It's crucial to take corrective actions promptly. Here are two recommended steps to address this issue:

## **What To Do?**

We also understand that there are many valid & legitimate use cases, where there is a necessity for high volume calls (e.g. alerts, appointment reminders, etc.) Providers and their analytics partners have established mechanisms for callers to seek redress to fix any inadvertent call labeling or blocking concerns, as well as to register their numbers in the first instance.

The first step is to register with the Free Caller Registry. Several carriers use that to pull company information for phone numbers so having your numbers registered here will help lower the chances of terminating carriers flagging your numbers for spam.

<https://www.freecallerregistry.com>
​

Next step is to push to the specific carrier that is flagging your calls. This page has a very complete set of contact information or forms to submit to each different terminating carrier.

<https://www.ustelecom.org/the-industry-traceback-group-itg/call-labeling-and-blocking-points-of-contact/>
​

## **STIR/SHAKEN Details**

We are committed to combating spoofing and illegal robocalling through implementing the industry-wide STIR/SHAKEN solution, in an effort to play our part in reducing these illegal occurrences. You can read more about our three-part [articles](https://telnyx.com/resources/shaken-stir-explained) where we discuss the implementation in detail.

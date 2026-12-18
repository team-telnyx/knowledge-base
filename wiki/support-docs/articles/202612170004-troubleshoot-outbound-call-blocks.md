---
title: "Find out why an outbound call was blocked"
summary: "Start with the failed call’s SIP response. Look for the Telnyx code, such as D13, at the end of the status line. Several restrictions return SIP 403, so the Telnyx code tells you which setting to check."
sources:
- url: "https://support.telnyx.com/en/articles/202612170004-troubleshoot-outbound-call-blocks"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170004-troubleshoot-outbound-call-blocks.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170004-troubleshoot-outbound-call-blocks.md -->

# Find out why an outbound call was blocked

Start with the failed call’s SIP response. Look for the Telnyx code, such as **D13**, at the end of the status line. Several restrictions return SIP 403, so the Telnyx code tells you which setting to check.

In Mission Control, find the **Outbound Voice Profile** associated with the SIP connection that placed the call. Use that profile when checking the settings below.

## Match the code to your next step

| Telnyx code | What blocked the call | What to check |
| --- | --- | --- |
| D12 | The service plan excludes the destination. | Check whether the profile’s plan covers the type of number you dialed. |
| D13 | The destination country is outside the profile’s allowed destinations. | Open **Allowed Destinations** and check the country. |
| D15 | The outbound profile is disabled. | Check the profile’s status and whether this connection should use it. |
| D24 | The destination rate exceeds the profile’s per-minute limit. | Compare the destination rate with **Max destination rate**. |
| D7 | The profile has reached its daily spend limit. | Review the profile’s spend and daily limit. |
| D39 | The account has reached its international daily spend limit. | Contact Telnyx Support for an account-level review. |
| D66 | Repeat Call Guard has reached the limit for calls to this number. | Review recent calls to that destination and the guard setting. |

For a different code, look up the exact response in [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes).

---

## Check whether the destination is allowed

Open **Allowed Destinations** on the outbound profile. For example, if calls to one country fail with **D13**, check whether that country is selected. Enable it only if your users should be able to call it.

![Allowed Destinations tab in an Outbound Voice Profile](_images/sip-guide-allowed-destinations.png)

If the country is already allowed and the response says the **destination number is restricted**, verify the number you dialed. Contact Telnyx Support with the destination, the full response, the time of the call and its SIP Call-ID so they can review that specific restriction.

---

## Check rate, spend, or repeat-call limits

**Rate per minute.** For **D24**, compare the rate to that destination with the maximum you intend to pay per minute.

**Daily spend.** For **D7**, check the budget on the outbound profile. For **D39**, ask Support to review the international limit on your account. [International spend limit notifications](https://support.telnyx.com/en/articles/8228452-email-notification-international-spend-limit)

**Repeat calls.** For **D66**, check whether a phone, PBX, or application is repeatedly dialing the same destination. You can find **Repeat Call Guard** under the profile’s **Configuration** tab.

![Repeat Call Guard setting in Outbound Voice Profile Configuration](_images/sip-guide-repeat-call-guard.png)

After correcting the relevant setting, place one call to the original destination. If it still fails, record the new response and Call-ID. [Outbound Voice Profile settings](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles)

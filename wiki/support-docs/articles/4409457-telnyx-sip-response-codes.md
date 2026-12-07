---
title: "Telnyx SIP Response Codes"
summary: "This article explains the SIP response codes used by Telnyx and what they mean."
sources:
- url: "https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--4409457-telnyx-sip-response-codes.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--4409457-telnyx-sip-response-codes.md -->

# Telnyx SIP Response Codes

This article explains the SIP response codes used by Telnyx and what they mean.




At Telnyx, we have many different situations and settings that can result in a particular SIP response code sent back to your client. We realized that there are so many situations that may result in the same response code, it was necessary to distinguish them so our customers can have further clarity on why some of their calls did not complete as expected.

The aim of this article is to explain Telnyx SIP response codes and expand on their meaning, along with providing feedback on how to workaround them. We'll also discuss some special cases and include ISDN cause codes and their related hangup reasons.

## SIP Response Codes

The numeric SIP status and the Telnyx identifier describe different parts of a response. For example, in `480 Temporarily Unavailable D20`, `480` is the SIP status and `D20` identifies the Telnyx-specific condition. Use the complete identifier when looking up a response.

The responses below include customer-facing explanations. Some entries describe successful keepalive responses rather than errors. Response wording can vary, and a Telnyx identifier shown in diagnostics may not appear in the response received by your device.

## B codes

### B3 — 488 Media Encryption Required B3

The offered media encryption does not match the connection’s security settings. Configure your SIP device to offer valid, supported encryption that matches the connection’s media-encryption policy.

## C codes

### C48 — 480 Failure to find ipsec tunnel C48

The initial request could not reach the mobile device because its required IPsec tunnel was unavailable. If this error persists, contact Telnyx support to investigate the device's connectivity and registration.

### C49 — 480 Failure to find ipsec tunnel C49

The in-dialog request could not reach the mobile device because its required IPsec tunnel was unavailable. If this error persists, contact Telnyx support to investigate the device's connectivity and registration.

### C69 — 503 Service Unavailable C69

Registration failed because the IPsec tunnel requested by the device could not be established. If registration continues to fail, contact Telnyx support for assistance.

## D codes

### D1 — 403 User channel limit exceeded D1

Your account has reached its concurrent outbound call limit. If you need a higher account limit, contact Telnyx support to request a review.

### D2 — 403 OB profile channel limit exceeded D2

Your outbound voice profile has reached its concurrent call limit. Review the limit in the profile's settings.

### D3 — 403 Connection channel limit exceeded D3

Your SIP connection has reached its concurrent outbound call limit. Review the connection's outbound settings.

### D4 — 486 User Busy D4

The destination SIP connection has reached its concurrent inbound call limit. Review the connection's inbound settings.

### D5 — 486 User Busy D5

The account's applicable inbound channel-billing capacity has been reached.

### D7 — 403 Daily OB profile limit exceeded D7

Your outbound voice profile has reached its daily spending limit.

Calls Telnyx recognizes as emergency or emergency-test calls, including supported `911` and `933` calls, bypass this daily spend block.

See [More About Outbound Voice Profiles](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles) for the limit settings and [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services) for emergency calling requirements.

### D8 — 404 Invalid caller ID number for emergency services D8

The caller ID required for this emergency or special-number call is missing or invalid.

### D10 — 403 Forbidden D10

The request contains an internal connection-selection header from an unauthorized source. Remove that header from customer-originated SIP requests.

### D11 — 404 Invalid destination number D11

The destination number is invalid. Check the number and dialing format. This response applies to SIP destination-number validation. Call Control validation errors are returned separately as JSON API errors.

### D12 — 403 Destination Number #{destination&#95;number} is not allowed for service plan #{service&#95;plan} D12

The destination is not permitted by the service plan on your outbound voice profile.

### D13 — 403 Dialed number #{e164} (pertinent countries: #{pertinent&#95;countries}) is not included in whitelisted countries: #{whitelisted&#95;countries} D13

The destination country is not enabled on your outbound voice profile. Review the profile's allowed destinations.

### D14 — 404 Dialed number is not valid D14

The dialed number could not be recognized. Check the number and dialing format.

### D15 — 403 Outbound Profile is disabled D15

The outbound voice profile assigned to your SIP connection is inactive. Review the profile's status.

### D16 — 403 Connection is disabled D16

Your originating SIP connection is inactive. Review the connection's status.

### D17 — 403 Account is disabled D17

Your account is inactive or blocked from placing calls. Review your account status and balance. If the reason for the block is unclear or the account remains blocked after you resolve the billing issue, contact Telnyx support.

### D18 — 404 Not found D18

The destination SIP connection is inactive.

### D19 — 404 Not found D19

The destination account is inactive or blocked from receiving calls. If this is your account, review its status and balance. If the reason for the block is unclear or the account remains blocked after you resolve the billing issue, contact Telnyx support.

### D20 — 480 Temporarily Unavailable D20

The destination has no associated SIP connection. Check the destination number’s connection assignment.

### D21 — 480 Temporarily Unavailable D21

No usable destination could be determined for this call. Check the destination’s routing and connection configuration.

### D22 — 403 Channel limit exceeded D22

A concurrent call limit has been reached for your account, outbound voice profile or SIP connection. Review your configured call limits. If you cannot identify which limit was reached, contact Telnyx support with an example call.

### D24 — 403 Maximum destination rate limit exceeded D24

The destination's calling rate exceeds the maximum configured on your outbound voice profile.

Calls Telnyx recognizes as emergency or emergency-test calls, including supported `911` and `933` calls, bypass the maximum destination rate check. No per-minute rate is compared against that cap, so the cap does not cause a `D24` rejection for these calls. See [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services).

### D25 — 403 Forbidden D25

The call could not be matched to an account using the supplied IP address, authentication identity and called number. Check your connection and authentication settings.

### D26 — 403 Connection for caller not present D26

No originating SIP connection was found for this call. Check your connection and authentication settings.

### D29 — 403 Invalid Telnyx Auth Token D29

The supplied X-Telnyx-Token does not match an eligible IP-token-authenticated connection. Check the token and source IP configuration.

### D30 — 403 Invalid SIP URI calling preference D30

The destination connection does not permit this SIP-URI call. It may allow only callers from the same account.

### D31 — 403 Invalid SIP Subdomain Receive Settings D31

The destination SIP subdomain accepts calls only from connections on its own account.

### D35 — 403 Invalid Caller Origination Number D35

The originating caller ID is invalid or not permitted. Check the caller ID supplied for this call.

### D38 — 403 Connection has no Outbound Profile assigned D38

Your SIP connection has no outbound voice profile assigned. Assign an eligible profile to place this call.

### D39 — 403 International daily spent limit reached D39

Your account has reached its daily international calling spend limit. Contact Telnyx support to review your account's international calling spend limit.

### D40 — 404 Not Found D40

The destination is invalid or no route could be found. Check the number and dialing format. If the number and dialing format are correct and the error persists, contact Telnyx support to investigate routing.

### D41 — 403 Forbidden D41

The destination matches a prohibited dialing prefix. If you believe this destination was blocked incorrectly, contact Telnyx support for a review.

### D46 — 403 User is not allowed to originate call D46

The originating number is listed in a Do Not Originate registry and cannot be used for this call. If you believe the number was listed incorrectly, contact Telnyx support for a review.

### D48 — No IPs or FQDNs found for this number routing table D48

The destination SIP connection has no configured IP or FQDN gateway. Review its inbound routing configuration.

### D49 — 403 The originator number is invalid.

The originating number failed LRN/OCN validation. Check that the caller ID is valid and assigned. If the caller ID is valid and assigned but the error persists, contact Telnyx support to investigate the number validation.

### D50 — 404 The destination number is invalid.

The destination number failed LRN/OCN validation. Check that the destination number is valid and assigned. If the destination number is valid and assigned but the error persists, contact Telnyx support to investigate the number validation.

### D51 — 403 Unverified origination number D51

The originating caller ID is not verified or authorized for this call. Review your verified numbers and caller-ID policy. If you have confirmed number ownership or verification and the caller ID meets the applicable policy but the call is still rejected, contact Telnyx support with an example call.

### D52 — 603 Call rejected D52<br>603 Network Blocked

The inbound call was rejected by the destination's Inbound Call Screening policy. The default response is 603 Call rejected D52. Depending on the response configuration, the call may instead receive 603 Network Blocked without the D52 suffix.

### D54 — 403 Call rejected D54

The originating caller ID was blocked by outbound reputation screening. If you believe this caller ID was blocked incorrectly, contact Telnyx support for a review.

### D56 — 486 User Busy D56

The selected Global Channel Billing zone has reached its purchased concurrent-call capacity. Review the zone's channel allocation.

### D59 — 404 The special call is not supported D59

This special-number destination is not supported for the originating number. If you believe the special-number destination is supported for your originating number, contact Telnyx support to confirm availability and investigate the failure.

This can happen when the destination is unsupported or no supported provider is available for the call. For example, calling US 911 with a French caller ID (+33) may return D59 because 911 is not supported as an emergency number for French caller IDs.

### D60 — 403 Can not make calls to non-verified numbers at this account level D60

Your account permits calls only to verified or allowlisted destinations, and this destination is not eligible.

### D61 — 486 Busy Here D61

The destination account accepts calls only from verified or allowlisted numbers, and your caller ID is not eligible.

### D62 — 603 Declined D62

The call was rejected by the destination account's STIR/SHAKEN certificate-blocking policy. If you believe this call was blocked incorrectly, contact Telnyx support to review the applicable policy.

### D63 — Origination number is not ported yet D63

The originating number is still awaiting porting or purchase completion and is not eligible to place this call. Check the number's porting or purchase status. If the process is complete but this error persists, contact Telnyx support to investigate the number's status.

### D64 — 403 Origination number is not ready D64

The originating number is awaiting regulatory information or review and is not ready to place this call. Review the number's regulatory requirements and provide any missing information. If the requirements have been approved but this error persists, contact Telnyx support.

### D65 — 486 User Busy D65

The destination number is awaiting regulatory information or review and cannot receive this call. Eligible new numbers have a limited testing period. If you manage the destination number, review its regulatory requirements and provide any missing information. If the requirements have been approved but this error persists, contact Telnyx support.

### D66 — 403 Daily calling restriction to the same number exceeded D66

Repeat Call Guard has reached the configured call limit for this destination on your outbound voice profile.

### D67 — 480 Temporarily Unavailable D67

The destination number has no inbound SIP connection assigned. Assign a SIP connection to the number.

### D68 — 403 WhatsApp Calling disabled for origination number +447418613982 D68

WhatsApp Calling is not available for the originating number used in this request. Review its calling configuration.

### D69 — 403 Origination number is not a WhatsApp Calling number D69

The originating number is not a WhatsApp Calling number. Use an eligible number for this request.

### D70 — 403 Caller ID blocked by Telnyx D70

The originating caller ID was blocked by Telnyx for suspected abuse. If you believe this caller ID was blocked incorrectly, contact Telnyx support for a review.

## O codes

### O20 — 200 Alive O20

Successful response to an OPTIONS health check; this is not an error.

## P codes

### P01 — 403 Forbidden P01

The request cannot be routed within the existing SIP dialog. Check your device’s Route set and remote-target handling.

### P02 — 500 Internal Server Error P02

The cancellation request could not be relayed. Contact Telnyx support with the SIP Call-ID and the time of the failed cancellation so the relay failure can be investigated.

### P03 — 403 Method unsupported P03

The SIP request uses an unsupported method.

### P04 — 403 Forbidden P04 (REGISTER)<br>500 Internal Server Error P04 (CANCEL)

A REGISTER request containing a To tag is rejected with 403 Forbidden P04. A CANCEL request without a matching INVITE transaction is rejected with 500 Internal Server Error P04. Check the request method and transaction state to identify the applicable condition.

### P05 — 503 CPS Limit Reached P05

The call-attempt rate exceeds a per-username, per-IP, or service-wide limit. Reduce the request rate and honor Retry-After when provided. If you need a higher call-attempt rate or the error persists after reducing your request rate, contact Telnyx support to review the applicable limit.

### P06 — 513 Message too large P06

The UDP SIP message exceeds the permitted size. Reduce the message size or use a supported connection-oriented transport.

### P14 — 414 Request-URI Too Long P14

The Request-URI exceeds 512 bytes. Shorten the destination URI.

### P15 — 503 CPS Limit reached P15

The SIP registration rate exceeds an applicable limit. Reduce registration attempts and honor Retry-After when provided. If you need a higher registration rate or the error persists after reducing registration attempts, contact Telnyx support to review the applicable limit.

### P18 — 403 Forbidden P18

The initial INVITE has no user part in either the Request-URI or the To URI. Include the destination user in the request.

### P43 — 403 Forbidden P43

The request reached the secure WebSocket port using another transport. Use WSS on that port.

### P51 — 403 Contact header field too long P51

The Contact header value exceeds 514 bytes. Shorten the Contact header.

### P81 — 403 Forbidden P81

The REGISTER To URI username is shorter than four characters. Use the username configured for your SIP connection.

### P82 — 403 Forbidden P82

The REGISTER To URI username contains unsupported characters. Use only ASCII letters and digits.

### P83 — 483 Too Many Hops P83

The request failed the SIP hop-limit check. Check your routing for loops.

### P93 — 403 Method unsupported P93

This SIP method is not supported for the initial request.

## PE codes

### PE1 — 503 No Routes Found PE1

No route is available to complete this call. Check that the destination number and dialing format are correct, then contact Telnyx support to investigate route availability.

### PE2 — 503 No Routes Found PE2

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

### PE3 — 503 No Routes Found PE3

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

### PE4 — 503 No Routes Found PE4

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

### PE5 — 503 No Routes Found PE5

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

### PE6 — 503 No Routes Found PE6

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

### PE7 — 503 No Routes Found PE7

No route is available to complete this call. Contact Telnyx support to investigate route availability for the destination.

## R codes

### R14 — 403 Forbidden R14

The registration authentication username is empty. Configure your SIP connection username.

### R16 — 403 Forbidden R16

The registration authentication username contains unsupported characters. Use only ASCII letters and digits.

### R17 — 403 Forbidden R17

The registration authentication username is shorter than four characters. Use the username configured for your SIP connection.

### R18 — 403 Forbidden R18

The registration authentication username must match the user parts of both the To and From URIs. Update your device’s registration settings.

### R28 — 200 Registrar keepalive R28

Successful registrar keepalive response.

### R47 — 403 Too Many Contacts R47

The registration exceeds the permitted number of SIP Contact addresses. Multiple contacts require simultaneous ringing to be enabled and remain subject to the configured contact limit.

### R78 — 500 SIP relay failure R78

The request could not be relayed within the SIP dialog. Check your device’s Route and Contact handling. If the error persists after checking these settings, contact Telnyx support with the SIP Call-ID and an example SIP trace.

### R83 — 483 Too Many Hops R83

The request failed the SIP hop-limit check. Check your routing for loops.

## RG codes

### RG1 — 480 Temporarily Unavailable RG1

No active SIP registration was found for the destination user.

## TM codes

### TM1 — 403 No Rates Found TM1

No rate is available for this destination prefix in your rate deck. Check that the destination number is correct, then contact Telnyx support to confirm coverage and rate availability.

## TV codes

### TV1 — 503 Service Unavailable TV1

The call could not be completed because of a termination-routing failure. Contact Telnyx support with an example call so the termination-routing failure can be investigated.

## V codes

### V83 — Too Many Hops

The request exceeded the permitted number of SIP hops and was rejected to prevent a routing loop.

## Planned SIP response codes

The following response is planned and should not be treated as currently available.

### P16 — Planned: 403 Forbidden P16

Planned response: the REGISTER request contains a To tag, which is not supported. Remove the To tag from registration requests. This replacement is pending implementation; current handling returns 403 Forbidden P04 for this condition.

## Call Control JSON errors

These identifiers describe Call Control API errors. They are listed separately because the corresponding flows return JSON errors rather than SIP status lines to a device.

### D37 — Call Control JSON error: special-number destination not permitted

This special-number destination is not permitted for the Call Control request. D37 is returned as a Call Control JSON error in this flow; it is not a SIP status line received by a SIP device.

Emergency calls cannot be placed using the Voice API Dial command. You can dial supported emergency numbers directly from a SIP phone or WebRTC client.

See [Dialing Emergency Services](https://support.telnyx.com/en/articles/8712528-dialing-emergency-services).

### D57 — Call Control JSON error: HD Voice not enabled

HD Voice is not enabled for the originating number used by this Call Control dial request. D57 is returned as a Call Control JSON error in this flow; it is not a SIP status line received by a SIP device.

## Historical registration diagnostics

These identifiers are historical. Current registration handling uses a generic authentication-failure response and does not expose the detailed authentication diagnosis.

### R42 — Historical authentication diagnostic

R42 is a historical authentication diagnostic identifier. Current registration handling returns the generic 403 Authentication Failed response rather than this identifier or a detailed authentication failure reason. Check your device's configured SIP credentials.

### R43 — Historical authentication diagnostic

R43 is a historical authentication diagnostic identifier. Current registration handling returns the generic 403 Authentication Failed response rather than this identifier or a detailed authentication failure reason. Check your device's configured SIP credentials.

---

## ISDN Cause Codes & Hangup Reasons

ISDN cause codes are used to describe reasons for hang up, they are PSTN based codes which are included in the "Reason" header of SIP response. When the ISDN network or remote user disconnects a call for any reason, the cause might be reported by any ISDN-aware application. They don't necessarily indicate an error as cause codes are shown at the end of normally terminated calls as-well. They are simply guidelines and are implementation-dependent.
​
An example is: ***Reason: Q.850;cause=21;text="CALL\_REJECTED"***, where the ISDN cause code is 21 and the hangup reason is call rejected. This generally maps to a SIP 403 response.

Please reference this [page](https://developer.signalwire.com/freeswitch/FreeSWITCH-Explained/Troubleshooting-Debugging/Hangup-Cause-Code-Table_3964945/) which provides a detailed breakdown for each cause code, their relevant hangup reason and associated SIP response mapping.

---

## Special Notes on SIP Response Code 488

At this moment in time, and specifically for **488 not acceptable** responses with the reason header incompatible destination, we do not explicitly highlight the reasons for them. We list certain scenarios below where this response code can be seen and why it can occur.

At a high level, this error code generally relates to a misconfiguration in your ***SIP INVITEs SDP***, ***183 with SDP***, ***200 OK with SDP***, ***ACK with SDP*** for late negotiation or a misconfiguration with a setting on your Telnyx account.

**Example scenarios in which you may receive this response code if:**

1. You send a private IP address in your SDP

   1. For example: **c=10.10.10.10**
2. You send a re-invite for T.38 on inbound calls but do not have the T.38 fax gateway setting enabled on your DID's expert settings.
3. You send a re-invite for T.38 on your outbound calls but do not have the T.38 fax setting set to "Customer" or have it set to "Disabled" on your SIP Connections outbound settings.
4. You send a SIP INVITE with an IPV6 media IP address, something we do not currently support. Please ensure media IP address are IPV4.
5. You send a SIP INVITE, on your outbound calls, with a codec we do not currently support. For a list of supported codecs, please see this [page](https://sip.telnyx.com/#codecs).
6. You send a 200 OK, on your inbound calls, with a codec we do not currently support. In this scenario, we'll actually send a BYE with a hangup cause of INCOMPATIBLE\_DESTINATION and an ISDN cause code of 88.
7. You send a SIP INVITE, on your outbound calls, **with** encryption media attributes in the SDP but have not specified the encryption type on your SIP Connections outbound settings such as SRTP.
8. You send a SIP INVITE, on your outbound calls, **without** encryption media attributes in the SDP but have specified the encryption type on your SIP Connections outbound settings such as SRTP. In this scenario, we'll actually send a BYE with a hangup cause of INCOMPATIBLE\_DESTINATION and an ISDN cause code of 88.
9. You send a 183 or 200 OK, on your inbound calls, **with** encryption media attributes in the SDP but have not specified the encryption type on your SIP Connection inbound settings such as SRTP. In this scenario, we'll actually send a BYE with a hangup cause of INCOMPATIBLE\_DESTINATION and an ISDN cause code of 88.
10. You send a 183 or 200 OK, on your inbound calls, **without** encryption media attributes in the SDP but have specified the encryption type on your SIP Connection inbound settings such as SRTP. In this scenario, we'll actually send a BYE with a hangup cause of INCOMPATIBLE\_DESTINATION and an ISDN cause code of 88.

---

## Final Notes on SIP Response codes

These errors are subject to change and may be updated in the future.

Most of these errors are self explanatory and following the above workaround suggestions and/or making the appropriate changes or refreshes on your account, will generally resolve these issues.

If you have attempted to resolve these issues but still have difficulty, please contact our support team providing example calls, SIP message logs or SIP Call ID. As a reminder, please leverage your [debugging tool](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools) which can help provide insight into the SIP logs and the exact responses.

---

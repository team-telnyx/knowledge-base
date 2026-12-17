---
title: "Troubleshooting SIP 488 Not Acceptable"
summary: "If a call fails with 488 Not Acceptable Here, start with the request that failed."
sources:
- url: "https://support.telnyx.com/en/articles/202612170006-troubleshooting-sip-488-not-acceptable"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170006-troubleshooting-sip-488-not-acceptable.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170006-troubleshooting-sip-488-not-acceptable.md -->

# Troubleshooting SIP 488 Not Acceptable

If a call fails with **488 Not Acceptable Here**, start with the request that failed.

For a call that never connected, check the initial SIP `INVITE`. If a fax call connected and then failed when it switched to T.38, check the new `INVITE` sent during the call, also called a re-INVITE.

A 488 means the system that sent it couldn’t accept the session parameters at that destination. The response alone does not identify which setting to change. Check the media details in the Session Description Protocol (SDP) offer and any answer.

---

## Find the mismatch

1. Open the failed call in [Telnyx Debugging Tools](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools) or capture the SIP exchange from your phone system. Select the affected call leg and note who sent the request.

2. Find the request and its final SIP response. Match the method and sequence number in `CSeq` so you can tell an initial `INVITE` from a later re-INVITE. Note any Telnyx error identifier, such as **B3**, and any `Reason` header.

3. Compare the SDP offer with any answer. For example, an `INVITE` may carry the offer and a `183` or `200 OK` may carry the answer. When the initial `INVITE` contains no offer, an offer in `200 OK` can be answered in the `ACK`.

4. Check the setting that matches the symptom, then retry with a new test call.

| What you see | What to check first |
|---|---|
| The SDP advertises a private or IPv6 media address on a standard public SIP trunk | Check which IPv4 address and port your device advertises for media. |
| An audio offer and answer have no usable codec in common | Enable a supported audio codec on both sides and check the next offer and answer. |
| Fax fails when switching to T.38 | Match the Telnyx fax settings to the call direction and the side initiating the switch. |
| B3 or an encryption mismatch appears | Compare the media profile and encryption parameters on the affected call leg with the connection policy. |

A `200 OK` to an `INVITE` followed by a `BYE` is a different sequence from a `488` response to that `INVITE`. If a `Reason` header shows Q.850 cause 88, it reports an incompatible destination. Use the actual exchange to identify the mismatch.

---

## Check the advertised media address

For a standard SIP trunk over the public internet, your endpoint should advertise a reachable IPv4 media address. Check the SDP connection line (`c=`) for the affected media stream and the media port in the `m=` line.

```text
c=IN IP4 10.10.10.10
c=IN IP6 2001:db8::1
```

The first example advertises a private IPv4 address. If your device is behind NAT, configure it to advertise the public media address and ensure your firewall permits media from the [Telnyx media IP ranges](https://sip.telnyx.com/#media).

The second example uses IPv6. For the standard SIP trunk case described in [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes), configure the endpoint to advertise IPv4 for media.

---

## Check for a shared audio codec

- **Outbound calls to Telnyx.** Check the audio codecs your device offers in the `INVITE` against the [Telnyx supported codecs](https://sip.telnyx.com/#codecs).

- **Inbound calls from Telnyx.** Check that your endpoint’s SDP answer accepts at least one audio codec from Telnyx’s offer. In the case where Telnyx sends an offer in its `INVITE`, compare it with the SDP answer your endpoint returns.

For example, if the offer includes PCMU (G.711 μ-law) and PCMA (G.711 A-law), an endpoint offering only G.729 has no usable audio codec in common for that exchange. Configure a codec both sides support and confirm it is present in the next offer and answer. The `telephone-event` format carries DTMF digits.

---

## Check T.38 fax settings

### Inbound fax to a Telnyx number

If your equipment requests T.38 after Telnyx delivers the call, check the settings for the called number.

1. Edit the phone number in Mission Control, open **Voice**, and find **Advanced**.

2. Select **Enable T.38 FAX Gateway**, save the number settings, and retry the fax call.

![Enable T.38 FAX Gateway on the number’s Voice tab](_images/sip-guide-number-t38-fax-gateway.png)

### Outbound fax from your SIP connection

If your equipment initiates the switch to T.38, open the SIP connection’s **Outbound** settings. Set **T.38 fax re-invite Initiated By** to **Customer**, save, and retry. Choose the setting that matches the device or service that initiates the switch. See the [Telnyx fax settings reference](https://sip.telnyx.com/#fax) for the other options.

![T.38 fax re-invite Initiated By set to Customer on the connection’s Outbound tab](_images/sip-guide-outbound-t38-fax.png)

---

## Check SRTP and media encryption

For standard SIP connections, check **Configuration → General → Encrypted media** in Mission Control and compare it with the endpoint’s media configuration.

| Call direction | What to compare |
|---|---|
| **Outbound, your endpoint → Telnyx** | Inspect the SDP in your outbound `INVITE`. When your connection requires SRTP, configure the endpoint to offer supported encryption. Telnyx can accept a compatible outbound SRTP offer even when you haven’t explicitly enabled SRTP in Mission Control. |
| **Inbound, Telnyx → your endpoint** | Inspect the SDP in the `INVITE` Telnyx sends and the SDP your endpoint returns. If Telnyx offers SRTP, configure your endpoint to answer with compatible encryption. If Telnyx offers plain RTP, check why the endpoint is answering with SRTP and align its response with the offer and your intended policy. |

If diagnostics report **B3 (488 Media Encryption Required)**, the offered media encryption does not match the connection policy. Check for missing required crypto, invalid or unsupported crypto, or an offer the policy disallows. For SDES, compare the secure media profile and the crypto suites in the `a=crypto` attributes. Redact the key material from every `a=crypto` line before sharing SDP.

See [TLS and SRTP](https://support.telnyx.com/en/articles/4404575-tls-and-srtp) for the supported suites. For SIP Attach, check the separate [media encryption settings for calls from Telnyx to your PBX](https://support.telnyx.com/en/articles/14805261-how-to-configure-sip-attach-using-a-uac-connection#secure-media).

---

## If the issue continues

Send Telnyx Support the SIP Call-ID for the affected leg, the call direction, the test time with its time zone, the failing SIP method and `CSeq`, and the final response. Include any Telnyx identifier or Q.850 cause you saw, and redact sensitive fields from any trace you share.

- [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes)

- [Audio and Codecs](https://support.telnyx.com/en/articles/3192298-audio-and-codecs)

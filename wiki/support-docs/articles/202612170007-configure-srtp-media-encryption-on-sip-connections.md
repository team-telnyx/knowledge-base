---
title: "Configuring SRTP Media Encryption on SIP Connections"
summary: "Use Secure Real-time Transport Protocol (SRTP) to encrypt audio between your SIP endpoint and Telnyx. This guide covers Credentials, IP Address, and FQDN SIP Connections. For other connection types, see SIP Attach (UAC) or Microsoft Teams Direct Routing."
sources:
- url: "https://support.telnyx.com/en/articles/202612170007-configure-srtp-media-encryption-on-sip-connections"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170007-configure-srtp-media-encryption-on-sip-connections.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170007-configure-srtp-media-encryption-on-sip-connections.md -->

# Configuring SRTP Media Encryption on SIP Connections

Use Secure Real-time Transport Protocol (SRTP) to encrypt audio between your SIP endpoint and Telnyx. This guide covers Credentials, IP Address, and FQDN SIP Connections. For other connection types, see [SIP Attach (UAC)](https://support.telnyx.com/en/articles/14805261-how-to-configure-sip-attach-using-a-uac-connection) or [Microsoft Teams Direct Routing](https://support.telnyx.com/en/articles/5253876-configuring-telnyx-with-microsoft-teams-direct-routing).

## How SRTP and TLS work together

SRTP protects media on the leg between your endpoint and Telnyx. Other legs, including any public telephone network (PSTN) segment, have their own media security.

SDES is a keying method for SRTP that carries key material in the SDP body of SIP messages. Use SIP over TLS to protect that signaling. SRTP protects audio, and TLS protects SIP signaling.

## Configure Encrypted media in Mission Control

1. Open **Voice → SIP Trunking** and edit your SIP Connection.
2. On the **Configuration** tab, under **General**, find **Encrypted media**.
3. Select **SRTP Mandatory** to require encrypted media, then select **Save**. The other option is **Disabled**. This is a single connection setting.

![Encrypted media set to SRTP Mandatory in Mission Control](_images/sip-guide-encrypted-media-srtp-mandatory.png)

## Configure and verify your SIP endpoint

| Call direction | Who sends the initial INVITE | What to check |
| --- | --- | --- |
| **Inbound** | Telnyx sends it to your SIP endpoint. | With SRTP enabled, Telnyx offers SRTP in SDP. Configure your endpoint to answer with a compatible cipher suite. |
| **Outbound** | Your SIP endpoint sends it to Telnyx. | Configure your endpoint to offer a compatible SRTP cipher suite. Telnyx can accept that offer even when you haven’t explicitly enabled SRTP in the Portal. |

For inbound TLS on a **Credentials** connection, register your endpoint over TLS. For inbound TLS on **IP Address** and **FQDN** connections, set the inbound **SIP transport protocol** to **TLS**. For outbound TLS, configure your SIP endpoint to send calls over TLS.

![Inbound SIP transport protocol set to TLS in Mission Control](_images/sip-guide-inbound-sip-transport-tls.png)

Place an inbound and an outbound test call. Confirm the SDP offer and answer agree on SRTP and verify audio in both directions. See [TLS and SRTP](https://support.telnyx.com/en/articles/4404575-tls-and-srtp) for supported suites and signaling examples.

### Asterisk PJSIP example

On your Telnyx PJSIP endpoint, reference an existing TLS transport and set media encryption to SDES.

```ini
[my-telnyx-endpoint]
type=endpoint
transport=transport-tls
media_encryption=sdes
```

This excerpt assumes that `transport-tls` is an existing PJSIP transport configured with `protocol=tls`. Keep your endpoint’s existing authentication, routing, and codec settings. See [Asterisk PJSIP media encryption](https://docs.asterisk.org/Latest_API/API_Documentation/Module_Configuration/res_pjsip/#media_encryption).

## Troubleshoot media encryption

**B3 (488 Media Encryption Required)** indicates a mismatch between the media encryption offered and the connection’s security policy. Check for missing required crypto, crypto that is invalid or unsupported, or an encryption offer that the policy doesn’t allow. Inspect the SDP offer and any SDP answer to diagnose the mismatch. Q.850 cause 88 alone doesn’t identify an SRTP problem. See [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes) for the B3 reference.

In an SDES trace, look for the secure media profile and the `a=crypto` attribute. The attribute identifies the cipher suite and carries key material. Redact the key material from every `a=crypto` line before you share a trace.

```text
m=audio 12345 RTP/SAVP 0 8
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:[REDACTED]
```

When both messages contain SDP, confirm that the selected cipher suite was offered and is supported by your endpoint. Use [Telnyx Debugging Tools](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools) to inspect the SIP exchange.

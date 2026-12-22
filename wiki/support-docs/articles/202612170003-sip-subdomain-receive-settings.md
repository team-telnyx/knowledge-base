---
title: "SIP Subdomain Receive Settings"
summary: "A SIP subdomain lets callers reach your connection at a SIP URI such as sip:user@your-subdomain.sip.telnyx.com. Use Receive SIP Subdomain calls to choose which sources can call that address."
sources:
- url: "https://support.telnyx.com/en/articles/202612170003-sip-subdomain-receive-settings"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170003-sip-subdomain-receive-settings.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170003-sip-subdomain-receive-settings.md -->

# SIP Subdomain Receive Settings

A SIP subdomain lets callers reach your connection at a SIP URI such as `sip:user@your-subdomain.sip.telnyx.com`. Use **Receive SIP Subdomain calls** to choose which sources can call that address.

---

## Choose who can call your SIP subdomain

| Portal option | Who can call |
| --- | --- |
| **Only My Connections** | SIP Connections on your Telnyx account. Choose this for private, same-account routing. |
| **From Anyone** | Callers from your own account, other Telnyx accounts, and external SIP networks, subject to applicable call screening. Choose this when external inbound calls are part of your setup. |

---

## Set the receive policy

1. In Mission Control, go to **Voice → SIP Trunking** and open the IP Address or FQDN connection that owns the subdomain.

2. On **Authentication and routing**, find **SIP subdomain** and **Receive SIP Subdomain calls** under **Inbound calls routing**.

3. Select **Only My Connections** or **From Anyone**, then save.

   ![Receive SIP Subdomain calls offers From Anyone and Only My Connections](_images/sip-guide-sip-subdomain-receive.png)

4. Test a new call from a source you intend to allow. For a private subdomain, also test from outside your account to verify the restriction.

- **SIP Attach (UAC)** uses the internal UAC settings. See [Configure SIP Attach](https://support.telnyx.com/en/articles/14805261-how-to-configure-sip-attach-using-a-uac-connection).

- **Credentials** connections reached at their username SIP URI use **Receive SIP URI Calls**. See [SIP URI Calling](https://support.telnyx.com/en/articles/2925713-sip-uri-calling).

- **MS Teams Direct Routing SBC** uses an automatically generated subdomain. See [Configure Microsoft Teams Direct Routing](https://support.telnyx.com/en/articles/5253876-configuring-telnyx-with-microsoft-teams-direct-routing).

### Set the receive policy with the API

For an IP Address or FQDN connection, send a `PATCH` to `/v2/ip_connections/{id}` or `/v2/fqdn_connections/{id}`, respectively. Set `inbound.sip_subdomain_receive_settings` to `only_my_connections` or `from_anyone`.

```json
{
  "inbound": {
    "sip_subdomain_receive_settings": "only_my_connections"
  }
}
```

---

## Troubleshoot D31

**D31 (403 Invalid SIP Subdomain Receive Settings)** indicates that the destination subdomain restricts calls to its own account's connections and the call did not satisfy that restriction.

1. Check the destination SIP URI. Open the connection that owns that subdomain and verify its saved receive policy.

2. With **Only My Connections**, verify that Telnyx recognizes the call as originating from a SIP Connection on the same account. If external callers should reach the subdomain, choose **From Anyone**, then test from the intended source.

3. If both connections should be on the same account and D31 persists, capture a new test call in the [Telnyx debugging tools](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools) and share the Call-ID and timestamp with Telnyx Support.

If your routing design uses a phone number, verify that the number is assigned to the intended connection and test the number separately.

### Check the rejection identifier

| Identifier | What to check |
| --- | --- |
| **D31** | The destination SIP subdomain receive policy. |
| **D30** | The destination's SIP URI calling preference. |
| **D52** | The destination's inbound call screening policy. |
| **D62** | The destination's STIR/SHAKEN certificate-blocking policy. |

See [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes) for details.

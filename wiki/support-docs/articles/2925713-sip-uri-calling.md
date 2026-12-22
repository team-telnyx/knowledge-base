---
title: "SIP URI Calling"
summary: "This article demonstrates SIP URI functionality for making inbound calls to SIP Connection. See Telnyx guidance and requirements."
sources:
- url: "https://support.telnyx.com/en/articles/2925713-sip-uri-calling"
updated_at: 2026-07-08T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--2925713-sip-uri-calling.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--2925713-sip-uri-calling.md -->

# SIP URI Calling

This article demonstrates SIP URI functionality for making inbound calls to SIP Connection. See Telnyx guidance and requirements.




## **What is SIP URI Calling?**

This feature allows you to receive inbound calls directly to your SIP URI on connections using "credential auth". When SIP URI calling is enabled, callers can reach you by dialing your connection's username, removing the need for a phone number.

To use this feature, you'll need a SIP device or softphone registered with the credentials set on the connection. SIP URI calling is disabled by default and can be enabled per connection.

**How to enable SIP URI Calling**

1. From the Telnyx portal, navigate to **Voice Suite → SIP Trunking**.
2. From the **SIP Connections** list, click the **edit** icon next to the connection you want to configure.
3. Open the **Authentication and routing** tab.
4. Under **Receive SIP URI calls**, select your preferred option from the dropdown (e.g., *From anyone* or *Only from my Connections*). *[Screenshot 2: Authentication and routing tab]*

**Note:** This setting was previously located under the **Inbound** tab but has since moved to **Authentication and routing**.
​

![](_images/a4daae8b3dd19439.png)

![](_images/70ea19cb17e27ef5.png)

**Choosing who can call your SIP URI**

You can control who is allowed to call your SIP URI directly by selecting one of the following options:

1. **From Anyone (unrestricted)** — Allows calls from other Telnyx accounts as well as anyone on the public internet. With this option selected, anyone who knows your SIP URI (`your-username@sip.telnyx.com`) can reach your SIP endpoint.
2. **Only from my SIP Connections (internal)** — Restricts inbound calls to those originating from connections on the same Telnyx account.

This setting can also be configured through the Telnyx API by [updating the credential connection](https://developers.telnyx.com/api-reference/credential-connections/update-a-credential-connection):

```
PATCH https://api.telnyx.com/v2/credential_connections/{id}
```

Set the `sip_uri_calling_preference` field to one of: `"disabled"`, `"unrestricted"`, or `"internal"`.

---

**Billing for SIP URI Calls**

* SIP URI calls are billed at **$0.002 per minute**, charged to the owner of the connection that receives the call. This rate applies to any call originating from a source that Telnyx cannot identify.
* If the source matches a Telnyx SIP Connection, the call is treated as an **On-Net call** and billed according to your Telnyx rate deck.
* As a fraud-prevention measure against number spoofing, only SIP usernames beginning with a **non-numeric character** are considered valid.

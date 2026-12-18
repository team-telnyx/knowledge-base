---
title: "SIP Connection Enable/Disable"
summary: "Set a SIP Connection to Inactive to pause new inbound and outbound calls through it. Set it back to Active to resume service with its saved configuration."
sources:
- url: "https://support.telnyx.com/en/articles/202612170002-enable-or-disable-a-sip-connection"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170002-enable-or-disable-a-sip-connection.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170002-enable-or-disable-a-sip-connection.md -->

# SIP Connection Enable/Disable

Set a SIP Connection to **Inactive** to pause new inbound and outbound calls through it. Set it back to **Active** to resume service with its saved configuration.

This is useful when taking a PBX offline for maintenance or isolating a connection during an incident.

---

## Change the status in Mission Control

1. Open **Voice → SIP Trunking** and edit the SIP Connection.

2. On the **Configuration** tab, find **Status** under **General**.

3. Select **Inactive** to pause new calls or **Active** to resume them.

   ![Configuration tab showing the Status toggle beside Connection Name under General](_images/sip-guide-sip-status-overview.png)

4. Select **Save**, then verify the saved status. After reactivation, place a new test call in each direction the connection serves.

For maintenance, confirm the PBX or session border controller has drained its active calls before taking it offline. Verify this separately from the connection status.

---

## Change the status with the API

Send a `PATCH` request for the connection type with `{"active": false}` to disable it or `{"active": true}` to enable it.

| Connection type | Update path |
| --- | --- |
| Credentials | `/v2/credential_connections/{id}` |
| IP Address | `/v2/ip_connections/{id}` |
| FQDN | `/v2/fqdn_connections/{id}` |
| SIP Attach (UAC) | `/v2/uac_connections/{id}` |

For example, to disable an IP Address connection:

```bash
curl -X PATCH "https://api.telnyx.com/v2/ip_connections/${CONNECTION_ID}" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"active": false}'
```

Check the returned `active` value to confirm the saved setting. For SIP Attach registration changes, see [Configure SIP Attach using a UAC Connection](https://support.telnyx.com/en/articles/14805261-how-to-configure-sip-attach-using-a-uac-connection).

---

## Troubleshoot calls after a status change

Use the Telnyx identifier in the SIP response or call diagnostics to locate the setting.

| Identifier | What to check |
| --- | --- |
| **D16** | The originating SIP Connection is inactive. Verify its saved status. |
| **D18** | The destination SIP Connection is inactive. Verify the number's connection assignment and that connection's status. |
| **D15** | The Outbound Voice Profile is inactive. Check the profile assigned to the originating connection. This is an outbound control. |
| **D17** or **D19** | An account is inactive or blocked. Check the account's status and contact Telnyx Support if needed. |

- **New calls still arrive after deactivation.** Check the dialed number's connection assignment and confirm the call is new. Inspect the call in the [Telnyx debugging tools](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools).

- **Calls still fail after reactivation.** Refresh the Portal, confirm the saved status, and check the identifier on a new attempt. For a registered endpoint, also verify registration.

- **The status won't save.** Check that your Portal role or API key can update the connection. Capture the save error if you need to contact Support.

See [Telnyx SIP Response Codes](https://support.telnyx.com/en/articles/4409457-telnyx-sip-response-codes) and [More About Outbound Voice Profiles](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles).

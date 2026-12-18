---
title: "Choose a SIP connection type"
summary: "Choose a connection based on how your phone system receives calls and how it identifies itself when it sends them."
sources:
- url: "https://support.telnyx.com/en/articles/202612170001-choose-a-sip-connection-type"
updated_at: 2026-12-17T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--202612170001-choose-a-sip-connection-type.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--202612170001-choose-a-sip-connection-type.md -->

# Choose a SIP connection type

Choose a connection based on how your phone system receives calls and how it identifies itself when it sends them.

If you want callers on your PBX to reach a Telnyx application by dialing an extension, choose **UAC (User Agent Client)** for SIP Attach.

| Choose | Use it when… |
| --- | --- |
| **Credentials** | Your SIP phone or PBX registers with Telnyx using a username and password. |
| **IP Address** | Your PBX sends and receives calls through a fixed public IP. |
| **FQDN** | Incoming calls go to your hostname. Outgoing calls use credentials or a fixed IP. |
| **UAC (User Agent Client)** | Telnyx registers as an extension on your PBX. |
| **MS Teams Direct Routing SBC** | Your Teams users need to make and receive external calls. Follow the [Microsoft Teams Direct Routing guide](https://support.telnyx.com/en/articles/5253876-configuring-telnyx-with-microsoft-teams-direct-routing). |

In Mission Control, go to **Voice → SIP Trunking → Create SIP Connection**, enter a name, and choose your connection type.

![Credentials, IP Address, and FQDN tiles in Create SIP Connection](_images/sip-guide-connection-types.png)

For **Credentials**, **IP Address**, or **FQDN**, assign a Telnyx number to the connection to receive calls to that number.

To place outbound calls through Telnyx, associate the connection with an **Outbound Voice Profile** and configure your device to send calls to the [Telnyx SIP server for your region](https://sip.telnyx.com/#signaling-addresses).

---

## Credentials — register a phone or PBX with Telnyx

1. In **Authentication and routing**, find the connection’s SIP username and password.

2. Enter the username and password on your phone or PBX.

3. Set the device’s registrar to `sip.telnyx.com` for the US region. For another region, use the corresponding hostname in the [Telnyx SIP server list](https://sip.telnyx.com/#signaling-addresses).

4. Enable registration on the device.

**Test incoming calls.** Call your assigned Telnyx number. The registered device should ring.

**Test outgoing calls.** Place a call from the device. It uses the same credentials to authenticate the call.

---

## IP Address — connect through a fixed public IP

Use this when your PBX has a stable public address.

In **Authentication and routing → IP Addresses**, select **Add IP**. Enter the public IP and port where the PBX receives SIP calls.

The example uses `203.0.113.10` and port `5060`. Use your own address and listening port.

![Add IP Address dialog with example public IP 203.0.113.10 and port 5060](_images/sip-guide-add-ip-address.png)

Call your assigned number to check delivery to that address.

For the outbound test, place a call from the PBX and check that it sends SIP traffic from the public IP on the connection.

If several connections share an IP, see [IP authentication with X-Telnyx-Token](https://support.telnyx.com/en/articles/4860170-ip-authentication-with-x-telnyx-token).

---

## FQDN — receive calls at a hostname

Use this when you manage a hostname for your phone system.

In **Authentication and routing → FQDNs**, select **Add FQDN**. For example, if you use a DNS A record for `voice.example.com`, select **A** and enter your hostname and SIP listening port.

Call your assigned number to check that the system reached through that hostname rings.

![Add FQDN dialog showing an A record, example hostname voice.example.com, and port 5060](_images/sip-guide-add-fqdn.png)

Under **Outbound calls authentication**, choose how your system identifies itself when it sends calls to Telnyx.

### Outbound authentication with Credentials

Choose this if your phone system can authenticate outgoing calls with a SIP username and password. Configure its outbound trunk with the credentials from this connection.

![FQDN outbound authentication with Credentials selected](_images/sip-guide-fqdn-outbound-credentials.png)

---

### Outbound authentication with IP Addresses

Choose this if outgoing calls come from a fixed public IP.

Select **Add IP** and enter the public source IP your system uses to reach Telnyx. It can differ from the address your inbound hostname resolves to.

![FQDN outbound authentication with IP Addresses selected](_images/sip-guide-fqdn-outbound-ip-addresses.png)

Place a call from your system to test the outbound method you selected.

---

## UAC (SIP Attach) — register Telnyx as a PBX extension

Use this when people on your PBX should be able to dial an extension to reach a Telnyx application, such as a voice assistant. Your PBX provides the extension and Telnyx registers to it.

1. Create a SIP extension on your PBX. In **External UAC** settings, enter that extension’s SIP credentials, the PBX proxy address, and the transport your PBX accepts.

2. In **Internal UAC** settings, enter the application's SIP address in **Internal SIP URI**. Use the format `<extension>@<applicationFQDN>.sip.telnyx.com` and omit the `sip:` prefix.

3. Check **SIP registration status** and make sure your PBX routes the extension to the contact Telnyx registered.

**Test the extension.** Dial the extension from another PBX phone. The Telnyx application should answer. This internal test uses the extension and does not require a Telnyx phone number.

For regional firewall requirements and the complete setup, see [How to configure SIP Attach using a UAC connection](https://support.telnyx.com/en/articles/14805261-how-to-configure-sip-attach-using-a-uac-connection).

---

## If a test call fails

- **Calls to a Telnyx number fail.** Check the number assignment and the incoming destination for your connection type. For Credentials, check the device’s registration. For IP Address or FQDN, check the destination address and port.

- **Calls from your phone system to an external number fail.** Check the Outbound Voice Profile and the credentials or public source IP your system used. See [Troubleshooting Call Completion](https://support.telnyx.com/en/articles/5025298-troubleshooting-call-completion).

- **Calls to a SIP Attach extension fail.** If the extension shows a registration failure, check the PBX proxy, credentials, and transport. If it shows as registered, check that **Internal SIP URI** points to the application you want to reach.

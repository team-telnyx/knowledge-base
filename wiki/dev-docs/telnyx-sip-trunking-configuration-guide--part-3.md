---
title: Telnyx SIP Trunking Configuration Guide
summary: A comprehensive reference for configuring, securing, routing, and troubleshooting
  Telnyx SIP trunks including FQDN connections, TLS/SRTP, IP whitelisting, STUN/TURN,
  media routing, failover, GPT-Live and LiveKit integrations, and SIP response codes.
sources:
- url: https://developers.telnyx.com/docs/voice/sip-trunking/gpt-live-configuration-guide
- url: https://developers.telnyx.com/docs/voice/sip-trunking/livekit-configuration-guide
- url: https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/ip-whitelisting
- url: https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/stun-turn-servers
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/anchorsite-configuration
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/failover-and-retries
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/round-robin-routing
- url: https://developers.telnyx.com/docs/voice/sip-trunking/tls-requirements
- url: https://developers.telnyx.com/docs/voice/sip-trunking/troubleshooting/response-codes
updated_at: 2026-12-15T16:24:05Z
---

# Telnyx SIP Trunking Configuration Guide

*Part 3 of 3 — see also: [Part 1](telnyx-sip-trunking-configuration-guide--part-1.md), [Part 2](telnyx-sip-trunking-configuration-guide--part-2.md)*

A comprehensive reference for configuring, securing, routing, and troubleshooting Telnyx SIP trunks including FQDN connections, TLS/SRTP, IP whitelisting, STUN/TURN, media routing, failover, GPT-Live and LiveKit integrations, and SIP response codes.

## Troubleshooting Checklist

Before calling, verify:

1. The FQDN, port (5061), TLS, and mandatory SRTP are configured on the Telnyx SIP connection.
2. The voice-capable Telnyx number is assigned to the correct SIP connection.
3. For GPT-Live: the number's **Translated Number** is set to the OpenAI project ID, and the `live.transport.incoming` webhook is subscribed and reachable at `/webhooks/openai`.
4. The SIP destination follows the correct pattern (e.g., `sip:proj_PROJECT_ID@sip.api.openai.com:5061;transport=tls`).
5. Firewall allows inbound TLS (5061) and RTP media (16384-32768).
6. For GPT-Live: accept the session **before** attaching the sideband WebSocket. Send `session.commentary.append` for greetings—not `session.start`.
7. Use Telnyx SIP call diagnostics and the SIP Call Flow Tool under **Reporting > Debugging** to inspect Request-URI, SIP responses, SDP offer/answer, negotiated codec, SRTP, packet loss, and jitter. Redact credentials and SDP inline SRTP keys before sharing traces.

For GPT-Live `session_id_not_found` errors: confirm the API key, webhook, and SIP destination all use the same OpenAI project. Preserve `data.session_id` unchanged—do not substitute the SIP Call-ID.

## References

- [OpenAI GPT-Live SIP contract](https://developers.openai.com/api/docs/guides/voice-sip?api=live)
- [OpenAI session acceptance reference](https://developers.openai.com/api/reference/python/resources/live/subresources/sessions/methods/accept)
- [LiveKit SIP configuration](https://docs.livekit.io/sip/)
- [sip.telnyx.com](https://sip.telnyx.com) for current SIP signaling addresses, media IP ranges, and regional FQDNs
- [Telnyx API Reference: IP Connections](https://api.telnyx.com/v2/ip_connections)

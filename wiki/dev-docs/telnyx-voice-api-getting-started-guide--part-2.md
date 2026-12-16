---
title: Telnyx Voice API Getting Started Guide
summary: A comprehensive guide to building voice applications with the Telnyx Voice
  API, covering account setup, authentication, webhook configuration, outbound calling,
  call recordings, event handling, and regional considerations for European deployments.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-fundamentals
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-services-in-europe
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-webhooks
updated_at: 2026-12-15T16:22:36Z
---

# Telnyx Voice API Getting Started Guide

*Part 2 of 2 — see also: [Part 1](telnyx-voice-api-getting-started-guide--part-1.md)*

A comprehensive guide to building voice applications with the Telnyx Voice API, covering account setup, authentication, webhook configuration, outbound calling, call recordings, event handling, and regional considerations for European deployments.

## Webhook Configuration

Webhooks are configured at three levels:
1. **Connection webhook config** — default URL and settings tied to a [Voice API connection](https://portal.telnyx.com/#/app/connections) in Mission Control.
2. **Custom webhook config** — per-command overrides via `webhook_url` and `webhook_url_method` in a call control command.
3. **Events webhook config** — route specific event types to different URLs.

You can also manage settings programmatically via the [Call Control Applications API](/api-reference/call-control-applications/list-call-control-applications) using [Create](/api-reference/call-control-applications/create-a-call-control-application) or [Update](/api-reference/call-control-applications/update-a-call-control-application).

| Parameter | Type | Description |
|-----------|------|-------------|
| `webhook_event_url` | String | Primary destination for webhook delivery |
| `webhook_event_failover_url` | String | Secondary URL used when the primary fails |
| `webhook_api_version` | String | Webhook format version (`"1"` or `"2"`) |
| `webhook_timeout_secs` | Integer | Seconds to wait before timing out (0–30, default: null) |

Webhooks use the POST method by default. Pass `webhook_url_method` as `GET` in a call control command to receive payloads as URL query parameters instead of a JSON body.

Delivery response codes:
- **2xx**: acknowledged.
- **3xx**: followed (up to 3 redirects).
- **408, 429**: retried.
- **Other 4xx**: not retried.
- **5xx**: retried.

## Recording Calls

Enable recording for Outbound Voice Profiles in the [Mission Control Portal](https://portal.telnyx.com/#/outbound-profiles/), or start recording programmatically via the [Start Recording API](/api-reference/call-commands/recording-start).

View and download recordings from the [Call Recordings page](https://portal.telnyx.com/#/voice/call-recordings).

![Record Outbound Calls](/assets/images/record-calls.png)

## Regional Considerations

For European deployments, use the regional endpoint `https://api.telnyx.eu` and set the application's AnchorSite® to a European location (Frankfurt, London, or Amsterdam) under application settings. Note that all conference participants and queue joins must be in the same region.

![Voice API services in Europe](/assets/images/voice_programmable-voice_voice-api-services-in-europe_portal-voice-application-settings-anchorsite-selection.png)

For the full list of regional endpoints and Data Locality, see [Regional Endpoints & the EU PoP](/docs/account-setup/regional-endpoints).

## Testing Your Setup

1. Ensure your webhook handler is running and publicly accessible.
2. Use the API to make an outbound call to your mobile phone.

### Common Issues and Solutions

| Issue | Solution |
|-------|--|
| Webhook not received | Verify URL is publicly accessible, check firewall rules. |
| Call immediately ends | Verify destination number and Voice API application configuration. |
| Authentication error | Verify API key is correct with proper permissions. |
| Number not working | Ensure your Telnyx phone number is assigned to your Voice API Application. |

## Debugging Deliveries

Use the [Webhook Deliveries API](/api-reference/webhooks/list-webhook-deliveries) to inspect delivery history, filtering by status, event type, and time range. Each delivery record includes the full payload, HTTP status codes, and request/response headers.

```bash
# List failed voice webhook deliveries from the last hour
curl -X GET "https://api.telnyx.com/v2/webhook_deliveries?filter[status][eq]=failed&filter[event_type]=call.initiated" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Best Practices

1. Return 2xx immediately — acknowledge receipt within a few seconds, then process asynchronously.
2. Implement idempotency — use the event `id` to deduplicate.
3. Verify signatures — validate `Telnyx-Signature-Ed25519`. See [Webhook signing](/docs/development/api-fundamentals/webhooks/receiving-webhooks#webhook-signing).
4. Use `command_id` — include it in call control commands to prevent duplicate command processing.
5. Monitor failures — track failed deliveries and configure a failover URL.

## Next Steps

- [Voice API Commands & Resources](/docs/voice/programmable-voice/voice-api-commands-and-resources)
- [Webhook Handling](/docs/voice/programmable-voice/receiving-webhooks)
- [Text-to-Speech](/docs/voice/programmable-voice/tts)
- [Speech-to-Text](/docs/voice/programmable-voice/speech-to-text)
- [AI Assistants](/docs/inference/ai-assistants/no-code-voice-assistant)
- [Answering Machine Detection](/docs/voice/programmable-voice/answering-machine-detection)
- [Media Streaming](/docs/voice/programmable-voice/media-streaming)
- [TeXML](/docs/voice/programmable-voice/texml-setup)

SDKs: [Node.js](/docs/development/sdk/node), [Python](/docs/development/sdk/python), [PHP](/docs/development/sdk/php), [Ruby](/docs/development/sdk/ruby), [Java](/docs/development/sdk/java), [JavaScript SDK](/docs/development/webrtc/js-sdk/tutorials/make-your-first-call), [iOS](/docs/development/webrtc/ios-sdk), [Android](/docs/development/webrtc/android-sdk), [Flutter](/docs/development/webrtc/flutter-sdk), [React Native](/docs/development/webrtc/react-native-sdk).

See [WebRTC fundamentals](/docs/voice/webrtc/fundamentals) for architecture and PSTN connection guidance.

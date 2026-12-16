---
title: Telnyx Software Development Kits
summary: Telnyx provides official server-side SDKs in TypeScript/Node.js, Python,
  Go, Java, Ruby, and PHP, all generated from the same public REST API definition.
  Install the SDK for your language, configure an API key as TELNYX_API_KEY, and use
  each language's resource map to call REST endpoints with typed models, pagination,
  retries, and structured errors.
sources:
- url: https://developers.telnyx.com/docs/development/sdk
- url: https://developers.telnyx.com/docs/development/sdk/golang
- url: https://developers.telnyx.com/docs/development/sdk/golang/advanced
- url: https://developers.telnyx.com/docs/development/sdk/golang/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/golang/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/golang/resource-map
- url: https://developers.telnyx.com/docs/development/sdk/golang/webhooks
- url: https://developers.telnyx.com/docs/development/sdk/java
- url: https://developers.telnyx.com/docs/development/sdk/java/advanced
- url: https://developers.telnyx.com/docs/development/sdk/java/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/java/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/java/resource-map
- url: https://developers.telnyx.com/docs/development/sdk/java/webhooks
- url: https://developers.telnyx.com/docs/development/sdk/node
- url: https://developers.telnyx.com/docs/development/sdk/node/advanced
updated_at: 2026-12-15T16:42:40Z
---

# Telnyx Software Development Kits

Telnyx provides official server-side SDKs in TypeScript/Node.js, Python, Go, Java, Ruby, and PHP, all generated from the same public REST API definition. Install the SDK for your language, configure an API key as TELNYX_API_KEY, and use each language's resource map to call REST endpoints with typed models, pagination, retries, and structured errors.

## Install an SDK

Telnyx publishes official server-side SDKs generated from the same public REST API definition. Install the package for your language:

| Language | Command | Package |
|---|---|---|
| TypeScript / Node.js | `npm install telnyx` | [telnyx on npm](https://www.npmjs.com/package/telnyx) |
| Python | `pip install telnyx` | [telnyx on PyPI](https://pypi.org/project/telnyx/) |
| Go | `go get github.com/team-telnyx/telnyx-go/v4` | [pkg.go.dev](https://pkg.go.dev/github.com/team-telnyx/telnyx-go/v4) |
| Java | add `com.telnyx.sdk:telnyx` | [Maven Central](https://central.sonatype.com/artifact/com.telnyx.sdk/telnyx) |
| Ruby | `bundle add telnyx` | — |
| PHP | `composer require telnyx/telnyx-php` | — |

## Authentication and verification

Create an [API key](Create API Keys) and export it as an environment variable:

```bash
export TELNYX_API_KEY="sk-..."
```

Then run the read-only `GET /balance` method to verify authentication. Each [resource map](Go SDK Resource Map) maps SDK methods to their underlying REST operations.

## Coverage and release cadence

SDK releases follow REST API changes at different times. Before adopting a newly released endpoint or field:

1. Update to the current package release.
2. Confirm the generated method and model in the language resource map.
3. Use direct HTTP when an API capability is available before the matching SDK release.

## SDK, CLI, or direct HTTP

| Interface | Use for |
|---|---|
| SDK | Application integrations requiring typed models, pagination, retries, and structured errors |
| Telnyx CLI | Shell workflows and automation |
| Direct HTTP | Endpoint tests, unsupported runtimes, or API capabilities not yet in an SDK release |

The [API reference](https://developers.telnyx.com/internal/pages/api-reference-overview) provides endpoint schemas and runnable HTTP and SDK examples.

## Go SDK

The [telnyx-go](https://pkg.go.dev/github.com/team-telnyx/telnyx-go/v4) module provides a Go client generated from the same OpenAPI definition. It supports request fields and unions, response models, options, uploads, pagination, structured errors, configurable retry and timeout behavior, ED25519 webhook signature verification, language-specific logging, transport, raw responses, and custom requests.

- [Package and current version](https://pkg.go.dev/github.com/team-telnyx/telnyx-go/v4)
- [Release history](https://github.com/team-telnyx/telnyx-go/releases)
- [Source and issue tracker](https://github.com/team-telnyx/telnyx-go)

### Go webhooks

Telnyx signs every webhook delivery with an ED25519 signature in the `telnyx-signature-ed25519` and `telnyx-timestamp` headers. Copy your public key from the Mission Control Portal and expose it as `TELNYX_PUBLIC_KEY`; `telnyx.NewClient()` reads it automatically alongside `TELNYX_API_KEY`:

```bash
export TELNYX_PUBLIC_KEY="..."
```

Pass the raw request body and headers to `client.Webhooks.Unwrap()`:

```go
client := telnyx.NewClient()

http.HandleFunc("/webhooks/telnyx", func(w http.ResponseWriter, r *http.Request) {
    payload, _ := io.ReadAll(r.Body)
    event, err := client.Webhooks.Unwrap(payload, r.Header)
    if err != nil {
        w.WriteHeader(http.StatusBadRequest)
        return
    }
    log.Println(event.Data.EventType)
})
```

`Unwrap()` returns an error when the signature does not match. `client.Webhooks.Verify(payload, headers)` checks the signature without parsing. `client.Webhooks.UnsafeUnwrap(payload)` parses without verification — only use it for already-verified payloads or in tests.

### Go resource map

The Go SDK exposes 801 methods across 101 resource groups. Key resource groups include Access IP Addresses, Addresses, Balance, Fax Applications, Notifications, Rooms, AI Assistants, Calls, Storage, Messaging, and Wireless. See the Go SDK Resource Map for the complete mapping of methods to REST endpoints.

## Java SDK

The [telnyx](https://central.sonatype.com/artifact/com.telnyx.sdk/telnyx) package provides Java and Kotlin-compatible clients generated from the same OpenAPI definition. It supports immutable request and response models, file uploads, raw responses, pagination, structured errors, configurable retry and timeout behavior, ED25519 webhook signature verification, and language-specific logging, transport, and custom requests.

- [Package and current version](https://central.sonatype.com/artifact/com.telnyx.sdk/telnyx)
- [Release history](https://github.com/team-telnyx/telnyx-java/releases)
- [Source and issue tracker](https://github.com/team-telnyx/telnyx-java)

### Java webhooks

Set `TELNYX_PUBLIC_KEY` (or the `telnyx.publicKey` system property) — `TelnyxOkHttpClient.fromEnv()` reads it automatically:

```java
TelnyxClient client = TelnyxOkHttpClient.fromEnv();

Headers headers = Headers.builder().putAll(requestHeaders).build();
UnwrapWebhookEvent event = client.webhooks().unwrap(
    UnwrapWebhookParams.builder().body(body).headers(headers).build());
```

`unwrap()` throws `TelnyxWebhookException` when the signature does not match and `TelnyxInvalidDataException` when the payload cannot be parsed. `client.webhooks().unsafeUnwrap(body)` and the single-argument `unwrap(String body)` overload parse without verification — only use them for already-verified payloads or in tests.

### Java resource map

The Java SDK exposes 1,235 methods across 131 resource groups, covering the same product areas as Go plus additional OAuth, Enterprise/DIR, email, and WhatsApp resources. See the Java SDK Resource Map for the complete mapping.

## Node SDK

The [telnyx](https://www.npmjs.com/package/telnyx) package provides a typed TypeScript and Node.js client generated from the same OpenAPI definition. It supports request and response types, file uploads, automatic pagination, structured errors, configurable retry and timeout behavior, ED25519 webhook signature verification, and language-specific logging, transport, raw responses, and custom requests.

- [Package and current version](https://www.npmjs.com/package/telnyx)
- [Release history](https://github.com/team-telnyx/telnyx-node/releases)
- [Source and issue tracker](https://github.com/team-telnyx/telnyx-node)

See the Node SDK Resource Map for method-to-endpoint mappings.

## Get help

Report SDK defects in the corresponding GitHub repository:

- [telnyx-node](https://github.com/team-telnyx/telnyx-node) (TypeScript/Node.js)
- [telnyx-go](https://github.com/team-telnyx/telnyx-go) (Go)
- [telnyx-java](https://github.com/team-telnyx/telnyx-java) (Java)

For account or API behavior issues, contact [Telnyx Support](https://support.telnx.com). Include the SDK language, package version, affected resource or method, and a minimal reproduction with credentials removed.

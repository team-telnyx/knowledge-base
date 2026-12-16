---
title: Telnyx Multi-Language SDKs Overview
summary: A guide to the Telnyx official SDKs for Node.js, PHP, and Python, detailing
  installation, authentication, webhook verification via ED25519 signatures, and the
  scope of available resources across 130+ resource groups for voice, messaging, AI,
  and infrastructure products.
sources:
- url: https://developers.telnyx.com/docs/development/sdk/node/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/node/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/node/resource-map
- url: https://developers.telnyx.com/docs/development/sdk/node/webhooks
- url: https://developers.telnyx.com/docs/development/sdk/php
- url: https://developers.telnyx.com/docs/development/sdk/php/advanced
- url: https://developers.telnyx.com/docs/development/sdk/php/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/php/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/php/resource-map
- url: https://developers.telnyx.com/docs/development/sdk/php/webhooks
- url: https://developers.telnyx.com/docs/development/sdk/python
- url: https://developers.telnyx.com/docs/development/sdk/python/advanced
- url: https://developers.telnyx.com/docs/development/sdk/python/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/python/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/python/resource-map
updated_at: 2026-12-15T16:43:28Z
---

# Telnyx Multi-Language SDKs Overview

A guide to the Telnyx official SDKs for Node.js, PHP, and Python, detailing installation, authentication, webhook verification via ED25519 signatures, and the scope of available resources across 130+ resource groups for voice, messaging, AI, and infrastructure products.

## SDK Overview and Availability

The Telnyx platform provides official software development kits (SDKs) for three primary languages: **Node.js**, **PHP**, and **Python**. All SDKs are generated from the same OpenAPI definition as the [Telnyx API Reference](https://developers.telnyx.com/docs/api-reference), ensuring consistency in resource modeling and error handling. The SDKs expose over 1,200 methods across 130+ resource groups, covering products such as Voice, Messaging, AI, Compute, Storage, and Wireless.

Key capabilities across all SDKs include:
- **Typed Models:** Structured value objects, nested parameters, and file upload support.
- **Pagination:** Consistent handling of list endpoints.
- **Error Handling:** Structured error classes with configurable retry and timeout behavior.
- **Webhooks:** Built-in ED25519 signature verification and event parsing.
- **Configuration:** Language-specific options for logging, transport, raw responses, and custom requests.

## Installation and Authentication

Authentication is handled via the `TELNYX_API_KEY` environment variable. Webhook verification additionally requires the `TELNYX_PUBLIC_KEY`.

### Node.js
Install the `telnyx` package via npm:
```bash
npm install telnyx
```
Initialize the client by importing the library. The client automatically reads environment variables for credentials.

### PHP
Install the `telnyx/telnyx-php` package via Composer:
```bash
composer require telnyx/telnyx-php
```
Include the autoloader and instantiate the `Telnyx\Client` class.

### Python
Install the `telnyx` package via pip. The package provides both synchronous and asynchronous clients:
```bash
pip install telnyx
```
Import the client class to begin making requests.

## Webhook Verification

Telnyx signs every webhook delivery with an **ED25519** signature, transmitted in the `telnyx-signature-ed25519` and `telnyx-timestamp` headers. The SDKs provide helpers to verify these signatures and parse the payload into a typed event object.

To verify webhooks:
1. Copy your public key from the Mission Control Portal.
2. Export it as the `TELNYX_PUBLIC_KEY` environment variable.
3. Use the SDK's webhook helper (e.g., `client.webhooks.unwrap()` in Node.js, `$client->webhooks->unwrap()` in PHP) passing the raw request body and headers.

*Note:* The raw request body must be read as text before the framework parses it to ensure signature integrity. If verification fails, the SDK throws an exception (e.g., `WebhookException` in PHP). For testing or pre-verified payloads, an `unsafeUnwrap` method is available to skip signature checking.

## Resource Coverage

The SDKs provide comprehensive access to Telnyx resources. Method naming conventions vary by language but follow a resource-oriented pattern:

| Language | Convention | Example |
| :--- | :--- | :--- |
| **Node.js** | Dot notation | `client.phoneNumbers.list()` |
| **PHP** | Arrow notation | `$client->phoneNumbers->list()` |
| **Python** | Dot notation (snake_case) | `client.phone_numbers.list()` |

### Key Product Areas
- **Fundamentals:** Access IPs, addresses, billing groups, invoices, and managed accounts.
- **AI:** Assistants, conversations, embeddings, clusters, and OpenAI-compatible endpoints.
- **Voice:** Call control, conferences, text-to-speech, speech-to-text, and voice cloning.
- **Messaging:** SMS, MMS, WhatsApp, RCS, Email, and 10DLC registration.
- **Numbers:** Phone number search, orders, porting, and verification.
- **Compute & Storage:** Networks, virtual cross-connects, buckets, and migrations.
- **Wireless:** SIM cards, eSIMs, and private wireless gateways.

## Source References

For exhaustive method listings and specific endpoint details, refer to the language-specific resource maps:
- [Node.js Resource Map](https://developers.telnyx.com/docs/development/sdk/node/resource-map)
- [PHP Resource Map](https://developers.telnyx.com/docs/development/sdk/php/resource-map)
- [Python Resource Map](https://developers.telnyx.com/docs/development/sdk/python/resource-map)

Check the respective package registries (npm, Packagist, PyPI) for the latest versions and release histories.

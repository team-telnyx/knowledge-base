---
title: 'Telnyx IAM How It Works: Core Concepts and Examples'
summary: Telnyx Identity and Access Management (IAM) evaluates every API request by
  checking who is acting, what action they want, which resource and project are involved,
  and the request context such as source IP or auth method. Checks run in a fixed
  order at the edge and the first refusal answers the request, so a denied request
  never reaches the product.
sources:
- url: https://developers.telnyx.com/docs/iam/how-it-works
- url: https://developers.telnyx.com/docs/iam/how-it-works/okta-group
- url: https://developers.telnyx.com/docs/iam/how-it-works/service-account
updated_at: 2026-12-15T16:03:36Z
---

# Telnyx IAM How It Works: Core Concepts and Examples

*Part 2 of 2 — see also: [Part 1](telnyx-iam-how-it-works-core-concepts-and-examples--part-1.md)*

Telnyx Identity and Access Management (IAM) evaluates every API request by checking who is acting, what action they want, which resource and project are involved, and the request context such as source IP or auth method. Checks run in a fixed order at the edge and the first refusal answers the request, so a denied request never reaches the product.

## Outside IAM

IAM leaves some things to other systems on purpose.

- **Product credentials.** SIP credentials, WebRTC tokens, Cloud Storage access keys, and Edge Compute bindings stay with their products.
- **Webhooks.** IAM governs requests to Telnyx. Webhooks Telnyx sends are [signed separately](https://developers.telnyx.com/docs/development/api-fundamentals/webhooks/receiving-webhooks).
- **Entitlement and billing.** What an organization can buy or use is set by its [account level](https://developers.telnyx.com/docs/account-setup/levels-and-capabilities), and billing ownership does not change.
- **Configuration rules.** A role allows or denies actions. It does not inspect what a request sets, such as a number's country.
- **Assuming identities.** Nobody signs in as a role, and nobody works as another person. A manager works in a [managed organization](https://developers.telnyx.com/docs/iam/access/delegations) as themselves.

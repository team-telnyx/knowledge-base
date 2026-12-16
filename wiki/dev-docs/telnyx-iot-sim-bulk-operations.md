---
title: Telnyx IoT SIM Bulk Operations
summary: One-time asynchronous actions on explicit lists of SIM IDs for bulk enabling/disabling
  voice, setting public IPs, and validating registration codes before registration.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/bulk-sim-actions
updated_at: 2026-12-15T16:11:12Z
---

# Telnyx IoT SIM Bulk Operations

One-time asynchronous actions on explicit lists of SIM IDs for bulk enabling/disabling voice, setting public IPs, and validating registration codes before registration.

## Overview

Bulk operations let you perform one-time actions across an explicit list of SIM IDs. Unlike [Groups](/docs/iot-sim/sim-card-groups), which apply ongoing policies to current and future SIMs, bulk actions do not persist.

## Bulk Actions

All bulk actions are asynchronous: submit a list of SIM IDs, receive an action ID, and poll for status.

- [Bulk Enable Voice](https://developers.telnyx.com/api-reference/sim-cards/request-bulk-enabling-voice-on-sim-cards)
- [Bulk Disable Voice](https://developers.telnyx.com/api-reference/sim-cards/request-bulk-disabling-voice-on-sim-cards)
- [Bulk Set Public IPs](https://developers.telnyx.com/api-reference/sim-cards/request-bulk-setting-sim-card-public-ips)
- [Validate Registration Codes](https://developers.telnyx.com/api-reference/sim-cards/validate-sim-cards-registration-codes)

## Tracking Progress

Monitor progress via the [List Bulk SIM Card Actions](https://developers.telnyx.com/api-reference/sim-card-actions/list-bulk-sim-card-actions) endpoint. Per-SIM results are included — some may succeed while others fail.

## Validating Registration Codes

For bulk registration, validate codes first using the validation endpoint. This dry-run catches typos and invalid codes before committing to a large batch.

---
title: Telnyx Porting Orders Guide
summary: Comprehensive guide to porting phone numbers to and from Telnyx, covering
  port-in and port-out workflows, FOC dates, on-demand activations, messaging, bundles,
  extensions, blocks, notifications, and API error handling.
sources:
- url: https://developers.telnyx.com/docs/numbers/porting/allowed-foc-dates
- url: https://developers.telnyx.com/docs/numbers/porting/api-errors
- url: https://developers.telnyx.com/docs/numbers/porting/bundles-porting
- url: https://developers.telnyx.com/docs/numbers/porting/cancel-port-order
- url: https://developers.telnyx.com/docs/numbers/porting/extensions
- url: https://developers.telnyx.com/docs/numbers/porting/getting-started
- url: https://developers.telnyx.com/docs/numbers/porting/messaging-porting
- url: https://developers.telnyx.com/docs/numbers/porting/on-demand-activations
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-blocks
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-events
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-notifications
- url: https://developers.telnyx.com/docs/numbers/porting/port-in-requirements
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-events
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-notifications
- url: https://developers.telnyx.com/docs/numbers/porting/port-out-quickstart
updated_at: 2026-12-15T16:20:12Z
---

# Telnyx Porting Orders Guide

*Part 2 of 3 — see also: [Part 1](telnyx-porting-orders-guide--part-1.md), [Part 3](telnyx-porting-orders-guide--part-3.md)*

Comprehensive guide to porting phone numbers to and from Telnyx, covering port-in and port-out workflows, FOC dates, on-demand activations, messaging, bundles, extensions, blocks, notifications, and API error handling.

## Bundles with Porting

Bundle pre-configuration associates [bundles](https://support.telnyx.com/en/articles/8340760-bundles-bundle-pricing) with phone numbers on a porting order before those numbers are active at Telnyx. Bundles are applied automatically upon port completion (not before). Available only via API. Up to 20 phone numbers can be pre-configured per request. Each bundle can only be associated with one phone number.

Process:

1. Verify available bundles via [GET /v2/bundle-pricing/user_bundles](https://developers.telnyx.com/api-reference/user-bundles/get-user-bundles) (bundle must have empty `resources` array)
2. Retrieve `porting_phone_number_id` values via [GET /v2/porting_phone_numbers](https://developers.telnyx.com/api-reference/porting-orders/list-all-porting-phone-numbers)
3. Pre-configure via [POST /v2/porting_orders/phone_number_configurations](https://developers.telnyx.com/api-reference/porting-orders/create-a-list-of-phone-number-configurations) with `porting_phone_number_id` and `user_bundle_id`
4. Verify via GET endpoint

Bundles can be updated at any point before the order reaches `ported` or `cancelled` status.

## Extensions

Phone number extensions allow multiple lines to branch from a single DID. Currently only available for German port orders.

- **Route number**: Primary phone number serving as the gateway for incoming calls
- **Extended numbers**: Short digit sequences connecting to specific endpoints

Extensions can only be added while the order is in `draft`, `in-process`, or `exception` status. Maximum extension range is 0–999. Activation ranges must be a subset of the extension range and cannot overlap.

Process:

1. Create a porting order with the route number (do not include extended numbers)
2. Retrieve the `porting_phone_number_id` for the route number
3. Add extensions via the [Create extension endpoint](https://developers.telnyx.com/api-reference/porting-orders/create-a-phone-number-extension)
4. Submit the porting order

To remove extensions before submission, use the [Delete extension endpoint](https://developers.telnyx.com/api-reference/porting-orders/delete-a-phone-number-extension). To view extensions, use the [List extensions endpoint](https://developers.telnyx.com/api-reference/porting-orders/list-all-phone-number-extensions).

## Port-in Blocks

Block porting handles consecutive groups of phone numbers (blocks) from another carrier. Currently only available for Germany port orders. Maximum block size is 1,000 numbers (0–999).

Two components are specified:

- **Phone number range**: Complete block of consecutive numbers (in E.164 format)
- **Activation ranges**: Subset of numbers to activate immediately upon completion

Specify during creation via the `phone_number_blocks` array in the [Create endpoint](https://developers.telnyx.com/api-reference/porting-orders/create-a-porting-order), or add to an existing order via [POST /v2/porting_orders/{porting_order_id}/phone_number_blocks](https://developers.telnyx.com/api-reference/porting-orders/create-a-phone-number-block). Blocks can only be added or deleted when the order is in `draft`, `in-process`, or `exception` status. View blocks via [GET endpoint](https://developers.telnyx.com/api-reference/porting-orders/list-all-phone-number-blocks). Deleting a block removes the grouping but keeps individual numbers on the order.

## Canceling Port Orders

Canceling stops a port-in before completion. You cannot cancel via API within 48 hours of the FOC date—contact [Telnyx support](https://support.telnyx.com) directly in that case.

Use [POST /v2/porting_orders/{id}/actions/cancel](https://developers.telnyx.com/api-reference/porting-orders/cancel-a-porting-order) to request cancellation. The order transitions to `cancel-pending` while Porting Operations reviews, then to `cancelled`. Once cancelled, the order cannot be reactivated—you must submit a new port order.

| Status | Description |
|--------|-----------|
| `cancel-pending` | Cancellation submitted and awaiting review |
| `cancelled` | Port order successfully cancelled |

## Port-out Orders

A port-out order is created when another carrier requests to transfer phone numbers away from your Telnyx account. When Telnyx receives a port-out request, the system automatically creates a port-out order in your account. You can review details and choose to authorize or reject the request.

Port-out order statuses: `pending`, `authorized`, `rejected-pending`, `rejected`, `canceled`, `ported`.

Process:

1. Review incoming orders via [GET /v2/portouts](https://developers.telnyx.com/api-reference/number-portout/list-portout-requests) or a specific order via [GET /v2/portouts/:id](https://developers.telnyx.com/api-reference/number-portout/get-a-portout-request)
2. Authorize via [PATCH /v2/portouts/:id/authorized](https://developers.telnyx.com/api-reference/number-portout/update-status), or reject using [PATCH /v2/portouts/:id/rejected-pending](https://developers.telnyx.com/api-reference/number-portout/update-status) with a rejection code retrieved from [GET /v2/portouts/rejections/:portout_id](https://developers.telnyx.com/api-reference/number-portout/list-eligible-port-out-rejection-codes-for-a-specific-order). Rejection code `1001` requires a `reason` field.
3. Response is required within 24–48 hours. If unresponded, the port-out is automatically authorized.

## Notifications and Events

### Port-in Notifications

Notifications can be delivered to email or webhook. Set up account-wide via the Portal (`Account Settings > Advanced Features > Notifications`), or set per-order webhook URLs via the `webhook_url` parameter in a PATCH request.

Webhook events:

- `porting_order.status_changed`: Order transitioned to a new status
- `porting_order.new_comment`: New comment added to the order
- `porting_order.split`: Phone numbers split into a separate order
- `porting_order.messaging_changed`: Messaging activation status changed
- `porting_order.document_validation_completed`: Document validation verdict (`validated`, `validated_with_warnings`, or `rejected`) for `invoice` and `csr` documents only
- `porting_order.deleted`: Draft order deleted (user-initiated or auto-deleted after 30 days)

### Port-in Events API

The [Events API](https://developers.telnyx.com/api-reference/porting-orders/list-all-porting-events) (`GET /v2/porting/events`) provides on-demand access to event history, filterable by `porting_order_id`, event type, or date range. Use [POST /v2/porting/events/{id}/republish](https://developers.telnyx.com/api-reference/porting-orders/republish-a-porting-event) to resend notifications to configured channels.

### Port-out Notifications

Available for port-out order status changes and new comments, delivered via email or webhook. Set up via the Portal's Notification settings.

### Port-out Events API

The [Port-out Events API](https://developers.telnyx.com/api-reference/number-portout/list-all-port-out-events) (`GET /v2/portout/events`) provides event history for port-out orders. Event types: `portout.status_changed`, `portout.new_comment`, `portout.foc_date_changed`. Use [POST /v2/portout/events/{id}/republish](https://developers.telnyx.com/api-reference/number-portout/republish-a-port-out-event) to resend notifications.

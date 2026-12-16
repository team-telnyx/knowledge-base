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

*Part 1 of 3 — see also: [Part 2](telnyx-porting-orders-guide--part-2.md), [Part 3](telnyx-porting-orders-guide--part-3.md)*

Comprehensive guide to porting phone numbers to and from Telnyx, covering port-in and port-out workflows, FOC dates, on-demand activations, messaging, bundles, extensions, blocks, notifications, and API error handling.

## Port-in Orders

Port-in orders transfer existing phone numbers from another carrier to Telnyx. The process involves creating a draft order, fulfilling requirements, and submitting for processing. Port orders are processed asynchronously through coordination between Telnyx and the losing carrier. Processing times vary from same-day for FastPort-eligible numbers to several weeks for international ports. See the [porting support articles](https://support.telnyx.com/en/collections/133126-porting-articles-and-guides) for general process information.

## Order Workflow

### Check Portability

Use the [Portability check endpoint](https://developers.telnyx.com/api-reference/phone-number-porting/run-a-portability-check) to verify numbers can be ported before creating an order. Phone numbers must be submitted in E.164 format. The response indicates whether each number is `portable`, includes `fast_portable` eligibility and `messaging_capable` status, and provides a `not_portable_reason` for non-portable numbers.

### Create a Draft Order

Use the [Create porting order endpoint](https://developers.telnyx.com/api-reference/porting-orders/create-a-porting-order) to create a draft order with your phone numbers. The API validates numbers and may split them into multiple orders (see Order Splitting). Each order is created in `draft` status, allowing you to add required information before submission.

### Fulfill the Order

Use the [Edit porting order endpoint](https://developers.telnyx.com/api-reference/porting-orders/edit-a-porting-order) to provide the following required information:

- **End user information**: Name and account details of the current account holder with the losing carrier
- **Service address**: Address associated with the phone numbers being ported
- **Regulatory requirements**: Documents such as a Letter of Authorization (LOA) and recent invoice (see Regulatory Requirements)
- **Phone number configuration**: Optionally assign a `connection_id`, `messaging_profile_id`, or `emergency_address_id` to apply settings to all ported numbers
- **FOC date**: Request a firm order commitment date (see FOC Dates)

### Submit the Order

Use the [Submit porting order endpoint](https://developers.telnyx.com/api-reference/porting-orders/submit-a-porting-order) to submit your order. The order transitions from `draft` to `in-process` status. Telnyx validates the submission and coordinates with the losing carrier to complete the port.

### Monitor Progress

Track order status using the [Retrieve porting order endpoint](https://developers.telnyx.com/api-reference/porting-orders/retrieve-a-porting-order) or configure webhooks for status change notifications. If the order enters `exception` status, check order comments for details about the rejection, update required information, and resubmit.

## Order Splitting

When creating a port order with multiple phone numbers, the API may split them into separate orders based on:

- **Country**: Numbers from different countries are split into separate orders
- **Number type**: Local, toll-free, and mobile numbers are processed separately
- **SPID**: For US and CA numbers, numbers with different Service Provider IDs are split
- **FastPort eligibility**: FastPort-eligible numbers are separated from standard port orders

If split, the API returns multiple port order IDs. Each split order must be updated and submitted independently.

## Regulatory Requirements

All port-in orders have regulatory requirements that must be fulfilled before completion. The `requirements` array is automatically populated based on the country and phone number type being ported. Each requirement includes a `requirement_type_id`.

Use `GET /v2/porting_orders/{id}/requirements` to view detailed requirement information. To fulfill a requirement, submit the appropriate `field_value` via the PATCH endpoint:

- **Document**: Provide a document ID from the [Documents API](https://developers.telnyx.com/api-reference/documents/upload-a-document)
- **Textual**: Provide a string value meeting acceptance criteria
- **Address**: Provide an address ID from the [Addresses API](https://developers.telnyx.com/api-reference/addresses/creates-an-address)

Requirement statuses: `requirement-info-pending`, `requirement-info-under-review`, `requirement-info-exception`, `approved`. Check the `requirements_status` field for overall fulfillment status (`true` means all requirements approved).

## FOC Dates

The firm order commitment (FOC) date is when the losing carrier agrees to release phone numbers to Telnyx—this is when the port completes and numbers become active. Set this using `activation_settings.foc_datetime_requested`.

Process:

1. Retrieve allowed FOC windows using the [List allowed FOC dates endpoint](https://developers.telnyx.com/api-reference/porting-orders/list-allowed-foc-dates). Each window has `start_time` and `end_time` in UTC.
2. Set the requested FOC date via the Edit endpoint, providing a timestamp within an allowed window in ISO 8601 format (e.g., `2024-03-15T15:00:00Z`).
3. Monitor confirmation through the Retrieve endpoint or webhooks.

Requested FOC dates are not guaranteed—the losing carrier determines the actual FOC date. When confirmed, the order transitions to `foc-date-confirmed` status and `foc_datetime_actual` updates with the confirmed date.

## On-Demand Activations

On-demand activations let you trigger port activation yourself within a designated window on the FOC date, rather than relying on automatic carrier-assigned timing. Available only for `fast_port_eligible` orders in the US and Canada.

By default, orders use scheduled activation (`activation_type: scheduled`). To enable on-demand, set `activation_settings.activation_type` to `on-demand`.

| Country | Window start | Window end | Duration |
|---------|-------------|-----------|----------|
| US | 6:00 AM CT | 8:00 PM CT | 14 hours |
| Canada | 8:00 AM CT | 3:00 PM CT | 7 hours |

Once the order reaches `foc-date-confirmed` status, retrieve the activation job via the [List activation jobs endpoint](https://developers.telnyx.com/api-reference/porting-orders/list-all-porting-activation-jobs) to see the exact window. Trigger the port using the [Activate endpoint](https://developers.telnyx.com/api-reference/porting-orders/activate-every-number-in-a-porting-order-asynchronously). The `activate_at` field defaults to the end of the window and updates when you initiate activation. Job statuses progress: `created` → `in-process` → `completed`.

## Messaging Porting

For US and Canada local and toll-free numbers, voice and messaging port separately. A port order transitioning to `ported` status means voice has ported, but this does not reflect messaging state. Messaging routing is controlled by a NetNumber ID (NNID). If the losing carrier fails to release the NNID, messaging continues routing through them even after voice has ported.

Requirements:

- `messaging_capable` must be `true` on the porting order
- Assign a `messaging_profile_id` in the `phone_number_configuration`
- Enable via `enable_messaging: true` in the messaging object

Messaging port statuses: `pending`, `activating`, `ported`, `exception`, `not_applicable`. Telnyx automatically escalates with the losing carrier when messaging fails (typically 72 hours for local, 5 business days for toll-free). For non-US/CA numbers, voice and messaging port simultaneously.

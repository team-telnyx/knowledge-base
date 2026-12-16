---
title: Telnyx Phone Number Ordering Guide
summary: A comprehensive guide to searching, reserving, ordering, and managing regulatory
  requirements for Telnyx phone numbers, covering standard, advanced, and bulk workflows.
sources:
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/action-ordering-requirement
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/advanced-orders
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/bulk-ordering
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/caller-id-cnam
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/documents
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/getting-started
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/number-orders
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/number-reservations
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/number-search
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/regulatory-requirements
- url: https://developers.telnyx.com/docs/numbers/phone-numbers/requirement-groups
updated_at: 2026-12-15T16:21:19Z
---

# Telnyx Phone Number Ordering Guide

A comprehensive guide to searching, reserving, ordering, and managing regulatory requirements for Telnyx phone numbers, covering standard, advanced, and bulk workflows.

## Core Concepts
The Telnyx Numbers API supports phone number purchases in over 100 countries. The standard workflow involves searching for available numbers, reserving them (optional), creating a number order, and fulfilling any regulatory requirements. Use the [Country Coverage API](https://developers.telnyx.com/api-reference/country-coverage/get-country-coverage) to check supported countries and number types.

## Search
Search for numbers using `GET /v2/available_phone_numbers`. The `country_code` filter is mandatory. Key filters include:
- **Features**: `voice`, `sms`, `emergency`, `mms`.
- **Type**: `local`, `toll_free`, `national`, `mobile`.
- **Location**: `locality`, `national_destination_code` (area code), `administrative_area` (state/province for US/CA).
- **Specifics**: `starts_with`, `ends_with`, `contains`, `consecutive`.
- **Flags**: `reservable`, `quickship` (US toll-free only), `best_effort` (US/CA only).

Note: Wildcards are not supported. Search results include cost information and available features.

## Reservations
You can reserve numbers for 30 minutes to block others from purchasing them. Not all numbers are reservable. Use `POST /v2/number_reservations` to create a reservation. Reservations can be extended by 30 minutes via `POST /v2/number_reservations/{id}/actions/extend`.

## Number Orders
Create orders using `POST /v2/number_orders`. Only numbers returned in recent searches can be ordered.

**Structure**: A single "Number Order" (parent) can contain multiple "Sub Number Orders" (children). Sub-orders are split by country and number type and processed independently.

**Statuses**: Orders progress through `pending`, `success`, `failure`, `cancelled`, or `deleted`. During `pending`, sub-order statuses indicate regulatory progress: `requirement-info-pending`, `requirement-info-under-review`, `requirement-info-exception`, or `approved`.

**Deadlines**: Orders have a deadline to submit regulatory information. Failure to submit by the deadline results in auto-cancellation. Deadlines can be extended via comments.

## Advanced Orders
Advanced Orders are a best-effort fallback when standard search yields no results. They are routed to the Telnyx Number Operations team for manual sourcing.
- **Constraints**: Not eligible for US/CA toll-free or unique numbers.
- **Workflow**: Submit `POST /v2/advanced_orders` with search criteria. Monitor status (`pending`, `processing`, `hold`, `exception`, `ordered`, `failed`).
- **Regulatory Requirements**: You may need to attach a requirement group to the advanced order before it is processed.
- **Webhooks**: Configure `advanced_order.status_update` webhooks for status changes.

## Bulk Orders
Bulk orders (`inexplicit orders`) allow purchasing up to 10,000 US or CA numbers based on search criteria without selecting specific numbers.
- **Process**: Submit `POST /v2/inexplicit_number_orders` with ordering groups. Each group specifies country, type, and count.
- **Strategies**: `always` (order available quantity) or `never` (only if full quantity is available).
- **Statuses**: Each group has a status: `pending`, `processing`, `success`, `partial_success`, `failed`.
- **Result**: Creates standard number orders that must then be fulfilled per the standard workflow.

## Regulatory Requirements
Many countries require documentation or identity verification before number activation.

**Types**:
1. **Textual**: Provide a string value.
2. **Address**: Create an address via `POST /v2/addresses` and provide the ID.
3. **Document**: Upload a file via `POST /documents` and provide the ID.
4. **Action**: External verification (e.g., Australia mobile ID via Onfido). Requires generating a verification link via `POST /v2/external_requirements/{id}/sub_number_orders/{id}`.

**Requirement Groups**:
Pre-fill regulatory data for reuse across orders.
- **Mandatory in**: CH, DK, IE, IT, NO, PT, SE.
- **Statuses**: `unapproved`, `pending-approval`, `approved`, `declined`, `expired`, `no-longer-eligible`.
- **Pre-approval**: Submit for pre-approval to enable automatic activation for future orders. Not available in all countries.
- **Association**: Attach `requirement_group_id` when creating number orders or updating pending sub-orders.

**Documents API**:
Upload files for regulatory compliance. Max size 20 MB. Accepted types include PDF, PNG, JPEG, CSV, TXT, JSON, Word, and Excel. Documents must be linked to a service within 30 minutes or they are deleted.

## Notifications
Configure webhook notifications for:
- **Number Orders**: Status changes and requirement updates.
- **Advanced Orders**: Status updates and new comments.
- **Requirement Groups**: Status changes (e.g., approval/rejection).
- **Bulk Orders**: Indirectly via the underlying number orders they create.

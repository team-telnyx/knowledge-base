---
title: 'Telnyx Reporting Tools: On-Demand Reports, Usage Reports API, and Session
  Analysis API'
summary: 'Telnyx provides three complementary reporting tools: On-Demand Reports for
  natural-language queries against usage data, the Usage Reports API for aggregated
  usage and cost by product and dimension, and the Session Analysis API for detailed
  per-session cost and event trees — especially valuable for AI-powered calls spanning
  multiple Telnyx products.'
sources:
- url: https://developers.telnyx.com/docs/reporting/on-demand-reports
- url: https://developers.telnyx.com/docs/reporting/session-analysis
- url: https://developers.telnyx.com/docs/reporting/usage-reports
updated_at: 2026-12-15T16:21:55Z
---

# Telnyx Reporting Tools: On-Demand Reports, Usage Reports API, and Session Analysis API

*Part 1 of 2 — see also: [Part 2](telnyx-reporting-tools-on-demand-reports-usage-reports-api-and-session-analysis-api--part-2.md)*

Telnyx provides three complementary reporting tools: On-Demand Reports for natural-language queries against usage data, the Usage Reports API for aggregated usage and cost by product and dimension, and the Session Analysis API for detailed per-session cost and event trees — especially valuable for AI-powered calls spanning multiple Telnyx products.

## Overview

Telnyx offers three reporting tools at different levels of granularity:

- **On-Demand Reports** — Describe reports in plain English; results are generated against v2 Usage Report data.
- **Usage Reports API** — Programmatic access to aggregated usage and cost, broken out by dimensions you choose.
- **Session Analysis API** — Detailed cost and event trees for individual sessions, particularly useful for AI-powered calls involving multiple Telnyx products.

## On-Demand Reports

On-Demand Reports uses AI to translate natural language into structured queries against your [Usage Reports](#usage-reports-api) data. Instead of building filters and exporting CSVs, describe the report you want in plain English and the system generates it.

### Getting Started

1. Log in to the [Mission Control Portal](https://portal.telnyx.com).
2. Navigate to **Reporting** > **On-Demand Reports** at `https://portal.telnyx.com/#/reporting/on-demand-reports`.
3. Type a query describing the report and submit it.

![On-Demand Reports query interface](/assets/images/on-demand-reports-interface.png)

### Example Queries

- "Daily wireless spend for the last 10 days"
- "Number of messages by direction for last week as a pie chart"
- "Weekly total calls last quarter"
- "Average SIP cost for last 2 weeks as line graph"
- "SIP usage for the last month as a table"

### Capabilities and Limitations

| Capability | Description |
|---|---|
| Natural language queries | Describe reports in plain English |
| Chart type selection | Bar, pie, line, or tabular breakdowns |
| Date range control | Relative ("last 10 days") or absolute ("February") |
| Grouping and breakdowns | By direction, product, day, week, or dimensions |

- Runs against **v2 Usage Report data** only.
- Not a general knowledge assistant — usage data only.
- First release; coverage will expand.

Full details: [On-Demand Reports](https://developers.telnyx.com/docs/reporting/on-demand-reports)

## Usage Reports API

The (v2) Usage Reports API returns aggregated usage and cost for a product over a time range, broken out by dimensions. A report covers one product at a time via a three-step flow.

### Step 1: Find Products with Usage

`GET /v2/usage_reports/summary` lists products with usage in a time range, with record count and total cost per currency. Max range is 31 days; usage is counted by the hour in UTC.

```shell
curl "https://api.telnyx.com/v2/usage_reports/summary?start_date=2024-02-01T00:00:00Z&end_date=2024-03-01T00:00:00Z" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Step 2: Check Dimensions and Metrics

`GET /v2/usage_reports/options` returns the dimensions (e.g., connection, direction) and metrics (e.g., connected, cost) each product supports. Pass `product` to get one product's options.

```shell
curl "https://api.telnyx.com/v2/usage_reports/options?product=sip-trunking" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Step 3: Request a Usage Report

`GET /v2/usage_reports` takes one product, a time range, and the metrics and dimensions from the options response.

- **Product** (required) comes from the summary endpoint. Supported products include messaging, sip-trunking, verify-2fa, call-control, inference, and many more — see the [source](https://developers.telnyx.com/docs/reporting/usage-reports) for the full supported products table.
- **Record type** — Some products report several kinds of usage. For these, use `filter[record_type]` to narrow; without it, the request fails with error `10010`. Include `record_type` in `dimensions` to break out by subtype.
- **Dates** — Format `YYYY-MM-DDThh:mm:ssTZD`. `start_date` is inclusive, `end_date` is exclusive. Billing uses UTC. Max range is 31 days. Date literals (e.g., `date_range=last_1_weeks`) are also supported.
- **Dimensions** — Use `date` for daily breakouts, `date_time` for hourly.
- **Format** — JSON by default; CSV via `format=csv`.

### Examples

Four examples cover SIP trunking reports (calls connected/attempted by country, short-duration call surcharge monitoring) and messaging reports (daily cost and parts by carrier, monthly alphanumeric by MCC/MNC). Full request and response details in the [source](https://developers.telnyx.com/docs/reporting/usage-reports).

---
name: dv360-deal-triage
description: "Triage DV360 PMP deal delivery from bid requests and eligibility through bids, wins and impressions."
---

# Private marketplace deal triage

## When to use

Treat no eligible requests, low bidding and low win rate as different problems. Request-level and impression-level metrics are not interchangeable.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Confirm the exchange, deal type, buyer seat, advertiser, flight, timezone and inventory restrictions. Ask the publisher for the exact deal ID when necessary.
2. Compare requests, eligible requests, bids, wins and impressions only where available; mark unsupported diagnostics as unavailable. Distinguish missing data from a zero.
3. Record the first stage with weak volume; suggest one partner question or configuration check. Do not accept terms, change a bid or edit targeting.

## Example

If eligible requests fell to zero after an allowed format changed, check buyer/publisher format alignment before considering the floor price.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Troubleshoot deals and line items](https://support.google.com/displayvideo/answer/6292894)
- [Create a line item](https://support.google.com/displayvideo/answer/2891312)

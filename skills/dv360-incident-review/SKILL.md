---
name: dv360-incident-review
description: "Triage DV360 underdelivery or cost spikes by account scope, spend, auction, conversion and reporting evidence."
---

# Performance incident review

## When to use

The fastest diagnostic is to locate the first change in the funnel rather than tuning every setting at once.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Confirm advertiser, campaigns, comparable full periods, attribution settings and last changes. Mark incomplete reporting and partial line-item data.
2. Rank line items by spend impact; split spend movement into inventory/delivery and rate or response changes using a consistent cost basis.
3. Build a short incident report: observed fact, hypothesis, confirmatory check, proposed owner, rollback or stop condition. Keep suggestions separate from live changes.

## Example

Spend fell after a deal lost eligible requests, while other line items held. Investigate that deal and publisher inventory instead of recommending an advertiser-wide bid increase.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [About budgets](https://support.google.com/displayvideo/answer/2696773)
- [Troubleshoot deals and line items](https://support.google.com/displayvideo/answer/6292894)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

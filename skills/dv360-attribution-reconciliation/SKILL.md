---
name: dv360-attribution-reconciliation
description: "Reconcile DV360 performance with Floodlight, Campaign Manager 360, commerce or analytics reports."
---

# Attribution and revenue reconciliation

## When to use

A match requires more than using the same calendar dates. Conversion rules, post-view/click windows, model, timezone and currency can differ.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Choose one conversion and explicitly document attribution basis, report-level settings, date/event basis, lookback window, freshness and account currency.
2. Break out post-click and post-view where valid; retain source totals and avoid summing overlapping reports. Compare with approved aggregate first-party orders without exposing identifiers.
3. Quantify the discrepancy, separate timing vs measurement definition, and describe what additional report would settle the next question.

## Example

DV360 attributes 40 purchases while a site last-click report credits 24. The observed difference is 16; it is not itself tracking failure or causal lift.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Floodlight and conversions](https://support.google.com/displayvideo/answer/3027419)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

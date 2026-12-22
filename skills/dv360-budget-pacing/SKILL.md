---
name: dv360-budget-pacing
description: "Diagnose DV360 insertion-order and line-item budget pacing using a flight-aware spend forecast."
---

# Budget and pacing diagnosis

## When to use

A line item can be under pace because its assigned budget segment or parent insertion order has changed, not because the bid is too low.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Compare configured budget segments, spend basis and available complete dates; exclude unfinalized current-day rows and reconcile adjustments or fees.
2. Compute target-to-date using the intended pacing curve. Show spend minus target and spend divided by target. If assuming even daily pacing, label the assumption and account for excluded days.
3. Separate budget limits from reduced inventory, deals, approval or eligibility. Offer one follow-up check, not a bid or budget change.

## Example

A 20-day $10,000 evenly paced flight has spent $3,600 after eight complete days. Target is $4,000, or 90% of pace; do not extrapolate through a budget-segment change.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [About budgets](https://support.google.com/displayvideo/answer/2696773)
- [Create a line item](https://support.google.com/displayvideo/answer/2891312)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

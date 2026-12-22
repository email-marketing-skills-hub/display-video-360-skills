---
name: dv360-floodlight-qa
description: "Review DV360 Floodlight activity selection, mapping, counting, consent and test transactions without editing tags."
---

# Floodlight and conversion QA

## When to use

Conversions are not synonymous with site events. Compare the chosen Floodlight activity and counting behavior before evaluating bidding or performance.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Inventory configuration and activity IDs, type, counting method, event meaning, report scope and owner. Ask for permissioned test evidence instead of tag secrets or user records.
2. Trace a fictional or consented QA event from trigger through request evidence and available reporting; check duplicates or campaign-specific exclusions.
3. Separate event fired, event accepted, and event attributed. Annotate data maturity and propose one fix for manual approval. Never create an activity or change tags.

## Example

A test order fires twice in the browser. Report duplicate firing as a QA finding; do not promise the attribution report necessarily recorded two conversions.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Floodlight and conversions](https://support.google.com/displayvideo/answer/3027419)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

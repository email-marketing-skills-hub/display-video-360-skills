---
name: dv360-brand-suitability
description: "Audit DV360 brand suitability, inventory restrictions, exclusions and measurement coverage without changing targeting."
---

# Inventory and brand suitability review

## When to use

Distinguish policy eligibility, business-specific suitability and measured placement quality. Controls, inventory types and measurement coverage differ.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Capture requirements from the brand brief, advertiser and line-item controls; separate allow/deny decisions for web, apps, CTV and other supported inventory.
2. Compare placements by spend, impressions and measurable impressions; label unavailable placement or third-party data explicitly rather than counting it as safe.
3. Write a narrow exception/remediation proposal, scope, likely reach tradeoff and evidence needed. Do not enter or expand an exclusion list.

## Example

A high-spend app category lacks third-party measurement. It may warrant review, but missing measurement is not evidence of unsuitable placement.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Brand suitability](https://support.google.com/displayvideo/answer/3032915)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

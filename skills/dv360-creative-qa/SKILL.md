---
name: dv360-creative-qa
description: "Review DV360 creative formatting, preview, landing destinations, creative approval and inventory compatibility."
---

# Creative eligibility and format QA

## When to use

Separate preview success from eligibility to serve. A creative can render correctly yet be under review or incompatible with selected inventory.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Inventory creative IDs and versions, formats, destinations, dimensions/duration, inventory type and available policy states.
2. Preview approved test assets in the appropriate placement context; compare with publisher or platform specs, destination behavior, disclosure and site QA.
3. List observations as pass, hold or unknown. Mark which output is safe to launch for human review; never submit a creative or trigger an impression/click on a live ad.

## Example

One video appears fine in a desktop preview but has no confirmation for its connected-TV inventory. Mark CTV eligibility unknown separately from the preview result.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Preview creatives](https://support.google.com/displayvideo/answer/6263388)
- [Create a line item](https://support.google.com/displayvideo/answer/2891312)

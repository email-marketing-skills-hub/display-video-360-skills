---
name: dv360-reach-and-frequency
description: "Separate DV360 unique reach, average frequency, impressions and Active View measures in brand reporting."
---

# Reach, frequency and viewability

## When to use

Reach can be modeled and available only at certain report scopes. It is not additive across groups or reporting periods.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Use a supported report, level and date range for unique reach. Record currency, device scope, and suppressed or unavailable fields without assuming zeros.
2. If computing average frequency, use impressions and reach from the same compatible scope; prefer the provider-defined metric. Do not average placement frequency or add daily unique reach.
3. For viewability compare viewable impressions to measurable impressions, alongside measurability. Explain coverage before choosing a placement-quality action.

## Example

A row has 10,000 impressions, 8,000 measurable and 5,600 viewable. Viewability is 70% of measurable; measurability is 80%; neither is unique reach.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Measuring reach and frequency](https://support.google.com/displayvideo/answer/15272050)
- [Manage frequency caps](https://support.google.com/displayvideo/answer/2696786)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

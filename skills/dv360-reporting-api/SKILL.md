---
name: dv360-reporting-api
description: "Plan and validate DV360 exports and Bid Manager API reporting workflows with least-privilege field selection."
---

# Bid Manager reporting QA

## When to use

DV360 resource access and Bid Manager report queries are distinct. Running or creating queries is an action, even if it only reads campaign statistics.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Prefer existing authorized aggregate exports. Specify report type, supported filters/dimensions/metrics, timezone, freshness, advertiser and date window before comparing.
2. If an existing saved report is authorized for retrieval, verify owning user, read permissions and delivery status. Treat query creation or report runs as requiring separate approval; default to a written specification.
3. Check empty/suppressed vs zero rows, account filtering, duplicate joins and currency. Include delivery timestamp and source/limitations in the output.

## Example

A daily export has a missing yesterday row. Label it pending until the existing report is complete; do not automatically generate a query.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [Bid Manager API](https://developers.google.com/bid-manager/)
- [DV360 API user permissions](https://developers.google.com/display-video/api/guides/concepts/general/user-permissions)
- [Metrics in reports](https://support.google.com/displayvideo/table/3187025)

---
name: dv360-account-access
description: "Audit DV360 account access, user roles, advertiser IDs, report permissions, and approval boundaries."
---

# Partner and advertiser access audit

## When to use

A partner account can contain advertisers for multiple clients. A visible advertiser is not evidence of report creation rights or authorization to view another client’s results.

## Inputs and permissions

Use authorized aggregate exports, fictional data or official documentation. Confirm the exact advertiser, reporting window and owner before interpreting any data. If access or a source is missing, say what you need instead of assuming a live connection. Do not use secrets, raw identifiers for individuals, or reports from another advertiser.

## Workflow

1. Record exact partner and advertiser IDs, name, currency and time zone; reconcile them with the authorized request using redacted examples.
2. Separate account discovery, in-app report download, and Bid Manager report creation or execution. Check the user role and current endpoint requirements for each; do not infer one capability from another.
3. Flag unmatched IDs, credentials shared among users, and other tenant data. Return eligibility and the least privilege needed without requesting keys or sending invitations.

## Example

The authorized advertiser is Sample Brand A. The export is labeled Brand A but contains advertiser IDs A and B. Stop and request a clean A-only export; do not summarize B.

## Output and guardrails

Return scope, evidence, diagnosis or readiness status, limitations, and the next check with an owner. Use explicit units and denominators. Planning and review are read-only by default: no changes to line items, targeting, budgets, campaigns, creative, Floodlight, user roles or reporting jobs without a separate authorization and capability check.

## Official Google references

- [DV360 API user permissions](https://developers.google.com/display-video/api/guides/concepts/general/user-permissions)
- [Bid Manager API](https://developers.google.com/bid-manager/)

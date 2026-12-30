# databricks-usage-monitor

> **Version:** 1.0.0 · Owner: Elviejo Diaz · Changelog: `CHANGELOG.md`

## Dashboard preview

![Free Edition Usage Monitor — Genie allowance counters, daily DBU bar chart, cumulative usage line](Databricks_Usage_Monitor.png)

## Purpose

An AI/BI (Lakeview) dashboard that tracks Databricks Free Edition DBU
consumption against the 150 DBU monthly allowance, focused on Genie Code
usage, with fair-use compute shown for information. Plain SQL datasets over
`system.billing.usage` (DBU records only, bounded to the last 60 days).
Deployable to a workspace as a Declarative Automation Bundle (DAB) resource.

## What the dashboard shows

One page ("Overview") plus a global-filters page:

- Counters: MTD allowance DBUs (Genie Code), % of allowance, projected
  month-end DBUs, days left in month, billed Genie DBUs (expected 0, flagged
  when metered usage appears) and Genie One / Agents promo DBUs
  (informational, free until 2027-01-31).
- Stacked bar: daily DBUs by category, last 60 days
  (Genie Code allowance / Genie billed / Genie promo / fair-use compute).
- Line: cumulative MTD allowance DBUs vs the monthly allowance.
- Table: top 20 consumers by product and resource (pipeline, warehouse, app,
  job, notebook, genie surface).
- Filters: date range (defaults to current month) and product.

## Repository structure

```text
databricks-usage-monitor/
├── README.md
├── CHANGELOG.md
├── dabs/usage-monitor-deployment/     # DAB bundle (single default target)
│   ├── databricks.yml                  # dashboard resource, warehouse as variable
│   └── src/dashboards/dash_free_edition_usage_monitor.lvdash.json
├── ci/forbidden_terms.txt              # privacy lint terms
└── .github/workflows/repo_lint.yml   # lint only (see Platform notes)
```

## Deploy

Requires Databricks CLI 0.232.0+:

```sh
cd dabs/usage-monitor-deployment
databricks bundle validate
databricks bundle deploy --var warehouse_id=<your-warehouse-id>
```

The dashboard definition file contains no workspace-specific identifiers; the
SQL warehouse is injected at deploy time through the `warehouse_id` bundle
variable. If the dashboard was edited in the workspace after a deploy, pull
the changes back with `databricks bundle generate` before the next deploy,
or redeploy with `--force` to overwrite workspace edits deliberately.

## Parameters

- `allowance` — monthly DBU allowance, default `150`.
- `genie_user_id` — optional Genie run-as identity UUID. Empty (default)
  matches all identities; set it to restrict allowance counting to a single
  user. In a single-user workspace the default is fine.

## Platform notes

Target platform is Databricks Free Edition (serverless only, one 2X-Small
SQL warehouse, no service principals), which is why:

- deploys are manual (no GitHub Actions deploy job — no service-principal
  auth on this edition); the workflow here runs lint only;
- there is no dashboard refresh schedule; refresh manually when needed.

## Privacy

This repository is public: no company names, client names, real hostnames or
real IDs are committed. Workspace-specific values (warehouse id, identity
UUID) are supplied at deploy time or via dashboard parameters. CI enforces
`ci/forbidden_terms.txt`. Conventions follow the
`governed-agentic-data-architect` context repo (`dash_` snake_case dashboards,
kebab-case DAB bundles, conventional commits).

## Validation

Before delivery the MTD counters were cross-checked against independent
aggregate queries (same conditions, different query shape) and the daily
totals were reconciled to the month-to-date totals; all widget queries were
run successfully on the target warehouse. See `CHANGELOG.md`.

# CHANGELOG

All notable changes to this repository are documented here.

## 1.0.0 - 2026-12-29

- feat: initial AI/BI dashboard `dash_free_edition_usage_monitor` (display name
  "Free Edition Usage Monitor") with plain-SQL datasets over
  `system.billing.usage`: `ds_daily`, `ds_mtd`, `ds_cumulative`,
  `ds_top_consumers`.
- feat: Declarative Automation Bundle `dabs/usage-monitor-deployment` for
  manual deploy (`databricks bundle validate` then `bundle deploy`), with the
  warehouse id supplied as a bundle variable.
- docs: README with deploy runbook, parameter and validation notes.
- ci: lint workflow (internal references, forbidden terms) mirroring the
  governed-agentic-data-architect context repo.

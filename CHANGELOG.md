# Changelog

## [Unreleased]

### Added

- Generator (`bin/generate-schemas.php` + `SCCoreTables\Generator\SchemaGenerator`) that
  introspects a live Sugar Calendar install via `information_schema` and emits one
  `berlindb/core` Schema class per `sc_*` table into
  `src/Schemas/`, plus a manifest.
- `CapabilityTest` - strict, no allowlist: core builds a scratch table from each schema,
  which is re-introspected and compared against SC's live table.
- CI matrix over Sugar Calendar **stable** and **trunk** (exported from WordPress.org
  Subversion), a scheduled workflow that regenerates from SC's latest release, and a
  `repository_dispatch` trigger so `berlindb/core` canaries this suite.

### Status

**Green.** All four current SC tables reproduce exactly, including `decimal(18,9)`
columns in discounts and orders and NOT NULL `text` / `longtext` event columns.

### Notes

- Structural parity only. SC's hand-coded BerlinDB semantics (sortable/searchable/
  date_query flags, the `uuid` pseudo-column, meta wiring) are not in the DDL and are not
  reproduced here.

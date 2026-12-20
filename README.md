# Centralized CI & Renovate Config (`bryanhitc/ci`)

Single source of truth for GitHub Actions reusable workflows and Renovate dependency-update presets across `bryanhitc/*` repositories.

## Contents

### Reusable Workflows (`.github/workflows/`)
- `rust.yml`: Runs `cargo fmt --check`, `cargo clippy`, `cargo test` (sharing one warm cache/build directory), and `cargo deny check advisories` (using the repo's `deny.toml` if present, or a sensible fallback that fails on real advisories and direct unmaintained crates without failing on transitive unmaintained crates; non-blocking on `pull_request` via `continue-on-error` so transitive `Cargo.lock` advisories don't block unrelated PRs, while still failing hard on `push` to `main`).
- `ci.yml`: Self-validates the JSON and Renovate presets in this repository.

### Renovate Presets
- `base.json`: Shared policy **without** auto-merge (ideal for infra/GitOps repos like `homelab`):
  - 7-day cooldown (`minimumReleaseAge`, synced to Cargo/package managers via `minimumReleaseAgePackageManagerSync`) on routine updates, scheduled Saturdays 4 AM–5 AM `America/New_York` (`after 4am and before 5am on saturday`) so strictly one PR batch opens at 4 AM and auto-merges at 6 AM before waking up. Keeps Renovate's fail-closed `timestamp-required` default everywhere except an explicit `timestamp-optional` allowlist for `ghcr.io/**` container/OCI packages until Renovate adds GHCR release timestamp support ([renovatebot/renovate#39064](https://github.com/renovatebot/renovate/issues/39064); related: [#38656](https://github.com/renovatebot/renovate/issues/38656), [#37196](https://github.com/renovatebot/renovate/issues/37196)).
  - 12-hour soak (`minimumReleaseAge`) on security fixes (`vulnerabilityAlerts` + `osvVulnerabilityAlerts`), scheduled at any time and grouped together into one PR so multi-advisory repos don't deadlock against `cargo deny check advisories`.
  - Dependency Dashboard enabled.
  - Assigns `bryanhitc` with `assignAutomerge: false`, so PRs requiring manual review (e.g. `major` updates or `base.json` repos) notify immediately while auto-merge PRs stay silent unless CI/tests fail.
- `default.json`: Extends `base.json` and adds PR-based auto-merge (`automergeType: "pr"`, `ignoreTests: false`) for code repositories with automated tests:
  - Groups `minor`/`patch`/`pin`/`digest` updates into a single weekly PR and auto-merges when CI passes.
  - Auto-merges the grouped security PR once CI passes.
  - Runs weekly `lockFileMaintenance` (Fridays 6 PM–7 PM ET, auto-merging at 8 PM ET before Saturday's routine PRs) to keep transitive dependencies (e.g. `Cargo.lock`) patched.
  - Leaves `major` updates open for manual review.

## Onboarding a Repository

Add two small files to any target repository (and delete any legacy daily `audit.yml` cron workflows):

### 1. `.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  rust:
    permissions:
      contents: read
    uses: bryanhitc/ci/.github/workflows/rust.yml@main
```

Optional `with:` inputs for `rust.yml`:
- `rust-version` (default: `stable`)
- `working-directory` (default: `.`)
- `cargo-args` (default: `--all-targets`)
- `clippy-args` (default: `-D warnings`)
- `run-fmt`, `run-clippy`, `run-test`, `run-audit` (all default: `true`)

### 2. `renovate.json`

For code repos (with PR auto-merge):
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>bryanhitc/ci"
  ]
}
```

For infra/GitOps repos (cooldowns & dashboard only, no auto-merge):
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>bryanhitc/ci:base"
  ]
}
```

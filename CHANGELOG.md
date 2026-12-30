# Changelog

All notable changes to the Python distribution of aislop are documented here. The CLI itself lives in the [aislop npm package](https://www.npmjs.com/package/aislop); see its changelog for scanner and rule changes.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

## 0.26.1 (2026-12-30)

- Pin the Python launcher to aislop 0.26.1 for improved follow-up commands after a scan.

## 0.26.0 (2026-12-30)

- Pin the launcher to aislop 0.26.0 for fewer Python false positives and safer automatic fixes.

## 0.25.1 (2026-12-19)

- Pin the launcher to aislop 0.25.1 for more reliable Rust linting and Java tool installation.

## 0.25.0 (2026-12-18)

- Pin the launcher to aislop 0.25.0 for opt-in strict CI coverage, safer hook scans and more accurate diagnostics.

## 0.24.3 (2026-12-16)

- Pin the launcher to aislop 0.24.3 on npm. Reduce false positives for framework-provided globals and imports while keeping checks for misspelled names and undeclared packages.
- Use the same formatter version across fresh installations.

## 0.24.2 (2026-12-14)

- Pin the Python launcher to aislop 0.24.2 on npm. Python fixes now respect scan exclusions.

## 0.24.1 (2026-12-09)

- Pin the Python launcher to aislop 0.24.1 on npm.

## 0.24.0 (2026-11-30)

- Pin the Python launcher to aislop 0.24.0 on npm.

## 0.23.1 (2026-11-29)

- Update the Python launcher to use aislop 0.23.1 from npm.

## 0.23.0 (2026-11-24)

- Pin the Python launcher to `aislop@0.23.0` on npm, including its packaged Python analysis engine.

## 0.22.3 (2026-11-22)

- Pin the Python launcher to `aislop@0.22.3` on npm.

## 0.21.0 (2026-11-13)

### Changed

- Pin the Python launcher to `aislop@0.21.0` on npm.

Upstream 0.21.0 adds per-run rule ignores, scan-scope explanations, opt-in post-fix project checks with rollback, and Scala support in beta. It also includes the Python diagnostic fixes from 0.20.1. Scala 3 indentation-based syntax and real-world scalafmt integration remain ongoing work. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for details.

## 0.20.0 (2026-11-01)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.20.0`.

Upstream 0.20.0 adds `aislop scan --share`, which prints a public report link and README badge for public GitHub repos. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.19.1 (2026-10-28)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.19.1`.

Upstream 0.19.1 stops info notices such as `knip/skipped` from failing a baselined `aislop ci` run. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.19.0 (2026-10-28)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.19.0`.

Upstream 0.19.0 adds Java support and a `quality.knip` setting, and fixes false positives and missed findings across `hardcoded-url`, `unsafe-type-assertion`, `no-undef`, `unused-css`, secret detection and dependency advice. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.18.1 (2026-10-06)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.18.1`.

Upstream 0.18.1 makes the GitHub Action run the CLI version that matches its pinned ref, shows the provider's own error when `aislop agent` fails, and patches dependency advisories. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.18.0 (2026-10-03)

### Added

- A `.pre-commit-hooks.yaml` with a `language: python` `aislop` hook that runs `aislop scan --staged` at the pre-commit stage, for pre-commit and prek users (pre-commit 3.2.0 or later). Thanks to @pygarap.

### Changed

- Bumped the default `aislop@…` npm package pin to `0.18.0`.

Upstream 0.18.0 adds baseline mode (`aislop baseline write`, `ci.baseline`) so CI fails only on new findings. Python import checks now read every `requirements*.txt` variant, `-r` includes, and PEP 723 script metadata, and `imports.provided` lists modules the runtime supplies. aislop uses the project's own virtualenv ruff and respects ruff's `exclude` settings, and missing tools are reported instead of silently skipped. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.17.0 (2026-10-02)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.17.0`.

Upstream 0.17.0 adds per-file `overrides` in `.aislop/config.yml`, `pi` as a provider for `aislop agent`, a hook install suggestion after a scan, and PII-free command failure telemetry. `aislop fix` now keeps exports that are still used in their own file, and dependency advisories are patched. Scores only change if you add `overrides` or the newer bundled `knip` reports differently. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.16.1 (2026-09-09)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.16.1`.

Upstream 0.16.1 is a maintenance release: three Python rule fixes that stop `silent-recovery` and `hardcoded-url` firing where they should not, build directories pruned from scans, and dependency patches. Scores can move, since the rule fixes remove findings and the bundled lint engines were updated. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.16.0 (2026-08-31)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.16.0`.

Upstream 0.16.0 is a scoping release: `fix` and `scan` can be limited to changed or staged files, and `fix --dry-run` previews its plan. Scores are unchanged from 0.15.0, so nothing needs re-baselining. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.15.0 (2026-08-26)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.15.0`.

Upstream 0.15.0 is a calibration release: scores now reflect finding density rather than project size, and three rules that fired on ordinary hand-written code were corrected. **Every score moves**, most of them upward, so badges and CI thresholds need re-baselining after upgrading. See the [CLI changelog](https://github.com/scanaislop/aislop/blob/main/CHANGELOG.md) for the detail.

## 0.14.1 (2026-08-08)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.14.1`.
- Refreshed package metadata and documentation for all 10 language targets, including C# and C/C++.

## 0.14.0 (2026-07-23)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.14.0`.

## 0.13.1 (2026-06-29)

### Changed

- Bumped the default `aislop@…` npm package pin to `0.13.1`.

## 0.13.0 (2026-06-28)

### Added

- **Install channel telemetry.** The launcher sets `AISLOP_INSTALL_CHANNEL` to `pip` or `pipx` (from the script path) before delegating to the npm CLI, so PostHog can distinguish Python installs from raw `npx` traffic.

### Changed

- Bumped the default `aislop@…` npm package pin to `0.13.0`.

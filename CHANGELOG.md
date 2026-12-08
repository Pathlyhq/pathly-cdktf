# Changelog

## [0.1.1](https://github.com/Pathlyhq/pathly-cdktf/compare/v0.1.0...v0.1.1) (2026-12-08)


### Bug Fixes

* publish under npm scope [@pathly](https://github.com/pathly) (account pathly) ([ef10bdb](https://github.com/Pathlyhq/pathly-cdktf/commit/ef10bdbf0d8cf061266bb58f3be3620ce4d06c9e))

## [0.1.0] — 2026-09-23

### Added

- `@pathlyhq/cdktf` thin L2 helpers: `PathlyProvider`, `Scenario`, `Webhook`,
  `MaintenanceWindow`, `SlaTarget`, plus `PathlyApp` / `Client`.
- Pure Terraform JSON builders (`build*Attributes`, `assembleTerraformConfig`).
- Auth documented via `PATHLY_API_TOKEN` only.
- Vitest unit tests with 100% coverage on construct helpers.
- TypeScript example under `examples/typescript/`.
- GitLab CI (install, test, build).
- Apache-2.0 license.

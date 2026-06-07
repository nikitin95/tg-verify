# Changelog

All notable changes to this extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Script-based prerequisite checking (bash + PowerShell)
- HTML report output option
- Support for polling-based bots (configurable polling interval)
- Parallel command testing for faster runs

## [1.0.0] - 2026-06-07

### Added

- Initial release of `spec-kit-tg-verify`
- Command: `/speckit.tg-verify.run` — seven-phase post-implementation verification
- **Phase 1**: Prerequisite gate (checks implement ran, artifacts exist, MCP servers reachable)
- **Phase 2**: Artifact extraction (spec.md, tasks.md, plan.md, constitution.md)
- **Phase 3**: Supabase schema discovery and baseline row counts via Supabase MCP
- **Phase 4**: Live bot interaction via telegram-mcp — per-command and multi-turn flow testing
- **Phase 5**: Database state validation — row count deltas, data integrity, constitution data rules
- **Phase 6**: Six-dimension cross-reference analysis (task completion, command coverage, acceptance criteria, DB integrity, flow coverage, constitution alignment)
- **Phase 7**: Structured markdown report with findings table, interaction log, DB validation log, constitution checks
- Configuration system (`tg-verify-config.yml`) with environment variable overrides
- `after_implement` hook — prompts user to run verification after `/speckit.implement`
- CRITICAL/HIGH/MEDIUM/LOW severity scale with stable finding IDs (A1, B1, C1…)

### Requirements

- Spec Kit: >=0.1.0
- telegram-mcp MCP server (connected)
- Supabase MCP server (connected)

---

[Unreleased]: https://github.com/nikita/spec-kit-tg-verify/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/nikita/spec-kit-tg-verify/releases/tag/v1.0.0

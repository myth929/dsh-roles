# Changelog

All notable changes to `dsh-roles` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.5] - 2026-12-16

### Fixed

- **Raised the built-in `oar-antigravity` per-run deadline from 5 minutes to 15 minutes** (`DEFAULT_ANTIGRAVITY_TIMEOUT_MS`) and added live per-run override via `DSH_ROLES_ANTIGRAVITY_TIMEOUT_MS` (`0` / `off` / `none` / `null` disables the limit; integer `30000..2147483647` ms), so multi-file reviews and investigations no longer time out mid-run without output. Timeout diagnostics now include the active limit and actionable guidance.
- **Suppressed spurious mid-turn `dsh-roles/nudge` reminders while background delegations are running** (including `general-purpose` with `readOnly: true` and `background: true`), and stopped errored `orchestrate_subagent` calls from counting as active delegations.
- **Aligned `scripts/live-benchmark.mjs` with DSH 0.3.0** (`webStartup` service and `profileContext.overlayPaths`) and scrubbed `DSH_ROLES_REMINDERS` / `DSH_ROLES_ANTIGRAVITY_TIMEOUT_MS` in the smoke runner.

### Changed

- **Consolidated cross-iteration internals**: unified the role↔preset registry (`ROLE_PRESETS` / `ORCHESTRATION_PRESETS` / `presetForRole` / `roleForPreset`), shared `readVolatile` / `isRecord` / `iterLoaderEntries` / `emptyUsage` helpers, deduplicated JSON override parsing in `src/config.ts`, and removed dead legacy properties (`ResolvedConfig.exploreRoute`, unused `OrchestrationFormValues.budgets`, and stale comments).

## [0.0.4] - 2026-12-14

### Changed

- **Requires DSH `>=0.3.0-rc.1`** (`engines.dsh` and `dsh.engines.dsh`). 0.2.x is no longer supported: the runtime symbols this bundle imports no longer exist there.
- Read `Session`, `appendPluginRecord`, and `pluginRecordOf` from `@deepseek-ai/dsh-session-store`; DSH 0.3 moved them out of `@deepseek-ai/dsh-session`, which now publishes types and validators only. Without this the whole bundle failed at import, which also left the internal presets visible in the Agent preset selector and removed the Plugins-page settings card.
- Detect local subagent providers through `continuable === true` instead of the removed `prepareContinuable()` method. The old check silently classified `spawn`/`fork` as external, so managed children lost their reserved child id, local step budgets, role routing, and fork KV-cache parity.
- Enumerate tools with `tools.getAll(scope)`; `tools.definitions(scope)` was removed.
- Mask the orchestration tool per Agent scope with `tools.restrict({ deny })`, because 0.3 removed the registration-time `when` predicate. Forked children keep it so their declared tool list still mirrors the parent's.
- Read the settings card's model roster from the `models` remote (`remote.models.catalog`); 0.3 removed `remote.session.modelCatalog`, which left the card reporting a partial catalog. The adapter now tolerates an absent `failures` list instead of treating it as a provider failure.

## [0.0.3] - 2026-11-24

### Changed

- Unified the plugin display title to `dsh-roles` in both `locale/zh.json` and `locale/en.json` (keeping localized descriptions).
- Pointed `locale/zh.json` `meta.detail` to `README_zh.md` so the Chinese DSH UI renders the Chinese plugin documentation.
- Removed the GitHub stars badge from `README.md` and `README_zh.md`.

## [0.0.1] - 2026-11-23

### Added

- **Single unified delegation tool (`orchestrate_subagent`)**: Converges bare `subagent`, `subagent_fork`, and `subagent_oar` entries into one role-layered entry point while hiding internal presets from user-facing mode selectors.
- **Five Claude-aligned roles**: `general-purpose`, `explore`, `plan`, `fork` (KV-cache-preserving parent context fork), and `dsh-code-guide` (local `@deepseek-ai/*` doc root discovery + live host summary).
- **Web UI configuration card**: Live model, reasoning effort, and external subagent runtime (`codex`, `claude-code`, `oar-*`) routing under **Plugins → dsh-roles** with bilingual (EN/ZH) labels and zero-restart hot updates.
- **Built-in `oar-antigravity` fallback provider**: Automatically registers when local `agy >= 1.5.0` is detected and yields cleanly to `@deepseek-ai/dsh-experimental-subagent-oar`.
- **Execution guardrails**:
  - Two-stage bounded step budgets (`quick` / `standard` / `thorough`) with tool-free convergence on the final step and partial-output preservation (`budget-exhausted`).
  - Three-tier parallel write safety: `readOnly: true`, disjoint `writeScope` path prefixes anchored to the worker's initial workspace, and `isolation: "worktree"` backed by `@deepseek-ai/dsh-experimental-worktree`.
  - Fixed single-level delegation depth (`root -> child`), persisted across cold resumes.
- **Delegation reminders & telemetry**: Native `<system-reminder>` role catalog injection, periodic refresh, mid-turn drift nudges (`DSH_ROLES_REMINDERS`), and structured telemetry / benchmark helpers.

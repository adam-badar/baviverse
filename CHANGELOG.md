# Baviverse changelog

This file tracks marketplace-level changes. Per-plugin changelogs live at `plugins/<name>/CHANGELOG.md`.

## 0.1.0 - 2026-05-01

- Initial scaffold. Two plugins registered: `bavlio` and `bavimail`. Both at version 0.1.0 (pre-release scaffolding; no commands, skills, or userConfig yet).
- `gitleaks` workflow added on push and pull_request, with `[extend] useDefault = true` so default rules apply on top of the placeholder allowlist.
- `.gitignore` covers macOS, editor, env-file, and Python/Node build artifacts.
- `SECURITY.md` published; advisories will be filed as GitHub Security Advisories.
- Plugin auto-update disabled by default for third-party marketplaces (documented in root README).
- userConfig schema (single-account vs JSON-encoded list vs other) deferred to T2.2 / T2.3 once commands actually need it. The previously drafted array-of-objects shape was invalid per Claude Code's userConfig spec (object keyed by option name, primitive types only).

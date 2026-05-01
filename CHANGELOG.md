# Baviverse changelog

This file tracks marketplace-level changes. Per-plugin changelogs live at `plugins/<name>/CHANGELOG.md`.

## 0.1.0 - 2026-05-01

- Initial scaffold. Two plugins registered: `bavlio` and `bavimail`. Both at version 0.1.0 (pre-release scaffolding; no commands or skills yet).
- `gitleaks` workflow added on push and pull_request.
- `userConfig` uses list-typed `*_accounts` for multi-account support (BYO API key per workspace; first entry is default; `--account <label>` switches per command).
- `SECURITY.md` published; advisories will be filed as GitHub Security Advisories.
- Plugin auto-update disabled by default for third-party marketplaces (documented in root README).

# Baviverse

A Claude Code plugin marketplace for [Bavlio](https://bavlio.com) and [BaviMail](https://bavimail.com).

Bring your own API keys. Plugins run locally in your Claude Code session and call public Bavlio + BaviMail APIs on your behalf — no credentials are sent to any third party.

## Install

```bash
# Add the marketplace once
/plugin marketplace add adam-badar/baviverse

# Install the plugins you want
/plugin install bavlio@baviverse
/plugin install bavimail@baviverse
```

Once commands ship (T2.2 / T2.3 in the parent plan), API keys will be configured via `/plugin config bavlio` and `/plugin config bavimail`. Keys will be stored in Claude Code's secure storage (system keychain where available, falling back to `~/.claude/.credentials.json`).

## Plugins

| Plugin | What it does | API |
|---|---|---|
| [bavlio](./plugins/bavlio) | Outbound platform: campaigns, leads, email finder, verification, sender profiles | https://api.bavlio.com |
| [bavimail](./plugins/bavimail) | Email infrastructure: domains, aliases, transactional send | (BaviMail API) |

## Multi-account support (planned)

If you operate multiple Bavlio or BaviMail workspaces, the plugin will offer an `--account <label>` switch on commands. v0.1.0 ships only the marketplace shell; the multi-account config schema and command surface land alongside the first commands in T2.2 / T2.3.

## Auto-update

Third-party Claude Code marketplaces have **plugin auto-update OFF by default**. To pick up new versions:

```bash
/plugin update bavlio@baviverse
/plugin update bavimail@baviverse
```

Check the per-plugin CHANGELOG before updating in case the new version changes userConfig schema.

## Security

- All API keys are user-configured (BYO). No keys are committed to this repo.
- `gitleaks` runs on every push and PR (`.github/workflows/gitleaks.yml`).
- Security advisories are published as [GitHub Security Advisories](https://github.com/adam-badar/baviverse/security/advisories).
- See [SECURITY.md](./SECURITY.md) for the reporting process.

## Status

`v0.1.0` (pre-release scaffolding — marketplace + plugin manifests only; no commands, skills, or userConfig yet).

## License

MIT.

# bavimail (Claude Code plugin)

A Claude Code plugin for [BaviMail](https://bavimail.com) email infrastructure.

## What it does (v0.1.0 — coming soon)

- Manage email domains (verify, configure DNS)
- Manage aliases (create, list, configure signatures)
- Send transactional emails (with optional X-Idempotency-Key replay safety)
- List + inspect sent emails
- Multi-account support (BYO API key per workspace)

## Install (v0.1.0 — scaffold only)

```bash
/plugin marketplace add adam-badar/baviverse
/plugin install bavimail@baviverse
```

v0.1.0 registers the plugin in the marketplace but does not yet ship commands or a config surface. The first commands and the userConfig schema land in T2.3 of the parent plan.

## Multi-account (planned)

`--account <label>` switch on commands once they ship.

## Security (when commands ship)

API keys will be stored via Claude Code's secure-storage path (system keychain where available, falling back to `~/.claude/.credentials.json`).

## License

MIT.

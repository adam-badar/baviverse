# bavlio (Claude Code plugin)

A Claude Code plugin for the [Bavlio](https://bavlio.com) outbound platform.

## What it does (v0.1.0 — coming soon)

- Manage campaigns (list, create, launch, pause, resume)
- Email finder + email verification
- Sender profile management
- Credit balance + usage queries
- Multi-account support (BYO API key per workspace)

## Install (v0.1.0 — scaffold only)

```bash
/plugin marketplace add adam-badar/baviverse
/plugin install bavlio@baviverse
```

v0.1.0 registers the plugin in the marketplace but does not yet ship commands or a config surface. The first commands and the userConfig schema land in T2.2 of the parent plan. Once they ship you'll configure your API key via `/plugin config bavlio` and get a key at https://app.bavlio.com/api-keys.

## Multi-account (planned)

If you operate multiple Bavlio workspaces, the plugin will offer a `--account <label>` switch on commands. The exact config schema (single field vs JSON-encoded list vs separate plugin installs per account) lands with the first commands.

## Security (when commands ship)

API keys will be stored via Claude Code's secure-storage path (system keychain where available, falling back to `~/.claude/.credentials.json`). They will never be written to disk in plaintext by the plugin and never leave your machine except as `Authorization: Bearer <key>` headers to `api.bavlio.com`.

## License

MIT.

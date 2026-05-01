# bavlio (Claude Code plugin)

A Claude Code plugin for the [Bavlio](https://bavlio.com) outbound platform.

## What it does (v0.1.0 — coming soon)

- Manage campaigns (list, create, launch, pause, resume)
- Email finder + email verification
- Sender profile management
- Credit balance + usage queries
- Multi-account support (BYO API key per workspace)

## Install

```bash
/plugin marketplace add adam-badar/baviverse
/plugin install bavlio@baviverse
/plugin config bavlio
```

When prompted, add at least one account:

```yaml
bavlio_accounts:
  - label: work
    api_key: <your-bavlio-api-key>
    environment: production
```

Get an API key at https://app.bavlio.com/api-keys.

## Multi-account

If you operate multiple Bavlio workspaces, add multiple entries and pass `--account <label>` on commands:

```bash
/bavlio:campaigns list --account work
/bavlio:campaigns list --account personal-dev
```

The first entry in the list is the default when `--account` is omitted.

## Security

Keys are stored as `sensitive: true` userConfig fields, which Claude Code routes to the macOS Keychain. They are never written to disk in plaintext by the plugin and never leave your machine except as `Authorization: Bearer <key>` headers to `api.bavlio.com`.

## License

MIT.

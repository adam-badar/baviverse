# bavimail (Claude Code plugin)

A Claude Code plugin for [BaviMail](https://bavimail.com) email infrastructure.

## What it does (v0.1.0 — coming soon)

- Manage email domains (verify, configure DNS)
- Manage aliases (create, list, configure signatures)
- Send transactional emails (with optional X-Idempotency-Key replay safety)
- List + inspect sent emails
- Multi-account support (BYO API key per workspace)

## Install

```bash
/plugin marketplace add adam-badar/baviverse
/plugin install bavimail@baviverse
/plugin config bavimail
```

When prompted, add at least one account:

```yaml
bavimail_accounts:
  - label: work
    api_key: <your-bavimail-api-key>
    environment: production
```

## Multi-account

```bash
/bavimail:send --account work --to founder@example.com --subject "Hello"
/bavimail:aliases list --account personal
```

## Security

Keys are stored as `sensitive: true` userConfig fields (macOS Keychain).

## License

MIT.

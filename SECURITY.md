# Security policy

## Reporting a vulnerability

Email security@bavlio.com (preferred) or open a [GitHub Security Advisory](https://github.com/adam-badar/baviverse/security/advisories/new). Please do not file public issues for vulnerabilities.

You should expect an acknowledgement within 72 hours and an initial assessment within 7 days.

## Scope

In scope:

- The plugin manifests (`plugins/*/.claude-plugin/plugin.json`) and any commands/skills under `plugins/*/commands` or `plugins/*/skills`.
- The marketplace manifest (`.claude-plugin/marketplace.json`).

Out of scope:

- Issues in the Bavlio API itself (report via Bavlio's separate security contact).
- Issues in the BaviMail API itself.
- Issues in Claude Code or the Anthropic SDK (report to Anthropic).

## Auto-update

Third-party Claude Code marketplaces have **plugin auto-update OFF by default**. We will publish security-impacting fixes as new versions and announce them via GitHub Security Advisories. To pick up a security fix, run `/plugin update <plugin>@baviverse` after the advisory is published.

## Supported versions

The latest minor release is supported with security fixes. v0.x is pre-release; treat all pre-1.0 versions as unsupported beyond best-effort.

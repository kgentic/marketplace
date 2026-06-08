# kgentic

The kgentic plugin ecosystem for Claude Code — a curated collection of governance, documentation, and developer-workflow plugins for AI coding agents.

## What's in here

This repo is a thin **plugin marketplace catalog**. The plugins themselves live in their own repos; this catalog is just the discovery surface.

## Install

```
/plugin marketplace add kgentic/marketplace
```

Then install whichever plugins you want:

```
/plugin install policy@kgentic
```

## Plugins

| Plugin | Purpose | Source |
|---|---|---|
| `policy` | Policy enforcement engine — hook-based rule evaluation, approval tracking, and MCP tools for AI coding agents | [`kgentic/policies`](https://github.com/kgentic/policies) |

More plugins coming as the ecosystem grows.

## How this marketplace works

When you `/plugin marketplace add kgentic/marketplace`, Claude Code reads this repo's `.claude-plugin/marketplace.json` and learns where to find each kgentic plugin. When you `/plugin install <plugin>@kgentic`, Claude Code fetches the plugin from its source repo (referenced via git URL in the catalog).

This means:
- Each plugin lives in its own repo with its own release cadence
- This marketplace catalog is updated when a plugin releases a new stable version
- Same plugin can also be installed directly from its source repo if you prefer — see each spoke repo's README

## Reporting issues

- **Marketplace catalog issues** (this repo) — e.g. broken entries, missing plugins: [open an issue here](https://github.com/kgentic/marketplace/issues)
- **Plugin-specific issues** — open issues in the plugin's own repo (linked above)

## Also on Anthropic's marketplace

Some kgentic plugins are also submitted to [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) — Anthropic's official partner directory. Either install path works; both ultimately fetch from the same canonical source.

## License

MIT

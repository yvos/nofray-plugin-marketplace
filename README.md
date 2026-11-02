# NoFray Plugin Marketplace

The official public marketplace for the NoFray plugin for Codex and Claude Code.

It contains only the distributable plugin bundle. The NoFray application and
its users' workspace data are not included.

## Install in Codex

```sh
codex plugin marketplace add yvos/nofray-plugin-marketplace
codex plugin add nofray@nofray-marketplace
```

Codex refreshes the marketplace and updates the plugin automatically when it
starts.

## Install in Claude Code

```sh
claude plugin marketplace add yvos/nofray-plugin-marketplace
settings="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/settings.json" && jq '.extraKnownMarketplaces["nofray-marketplace"].autoUpdate = true' "$settings" > "$settings.tmp" && mv "$settings.tmp" "$settings"
claude plugin install nofray@nofray-marketplace
```

The second command turns on automatic updates for this marketplace, which
Claude Code leaves off for third-party marketplaces. It is the same setting as
**Enable auto-update** under `/plugin` > **Marketplaces**.

The plugin connects only to a NoFray MCP server running locally on the user's
Mac at `127.0.0.1`. See [the plugin instructions](AgentPlugin/README.md) for
the full setup, authentication, and supported-client guidance.

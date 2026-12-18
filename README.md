# mcp-marketplace

Personal Claude Code plugin marketplace. Each plugin wraps a vetted MCP server at a pinned version, so nothing upgrades without a commit here.

## Plugins

| Plugin | What it runs | Pinned version |
| --- | --- | --- |
| `browser-mcp` | [Browser MCP](https://browsermcp.io/) (`@browsermcp/mcp`) | 2.5.0 |

## Install

```bash
claude plugin marketplace add wumbabum/mcp-marketplace
```

```bash
claude plugin install browser-mcp@wumbabum
```

In the desktop app (Code tab): **+** next to the prompt box, then **Add plugins**.

### browser-mcp prerequisites

- Node.js 20+ on your PATH (`npx` must resolve).
- The "Browser MCP" Chrome extension. On first use, check that the six-digit code matches, then click **Allow** in the extension popup.
- Chrome or Chromium-based browsers only.

## Updating a pinned version

1. Check the latest release: `npm view @browsermcp/mcp version`.
2. Update the version in `plugins/browser-mcp/.mcp.json`.
3. Bump `version` in `plugins/browser-mcp/.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json`.
4. Run `claude plugin validate .`, then commit and push.
5. On each machine: `claude plugin marketplace update wumbabum`.

Browser MCP's server and Chrome extension must stay compatible. The extension auto-updates from the Chrome Web Store, so if the server stops connecting after an extension update, bump the pinned server version.

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` and `plugins/<name>/.mcp.json`.
2. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.
3. Run `claude plugin validate .`.

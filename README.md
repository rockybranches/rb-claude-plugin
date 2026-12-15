# Rocky Branches for Claude Code

The Rocky Branches plugin connects Claude Code to your [Rocky Branches](https://app.rockybranches.com) account: your datasets, your services, the platform's skills, and the road-network market area analysis. It is read-only and reaches only your own account.

You need a Rocky Branches account to use it. What the plugin sends and what the platform keeps is on the [Privacy](https://app.rockybranches.com/privacy) page.

## Install

1. Sign in to app.rockybranches.com, open **Account**, and under **Claude and other AI apps** choose **Make a token**. Copy it: it's shown once.
2. In Claude Code:

   ```
   /plugin marketplace add rockybranches/rb-claude-plugin
   /plugin install rocky-branches@rocky-branches
   ```

3. Paste the token when Claude Code asks for it.
4. Run `/rocky-branches:connect` to check.

What the plugin offers, how sign-in works and how to develop it: [plugins/rocky-branches/README.md](plugins/rocky-branches/README.md).

## Layout

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | The marketplace Claude Code reads when you add this repository |
| `plugins/rocky-branches/` | The plugin: manifest, MCP server settings, skills |
| `.github/workflows/validate.yml` | Checks the plugin and marketplace with `claude plugin validate` |

## License

Proprietary, all rights reserved. You may install and run the plugin unmodified with your own Rocky Branches account; see [LICENSE](LICENSE).

## References

- [Claude Code plugins reference](https://code.claude.com/docs/en/plugins-reference)
- [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/latest)

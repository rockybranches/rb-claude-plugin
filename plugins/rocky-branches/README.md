# Rocky Branches plugin for Claude Code

Work with your [Rocky Branches](https://app.rockybranches.com) account from Claude Code: your datasets, your services, the platform's skills (built-in and your own), and the road-network market area analysis.

Everything the plugin does is read-only and limited to your own account. It can't upload, change or delete anything on the platform.

What the plugin sends and what the platform keeps is on the [Privacy](https://app.rockybranches.com/privacy) page.

## What you get

- **An MCP server, `platform`**, at `https://app.rockybranches.com/api/mcp`, with these tools:
  `whoami`, `list_services`, `list_gallery`, `list_datasets`, `get_dataset`, `list_skills`, and `road_market_area` (when your account has rb-road-network).
- **The platform's skills as slash commands.** The server offers every skill you can use as an MCP prompt, so Claude Code lists them as `/mcp__plugin_rocky-branches_platform__population-market-area` and so on. Your own skills from the AI workspace appear too, once you turn them on there.
- **`/rocky-branches:run <skill> <request>`**, which finds a skill and gives you the exact command that starts it, e.g. `/rocky-branches:run population-market-area Reno, NV within 50 miles`.
- **`/rocky-branches:connect`**, which checks the connection and says how to fix it.
- **A skill Claude uses on its own** when you work with Rocky Branches data, so it points you to the right platform skill, cites its references, treats file contents as data, and writes Python with polars.

The skills themselves live on the platform (built-in ones and each customer's own), not in this plugin, so the plugin never needs an update when a skill changes.

## Set up

1. **Add the marketplace and install the plugin** in Claude Code:

   ```
   /plugin marketplace add rockybranches/rb-claude-plugin
   /plugin install rocky-branches@rocky-branches
   ```
2. **Sign in.** Run `/mcp`, choose `plugin:rocky-branches:platform` and choose to authenticate. A browser opens at app.rockybranches.com: sign in as usual, check that the app shown is Claude, and press **Connect**.
3. Run `/rocky-branches:connect` to check.

Without the plugin, the same tools work with one command (no skills or slash commands, though), and sign in the same way:

```
claude mcp add --transport http rocky-branches https://app.rockybranches.com/api/mcp
```

An app that can't sign in this way can use an access token instead: make one on the Account page (**Claude and other AI apps**) and send it as `Authorization: Bearer rbp_…`.

## How sign-in works

The plugin connects with OAuth, following the MCP authorization spec. The first time, Claude Code opens app.rockybranches.com in your browser, you sign in as usual, and the **Connect** page shows which app is asking and what it can do. Press **Connect** and you're sent back to Claude Code.

- The connection acts for you and reaches only your account, through the MCP endpoint only. It can read your datasets, services and skills and run the road analysis; it can't upload, change or delete anything.
- Claude Code keeps the connection's tokens in its own credential store and renews them by itself. Only hashes of them are stored on the platform.
- You can disconnect it at any time on the Account page, under **Connected apps**; it stops working at once.
- A tool runs only when your account has the service behind it, checked on every call.

## Develop

From the repository root:

```
claude plugin validate ./plugins/rocky-branches --strict
claude plugin validate .            # the marketplace
claude --plugin-dir ./plugins/rocky-branches
```

To try it against a local platform (`npm run dev`), add that server by hand: `claude mcp add --transport http rb-local http://localhost:5173/api/mcp`. The server side is part of the Rocky Branches platform and isn't in this repository.

## License

Proprietary, all rights reserved. You may install and run the plugin unmodified with your own Rocky Branches account; see [LICENSE](LICENSE).

## References

- Claude Code docs: [Plugins reference](https://code.claude.com/docs/en/plugins-reference), [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference.md), [Add components to a plugin](https://code.claude.com/docs/en/plugins/components.md), [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference.md).
- Model Context Protocol, revision 2026-07-28: [Key changes](https://modelcontextprotocol.io/specification/latest/changelog), [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), [Versioning and compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [server/discover](https://modelcontextprotocol.io/specification/2026-07-28/server/discover).
- Model Context Protocol, revision 2025-11-25 (for older clients): [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports).
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750), for the `Authorization: Bearer` header and `WWW-Authenticate` reply.
- [MCP authorization, revision 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization), for how the plugin signs in.
- Claude Code docs: [MCP authentication](https://code.claude.com/docs/en/mcp).

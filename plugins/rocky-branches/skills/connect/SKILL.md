---
description: Check that Claude Code is connected to your Rocky Branches account, and say how to fix it if not.
disable-model-invocation: true
allowed-tools: mcp__plugin_rocky-branches_platform__whoami mcp__plugin_rocky-branches_platform__list_services
---

Check the connection to the person's Rocky Branches account.

1. Call the `whoami` tool of the plugin's `platform` MCP server.
2. If it answers, tell the person in two or three short lines which account this is (email, and name or organization if set), when the token stops working, and which services they have (call `list_services` and name those whose access is `active`). Mention that `/rocky-branches:run` starts one of the platform's skills, and that the platform's skills are also listed as `/mcp__plugin_rocky-branches_platform__…` commands.
3. If the tool is missing or the server says the token isn't working, explain how to fix it, in this order:
   - Make a token on https://app.rockybranches.com (Account, then "Claude and other AI apps"). It is shown once.
   - Run `/plugin`, open the Installed tab, choose Rocky Branches and Configure, and paste the token. Then run `/reload-plugins`.
   - Run `/mcp` to check that `plugin:rocky-branches:platform` shows as connected.
   Don't ask the person to paste the token into the chat.

---
description: Check that Claude is connected to your Rocky Branches account, and say how to fix it if not.
disable-model-invocation: true
allowed-tools: mcp__plugin_rocky-branches_platform__whoami mcp__plugin_rocky-branches_platform__list_services
---

Check the connection to the person's Rocky Branches account.

1. Call the `whoami` tool of the plugin's `platform` MCP server.
2. If it answers, tell the person in two or three short lines which account this is (email, and name or organization if set) and which services they have (call `list_services` and name those whose access is `active`). Mention that `/rocky-branches:run` starts one of the platform's skills, and that the platform's skills are also listed as `/mcp__plugin_rocky-branches_platform__…` commands.
3. If the tool is missing or the server says they aren't signed in, explain how to fix it:
   - Run `/mcp`, choose `plugin:rocky-branches:platform` and choose to authenticate. A browser opens at app.rockybranches.com: sign in, check the app shown is Claude, and press Connect.
   - Then run `/rocky-branches:connect` again.
   - They can disconnect Claude at any time on the Account page of app.rockybranches.com, under Connected apps.
   Never ask the person to paste a token or code into the chat.

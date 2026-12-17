---
description: Find one of the Rocky Branches platform's skills, such as population-market-area or road-network-analysis, and the command that starts it.
argument-hint: <skill> <what you want, e.g. population-market-area Reno, NV within 50 miles>
disable-model-invocation: true
---

The person wants to run one of their Rocky Branches platform skills: `$ARGUMENTS`

1. The first word is the skill's command (with or without a leading slash); the rest is what they want done. Call `list_skills` on the plugin's `platform` MCP server to check that the skill exists.
2. If it exists, give them the command that starts it, with their request after it, ready to copy, for example `/mcp__plugin_rocky-branches_platform__population-market-area Reno, NV within 50 miles`. The skill's instructions come with that prompt, which they start themselves.
3. If they gave no command, or there is no such skill, list each skill's command with its one-line description and ask which one they mean.

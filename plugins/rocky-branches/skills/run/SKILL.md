---
description: Start one of the Rocky Branches platform's skills, such as population-market-area or road-network-analysis, with what you want done.
argument-hint: <skill> <what you want, e.g. population-market-area Reno, NV within 50 miles>
disable-model-invocation: true
---

The person wants to run one of their Rocky Branches platform skills: `$ARGUMENTS`

1. The first word is the skill's command (with or without a leading slash); the rest is what they want done. If they gave no command, call `list_skills` on the plugin's `platform` MCP server and ask which one they mean, listing each command with its one-line description.
2. Load the skill's instructions with `use_skill` and follow them for the rest of the request. If there is no such skill, say so and list the ones there are.
3. Use the tools the skill names when they are available. Never make up their results.

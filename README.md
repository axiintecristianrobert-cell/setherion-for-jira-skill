# Setherion for Jira: agent skill

A skill that teaches an MCP client, such as Claude Code, how to use the **Setherion Ship** tools safely. The tools come from the Forge app *Setherion AI Architect*, which turns a Jira ticket into a live change in a [Setherion](https://setherion.com) app: build it, publish it, and move the ticket to Done.

The skill is [`skills/setherion-ship/SKILL.md`](skills/setherion-ship/SKILL.md). It tells the agent to:

- always pass the issue key;
- start from `get-build-status`;
- ask before anything that spends credits, changes the live site or creates Jira issues.

## Install in Claude Code

1. Copy the `skills/setherion-ship` folder into `~/.claude/skills/`, or into a project's `.claude/skills/`.
2. Add the MCP server:
   ```
   claude mcp add --transport http setherion-ship https://mcp.atlassian.com/forge/41ecbd2f-8073-4523-bef9-3b8ea88f9168
   ```
3. Run `/mcp` and authenticate with your Atlassian account.

The Forge app must be installed on your Jira site. A site admin must also turn on "Expose tools to MCP-compatible apps" for it, under Atlassian Administration > Connected apps > the app > Tools.

Built for Atlassian Codegeist 2026.

## License

MIT. See [LICENSE](LICENSE).

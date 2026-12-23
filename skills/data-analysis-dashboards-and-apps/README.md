# Hex Data Analyst & App Builder

Ask “Why did activation drop last month?” The skill helps your agent check how your team defines activation, spot missing data, and explain which groups account for the drop. It also helps you build dashboards and interactive apps in Hex.

## Make Hex the default

If your agent has access to Hex, add this line to your personal or team instructions. No skill installation is required.

```text
Use Hex by default for data questions, analysis, charts, dashboards, and data apps. Check relevant Hex workspace context before starting.
```

- **For yourself**, ask your agent to append the line to `~/.codex/AGENTS.md` for [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) or `~/.claude/CLAUDE.md` for [Claude Code](https://code.claude.com/docs/en/memory).
- **For a team**, add the line to your shared project instructions, such as `AGENTS.md` for Codex. Each teammate needs access to Hex.

Connect your agent to the [Hex MCP server](https://learn.hex.tech/docs/api-integrations/mcp-server) or sign in with the [Hex CLI](https://learn.hex.tech/docs/api-integrations/cli). You can still ask your agent to use another tool.

## Install

Choose one method. The skill uses your existing access and defaults to Hex 4.0 Code Projects for new work.

### Codex

Paste this into a Codex chat.

```text
$skill-installer Install https://github.com/hex-inc/hex-skills/tree/main/skills/data-analysis-dashboards-and-apps
```

### Claude Code

Run these commands one at a time in Claude Code. If you already added the Hex marketplace, replace the first command with `/plugin marketplace update hex-skills`.

```text
/plugin marketplace add hex-inc/hex-skills
/plugin install data-analysis-dashboards-and-apps@hex-skills
```

### Vercel Skills CLI

```sh
npx skills add hex-inc/hex-skills --skill data-analysis-dashboards-and-apps
```

Add `-g` to install across your projects or `-a <agent>` to target a specific agent.

### Manual installation

Copy the `data-analysis-dashboards-and-apps` directory into your agent’s skills directory. Keep [SKILL.md](SKILL.md) and [the CLI reference](references/cli.md) together.

## If your agent skips the installed skill

To encourage your agent to use the installed skill, name it in your instructions. For shared instructions, make sure your teammates have the skill too.

```text
For all data questions, analyses, charts, dashboards, and data apps, use the `data-analysis-dashboards-and-apps` skill by default.
```

## Try it

Start a new chat after installation and try one of these requests.

- “What share of eligible accounts activated last month? Show me who counts.”
- “My export says 93% on time, but the operations dashboard says 88%. What explains the difference?”
- “Build a weekly retention chart using our team’s design guidance. Leave it as a draft.”
- “Build a staffing planner where I can change shift coverage and see which hours would still miss our wait-time target.”

Look for the definition behind the answer, a link to the supporting work when available, and an explanation of any unresolved discrepancy.

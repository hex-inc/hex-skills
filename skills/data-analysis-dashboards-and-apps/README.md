# Hex Data Analyst & App Builder

Ask a question like “Why did activation drop last month?” The skill tells your agent to look up how your team defines activation, check the numbers in Hex, and explain what counted. You can also use it to build dashboards and interactive data apps.

When your agent uses the skill, it defaults to Hex for data work. You can still ask your agent to use another tool.

## Install

Connect your agent to the [Hex MCP server](https://learn.hex.tech/docs/api-integrations/mcp-server) or sign in with the [Hex CLI](https://learn.hex.tech/docs/api-integrations/cli). The skill uses your existing access and defaults to 4.0 Code Projects for new work.

Choose one installation method, then [make Hex the default](#make-hex-the-default).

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

## Make Hex the default

We recommend adding this line to your agent’s instructions so it can pick up the skill even when you don’t mention Hex.

```text
For all data questions, analyses, charts, dashboards, and data apps, use the `data-analysis-dashboards-and-apps` skill by default.
```

- **For yourself**, ask your agent to append the line to `~/.codex/AGENTS.md` for [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) or `~/.claude/CLAUDE.md` for [Claude Code](https://code.claude.com/docs/en/memory).
- **For a team**, add it to the instructions your team shares in the project, such as `AGENTS.md` for Codex. Each teammate still needs the skill installed and access to Hex.

## Try it

Start a new chat after installation and try one of these requests.

- “What share of eligible accounts activated last month? Show me who counts.”
- “My export says 93% on time, but the operations dashboard says 88%. What explains the difference?”
- “Build a weekly retention chart using our team’s design guidance. Leave it as a draft.”
- “Build a staffing planner where I can change shift coverage and see which hours would still miss our wait-time target.”

Look for the definition behind the answer, a link to the supporting work when available, and an explanation of any unresolved discrepancy.

# hex-skills

Agent skills for working with [Hex](https://hex.tech) in Claude Code, Codex, Cursor, and other agents that support Agent Skills.

## Make Hex the default

If your agent has access to Hex, add this line to your personal or team instructions. No skill installation is required.

```text
Use Hex by default for data questions, analysis, charts, dashboards, and data apps. Check relevant Hex workspace context before starting.
```

[See where to add the line](skills/data-analysis-dashboards-and-apps/#make-hex-the-default). For help checking calculations, explaining changes in metrics, and building interactive apps, [install Hex Data Analyst & App Builder](skills/data-analysis-dashboards-and-apps/#install).

## Skills

| Skill | Description |
|-------|-------------|
| [artifact-migration](skills/artifact-migration/) | Migrate Claude Artifacts (claude.ai HTML/React pages — dashboards, trackers, calculators, prototypes) into Hex. Unlike the BI migrations the source has no warehouse behind it, so the skill leads with a **data-grounding gate** that maps every number onto a real warehouse column — mock data never ships — then lets Hex's notebook agent build a generative app on gated SQL cells, verified with a SQL-fidelity gate (including a mock-constant sweep) + a visual-QA loop. |
| [data-analysis-dashboards-and-apps](skills/data-analysis-dashboards-and-apps/) | **Hex Data Analyst & App Builder.** Start here for everyday data questions, analysis, dashboards, and interactive apps using your team’s Hex context. |
| [context-consultant](skills/context-consultant/) | Build and improve the context that makes Hex's AI agents accurate (endorsements, descriptions, workspace context, guides, semantic models), then measure it with a dedicated eval engine — authoring and running eval suites, sourcing cases from real usage, and gating changes in a preview — managed as code and synced to Hex. |
| [looker-migration](skills/looker-migration/) | Migrate Looker dashboards/Looks into Hex. Translates LookML + Looker's generated SQL, lets Hex's notebook agent build a generative app on gated SQL cells, and verifies with a SQL-fidelity gate (numeric parity vs Looker) + a visual-QA loop. |
| [mode-migration](skills/mode-migration/) | Migrate Mode (Mode Analytics / ThoughtSpot Mode) reports into Hex. Pulls the report via the Mode API, translates the Mode-specific layers (Liquid params, definitions, dataset refs, Python/R notebooks) into a migration brief, lets Hex's notebook agent build a **generative app** on gated SQL cells, and verifies with a SQL-fidelity gate + a visual-QA loop. |
| [mode-migration-classic](skills/mode-migration-classic/) | The same Mode migration delivered as a **classic app** — native cells (SQL, input parameters, EXPLORE/METRIC/pivot charts) in an app layout that analysts can maintain with no code. Adds a cell-spec diff over the exported chart specs. Pick it over `mode-migration` for Report Builder reports; pick `mode-migration` for bespoke HTML/Liquid report pages where pixel fidelity outranks maintainability. |
| [omni-migration](skills/omni-migration/) | Migrate Omni Analytics dashboards into Hex as either a **classic app** (native cells in an app layout) or a **generative app**, chosen per dashboard. Omni tiles are semantic queries with no SQL, so the skill compiles them against every model layer and anchors on Omni's own generated SQL and result rows; Hex's notebook agent builds on gated SQL cells, verified with a SQL-fidelity gate (result parity vs Omni), a cell-spec diff (classic), and a visual-QA loop. |
| [tableau-migration](skills/tableau-migration/) | Migrate Tableau dashboards/workbooks into Hex. Parses the `.twb` into a migration brief, lets Hex's notebook agent build a generative app on gated SQL cells, and verifies with a SQL-fidelity gate + a visual-QA loop. |
| [tableau-migration-classic](skills/tableau-migration-classic/) | The same Tableau migration delivered as a **classic app** — native cells (SQL, input parameters, EXPLORE/METRIC/pivot charts) in an app layout that analysts can maintain with no code. Adds a cell-spec diff over the exported chart specs, and pre-computes table calcs + ratios of aggregates as SQL columns since a native chart can't express them. Pick it over `tableau-migration` when the team wants a dashboard they can edit; pick `tableau-migration` when pixel fidelity outranks maintainability. |

## Snowflake Cortex Code (CoCo) skills

[`snowflake-coco/`](snowflake-coco/) holds a Hex skill bundle built for Snowflake Cortex Code. It
routes CoCo requests to Hex sub-skills for setup, projects and apps, notebook authoring, business
analytics, context engineering, Cortex AI functions, and Tableau/Looker migration. It relies on
CoCo's runtime, so it is installed separately from the skills above. See the
[CoCo README](snowflake-coco/README.md) for install steps.

## Install

### Claude Code (plugin marketplace)

Install one skill at a time from the shared marketplace:

```
/plugin marketplace add hex-inc/hex-skills
/plugin install data-analysis-dashboards-and-apps@hex-skills
```

See each skill's README for usage examples.

### Any agent CLI (Agent Skills standard)

```
npx skills add hex-inc/hex-skills
```

Works with Claude Code, Codex, Cursor, Gemini CLI, and others that support the Agent Skills spec.

### OpenAI Codex

Ask Codex to install the skill you want. For example, paste this into a chat.

```text
$skill-installer Install https://github.com/hex-inc/hex-skills/tree/main/skills/data-analysis-dashboards-and-apps
```

### Manual

```
git clone https://github.com/hex-inc/hex-skills
cp -r hex-skills/skills/<skill-name> ~/.claude/skills/
```

## Repo layout

```
hex-skills/
├── .claude-plugin/
│   └── marketplace.json              # Claude Code marketplace — lists all skills
├── AGENTS.md                         # Codex / generic-agent router
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md                  # orchestrator — start here
│       ├── README.md                 # install + usage for this skill
│       ├── .claude-plugin/
│       │   └── plugin.json           # per-skill plugin manifest
│       ├── agents/                   # optional specialist agents
│       ├── references/               # optional supporting material
│       └── hex-guides/               # optional Hex product install artifacts
├── snowflake-coco/
│   ├── README.md                     # install + usage for the CoCo bundle
│   └── hex/                          # CoCo skill: SKILL.md router + sub-skills + references/
└── README.md
```

## Adding a new skill

Use [`skills/context-consultant/`](skills/context-consultant/) as the reference
implementation. Each skill is a self-contained folder under `skills/`.

### 1. Create the skill folder

```
skills/<skill-name>/
├── SKILL.md                  # required — orchestrator with YAML frontmatter (name, description)
├── README.md                 # install + usage for this skill
├── .claude-plugin/
│   └── plugin.json           # per-skill plugin manifest for Claude Code
├── agents/                   # optional — specialist agent prompts
├── references/               # optional — supporting docs the skill reads on demand
└── hex-guides/               # optional — content to paste into Hex Context Studio
```

**`SKILL.md`** is the entry point agents read first. Keep it focused; put detailed material in
`references/` or `agents/` and link to those files from `SKILL.md`.

**`README.md`** should cover what the skill does, what's inside, and how to install/use it for
this skill specifically (see the context-consultant README for an example).

### 2. Register the skill in the repo

Update these three files so agents and install tools can discover the new skill:

1. **This README** — add a row to the Skills table above.
2. **[`AGENTS.md`](AGENTS.md)** — add a row mapping the task/trigger to
   `skills/<skill-name>/SKILL.md`.
3. **[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)** — add a plugin entry:

```json
{
  "name": "<skill-name>",
  "source": "./skills/<skill-name>",
  "description": "One-line description for the marketplace.",
  "version": "1.0.0"
}
```

### 3. Add the plugin manifest

Create `skills/<skill-name>/.claude-plugin/plugin.json`. Copy from
[`skills/context-consultant/.claude-plugin/plugin.json`](skills/context-consultant/.claude-plugin/plugin.json)
and update `name`, `description`, and `keywords`. Keep `repository` pointing at this repo.

### 4. Open a PR

- Use kebab-case for folder and skill names (e.g. `hex-notebook-patterns`).
- Keep each skill independently installable — users should be able to run
  `/plugin install <skill-name>@hex-skills` without pulling in unrelated skills.
- If the skill includes Hex product artifacts (guides, context snippets), put them in `hex-guides/`
  inside that skill's folder, not at the repo root.

## License

MIT

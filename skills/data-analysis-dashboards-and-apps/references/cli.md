# Hex CLI for data work

Use the same analytical guidance as [the main skill](../SKILL.md). Run only the commands the task needs. Examples use shell variables for values from the request and previous commands.

## Workspace and run

Check `hex auth status` and select the intended workspace with `--profile` when needed. Use `--json` for structured output. Check `hex --version` and command-specific `--help` if a command is missing. Older releases may lack Code Projects or context search. Use Hex MCP if permitted, or explain which capability is missing.

Record the task once with `hex agent create-run --intent "$INTENT" --classification analysis --json`. Use `app_building` for app work. Pass the returned `agentChatThreadId` and `runId` as `--agent-thread-id` and `--agent-run-id` on subsequent commands for this task. The intent is visible to workspace admins. Use `hex thread create` only for explicit delegation.

## Workspace context

```bash
hex context search "$QUESTION" --json
hex context search "$TOPIC" --kind guide --json
hex context inspect --refs "$REFS" --json
```

`REFS` is a JSON array. Keep knowledge refs unchanged. Group other refs as shown by `hex context inspect --help`. For example, a guide becomes `[{"kind":"guide","guideIds":["<guideId>"]}]`. Keep the connection ID when grouping table IDs.

## Projects and queries

Use `hex code-project get "$REF" --json` for an existing 4.0 project or `hex code-project create "$TITLE" --json` for a new one. Use the editor URL or `projectRefId` as `REF`. For existing classic notebooks, use `hex project` and `hex cell`.

For warehouse data, choose the matching connection and use the returned `sourceAlias` as `SOURCE`.

```bash
hex connection list --json
hex code-project link-connection "$REF" "$CONNECTION_ID" --json
hex code-project sql "$REF" --source "$SOURCE" --query "$SQL" --json
```

## Charts and apps

Read `hex code-project guide dag` before writing data logic or `hex code-project guide apps` before writing UI code. Inspect existing files with `hex code-project file list` and `hex code-project file read`. File writes replace content. Resolve any `reloadError` before evaluating.

```bash
hex code-project artifact evaluate "$REF" "$ARTIFACT" --json
hex code-project cell create "$REF" chart --name "$TITLE" --spec-file "$SPEC" --json
hex code-project screenshot preview "$REF" --cell-name "$CELL_NAME" -o "$IMAGE"
```

Use `hex code-project cell create --help` for chart specs. Reference the evaluated artifact or use inline SQL without a source for supplied values in local DuckDB. Set `CELL_NAME` to the returned `cellName`.

For a new app, mount the cells with `hex code-project app scaffold`. Choose a layout that suits the task, such as `--layout simulator` for what-if analysis. Discover reusable components with `hex code-project component list "$REF"`. Use `hex code-project cell create --help` for input specs.

After manual UI edits, run `hex code-project app check "$REF"`. Test alternate inputs with `hex code-project artifact evaluate "$REF" "$ARTIFACT" --parameters "$PARAMETERS" --json` without changing saved defaults. This checks the calculation. Check the controls in the running app when possible.

Omit `--cell-name` to capture the full draft. Only run `hex code-project app publish "$REF" --json` when authorized. Use the returned `publishedAppUrl` for the published version.

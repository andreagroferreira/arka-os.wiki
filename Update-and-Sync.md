# Update and Sync

ArkaOS updates happen in two distinct steps because the system has two layers: a **core** (Python engine + Node.js installer + hooks) and **project-level configs** (MCP servers, settings, skills, ecosystem descriptors). Updating one does not automatically update the other — this separation is intentional, so core updates never silently break project configs.

---

## Overview

| Step | Where | Command | Updates |
|------|-------|---------|---------|
| 1 | Terminal | `npx arkaos@latest update` | Core engine, hooks, CLI, skills, config |
| 2 | Inside Claude Code | `/arka update` | MCP configs, settings, ecosystem skills, project descriptors |

Both steps must run to fully sync a machine after a new ArkaOS release.

---

## Step 1: Core Update (Terminal)

Run this in your terminal — outside of any Claude Code session:

```bash
npx arkaos@latest update
```

This downloads and installs:

- Python dependencies (`pyproject.toml`)
- Hook scripts: `SessionStart`, `UserPromptSubmit`, `PostToolUse`, `PreCompact`, `CwdChanged`
- CLI wrapper (`arka-claude`)
- The `/arka` skill
- Constitution and config files (`config/constitution.yaml`)

After this step completes, the sync state is **reset**. The next time you open Claude Code, the `SessionStart` hook detects that core has updated but projects are not yet synced, and shows the update banner.

---

## Step 2: Project Sync (Inside Claude Code)

Open Claude Code in any project and run:

```
/arka update
```

This is an AI-powered sync that runs across all registered projects and ecosystems:

- Updates ecosystem skills to match the new core
- Refreshes project descriptors (stacks, status, paths)
- Rewrites `.mcp.json` per project with correct server configs
- Updates `.claude/settings.local.json` per project
- Generates a sync report showing what changed, what was skipped, and any errors

The sync report is saved to Obsidian and surfaced inline so you can review every change before moving on.

---

## Auto-Detection

When Step 1 has run but Step 2 has not, ArkaOS automatically detects the mismatch via the `SessionStart` hook. At the start of your next Claude Code session, you will see:

```
[arka:update-available] Core vX.Y.Z != synced vX.Y.Z. Run /arka update.
```

This banner appears at the top of every response until the sync is complete. It will not appear again once `/arka update` has been run and the state file is updated.

---

## State Tracking

ArkaOS tracks sync state in:

```
~/.arkaos/sync-state.json
```

This file records:

| Field | Description |
|-------|-------------|
| `version` | The version that was last synced |
| `last_sync` | ISO timestamp of the last successful sync |
| `project_count` | Number of projects synced |
| `skill_count` | Number of skills deployed |
| `errors` | Any errors from the last sync run |

You can inspect this file directly to diagnose sync issues. If it is missing or corrupted, run `npx arkaos@latest update` followed by `/arka update` to rebuild it.

---

## Version Bumping (For Contributors)

When releasing a new version of ArkaOS, all three version files must be updated and must match:

1. `VERSION` — plain text version string
2. `package.json` — npm package version
3. `pyproject.toml` — Python project version

Then follow the full release pipeline:

```bash
# 1. Update VERSION, package.json, pyproject.toml (all must match)

# 2. Commit
git commit -m "chore: bump to vX.Y.Z"

# 3. Push
git push origin master

# 4. Create GitHub release
gh release create vX.Y.Z --title "vX.Y.Z" --notes "..."

# 5. Publish to npm
npm publish --access public

# 6. Verify
npm view arkaos version
```

npm auth is handled via `~/.npmrc`. The npm account is `wizardingcode`. If you encounter a 403, use a temp config with `--userconfig`.

---

## Related

- [Ecosystems](Ecosystems) — how project context is managed per client
- [Creating Projects](Creating-Projects) — MCP auto-configuration during scaffold

# Installation Guide

## Quick Install

```bash
npx arkaos install
```

That's it. The installer auto-detects your AI runtime and configures everything.

## What Gets Installed

| Component | Location | Purpose |
|-----------|----------|---------|
| Python core | `~/.arkaos/` | Synapse engine, workflow runner, agent schemas |
| Hooks | Runtime config | 5 hooks for context injection and session management |
| Skills | `~/.claude/skills/arka-*/` | 250+ department command skills |
| Config | `~/.arkaos/config/` | Constitution, profiles, settings |
| Scheduler | System service | Cognitive Layer (Dreaming + Research) |
| CLI wrapper | `~/.arkaos/bin/` | Branded terminal experience |

## Runtime-Specific Install

```bash
npx arkaos install --runtime claude-code    # Claude Code (default)
npx arkaos install --runtime codex          # Codex CLI
npx arkaos install --runtime gemini         # Gemini CLI
npx arkaos install --runtime cursor         # Cursor
```

### Claude Code (Primary)

Full feature support:
- 5 hooks (SessionStart, UserPromptSubmit, PostToolUse, PreCompact, CwdChanged)
- MCP server integration
- Subagent dispatching
- 1M context window
- Cognitive Layer scheduler

### Codex CLI

- Subagent dispatching
- Sandboxed execution
- AGENTS.md configuration

### Gemini CLI

- Subagent dispatching
- MCP integration
- GEMINI.md configuration
- 1M context window

### Cursor

- Agent mode
- MCP integration
- .cursor/rules configuration

## Custom Path

```bash
npx arkaos install --path /custom/install/path
```

## Force Reinstall

```bash
npx arkaos install --force
```

Overwrites existing configuration. Use when things are broken.

## Verify Installation

```bash
npx arkaos doctor
```

The doctor command checks:
- Python version (needs 3.11+)
- Python dependencies installed
- Hooks configured correctly
- Skills deployed
- Config files present
- Scheduler status

## What the Installer Does (Step by Step)

1. **Detects runtime** — Checks which AI tool is running
2. **Checks Python** — Verifies 3.11+, installs via `uv` or `pip`
3. **Installs Python deps** — Pydantic, PyYAML, Rich, Click, and optional packages
4. **Creates directories** — `~/.arkaos/` with config, hooks, agents, media, vault, logs
5. **Deploys hooks** — Copies hook scripts, replaces path variables
6. **Deploys skills** — Copies all `arka-*` skills to runtime skill directory
7. **Copies config** — Constitution, profiles, settings templates
8. **Installs scheduler** — Platform-specific service (launchd/systemd/schtasks)
9. **Creates profile** — User profile at `~/.arkaos/profile.json`
10. **Writes manifest** — Install manifest for update tracking

## Migrating from v1

```bash
npx arkaos migrate
```

The migration:
- Backs up v1 configuration
- Converts v1 settings to v2 format
- Preserves custom configurations
- Updates hook system
- Deploys new skills

## Uninstall

```bash
npx arkaos uninstall
```

Removes:
- Hooks from runtime
- Skills from runtime
- Scheduler service
- `~/.arkaos/` directory (after confirmation)

Does NOT remove:
- Python itself
- Node.js itself
- Your project files
- Obsidian vault content

## Troubleshooting

### "Python 3.11+ not found"

Install Python 3.11 or newer:
- **macOS**: `brew install python@3.13`
- **Linux**: `sudo apt install python3.13`
- **Windows**: Download from [python.org](https://python.org/downloads/)

### "Permission denied" during install

Don't use `sudo`. ArkaOS installs to user directories only:
```bash
npx arkaos install  # No sudo needed
```

### Hooks not working

Run the doctor:
```bash
npx arkaos doctor
```

If hooks show as missing, force reinstall:
```bash
npx arkaos install --force
```

### Scheduler not starting

Check status:
```bash
arkaos scheduler status
```

On macOS, verify the LaunchAgent:
```bash
launchctl list | grep arkaos
```

On Linux, check systemd:
```bash
systemctl --user status arkaos-scheduler
```

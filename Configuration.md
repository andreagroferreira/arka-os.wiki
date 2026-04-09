# Configuration

ArkaOS configuration lives in `~/.arkaos/` and in your runtime's config directories.

## Directory Structure

```
~/.arkaos/
├── profile.json              # Your user profile
├── keys.json                 # API keys (OpenAI, fal.ai, etc.)
├── sync-state.json           # Update sync tracking
├── ecosystems.json           # Project ecosystem definitions
├── schedules.yaml            # Cognitive Layer schedule config
├── knowledge.db              # Vector DB for institutional memory
├── captures.db               # Raw session captures
├── insights.db               # Actionable insights from Dreaming
├── config/
│   ├── constitution.yaml     # Governance rules
│   ├── hooks/                # Hook scripts (bash)
│   └── settings-template.json
├── logs/
│   ├── scheduler.log         # Scheduler daemon log
│   ├── dreaming/             # Nightly dreaming session logs
│   └── research/             # Daily research session logs
├── cognition/
│   ├── prompts/
│   │   ├── dreaming.md       # Dreaming session prompt
│   │   └── research.md       # Research session prompt
│   └── profiles/
│       └── research-profile.yaml  # Auto-generated research profile
├── bin/
│   └── scheduler-daemon.py   # Scheduler entry point
└── session-digests/          # Compressed session summaries
```

## Hook System

ArkaOS uses 5 hooks that integrate with your AI runtime:

| Hook | When It Fires | What It Does |
|------|--------------|-------------|
| **SessionStart** | Session opens | Branded greeting, version drift check, overnight alerts |
| **UserPromptSubmit** | Every message | Synapse 8-layer context injection (<1ms) |
| **PostToolUse** | After each tool call | Error pattern tracking for gotchas memory |
| **PreCompact** | Before context compression | Session digest preservation + raw capture |
| **CwdChanged** | Directory change | Project/ecosystem detection + insight presentation |

Hook scripts are in `~/.arkaos/config/hooks/`. They're bash scripts that receive input via stdin and output JSON.

### Customizing Hooks

Hooks are deployed from the ArkaOS repository during install/update. If you need to modify them:

1. Edit the deployed hook at `~/.arkaos/config/hooks/<hook-name>.sh`
2. Your changes will be overwritten on next `npx arkaos update`
3. For persistent changes, modify the source in the ArkaOS repo and submit a PR

## MCP Configuration

ArkaOS configures MCP (Model Context Protocol) servers per project via `.mcp.json` files.

### Available MCP Servers

| Server | Purpose | Auto-configured for |
|--------|---------|-------------------|
| **arka-prompts** | Department command routing | All projects |
| **obsidian** | Obsidian vault access | All projects |
| **context7** | Library documentation | All projects |
| **playwright** | Browser automation | Frontend projects |
| **firecrawl** | Web scraping/research | All projects |
| **clickup** | Task management | Projects with ClickUp |
| **sentry** | Error tracking | Projects with Sentry |
| **memory-bank** | Persistent memory | All projects |

### Per-Project MCP

Use the MCP skill to manage project MCP configurations:

```
/mcp apply laravel     # Apply Laravel MCP profile
/mcp apply nuxt        # Apply Nuxt MCP profile
/mcp add playwright    # Add specific MCP server
/mcp remove sentry     # Remove specific MCP server
/mcp list              # List active MCPs
```

## Cognitive Layer Schedule

Edit `~/.arkaos/schedules.yaml` to customize when Dreaming and Research run:

```yaml
schedules:
  dreaming:
    command: dreaming
    prompt_file: "~/.arkaos/cognition/prompts/dreaming.md"
    time: "02:00"        # Change this to your preferred time
    enabled: true         # Set to false to disable
    timeout_minutes: 60

  research:
    command: research
    prompt_file: "~/.arkaos/cognition/prompts/research.md"
    time: "05:00"        # Change this
    enabled: true
    timeout_minutes: 90
```

After editing, restart the scheduler:
```bash
arkaos scheduler stop
arkaos scheduler start
```

## API Keys

Manage API keys for optional integrations:

```bash
npx arkaos keys
```

Keys are stored in `~/.arkaos/keys.json` with restricted permissions (0600).

| Key | Used For |
|-----|----------|
| OpenAI | Embeddings (fastembed fallback) |
| fal.ai | Image generation |
| Firecrawl | Web scraping |
| Sentry | Error tracking |

## Profile

Your user profile at `~/.arkaos/profile.json` stores:
- Display name
- Preferred language
- Timezone
- Behavioral DNA (from Conclave profiling)

## Settings Per Project

Each project can have local settings at `.claude/settings.local.json`:

```json
{
  "permissions": {
    "allow": ["Read", "Write", "Edit", "Bash", "Grep", "Glob"],
    "deny": []
  }
}
```

The `/arka update` sync command manages these automatically.

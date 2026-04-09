# FAQ

## General

### What is ArkaOS?

ArkaOS is an operating system for AI agent teams. It turns your AI coding tool (Claude Code, Codex, Gemini, Cursor) into a full business operations platform with 106 specialized agents across 17 departments.

### How is it different from other AI tools?

Most AI tools give you one generic assistant. ArkaOS gives you an entire company: developers, marketers, designers, financial analysts, strategists, and more. Each agent has a defined role, personality, and expertise. They work in coordinated squads following enterprise workflows, and every output passes through a mandatory Quality Gate.

### Is ArkaOS free?

Yes. ArkaOS is MIT licensed and free to use. You need your own AI runtime subscription (Claude, OpenAI, Google, etc.).

### What AI runtimes are supported?

- **Claude Code** (primary, full feature support)
- **Codex CLI** (supported)
- **Gemini CLI** (supported)
- **Cursor** (supported)

### Does ArkaOS work offline?

The core engine works offline (Python, local files). But the AI runtime needs internet connectivity to function. The Cognitive Layer's Research feature requires internet for web searches.

## Installation

### What are the system requirements?

- Node.js 18+ (or Bun)
- Python 3.11+
- One supported AI runtime
- macOS, Linux, or Windows

### Can I install without Node.js?

No. The installer is an npm package. You need Node.js 18+ to run `npx arkaos install`.

### Does it work on Windows?

Yes. The Python core, Node.js installer, and scheduler all support Windows. The scheduler uses Windows Task Scheduler instead of launchd/systemd.

### How do I update?

Two steps:
```bash
npx arkaos@latest update     # Step 1: update core
/arka update                  # Step 2: sync projects (inside Claude Code)
```

### How do I uninstall?

```bash
npx arkaos uninstall
```

## Usage

### Do I need to learn special commands?

No. Just describe what you need in plain language. ArkaOS routes it automatically. But you CAN use explicit commands like `/dev feature "..."` for precision.

### What language should I use?

ArkaOS matches your language. Write in English, Portuguese, Spanish, or any language — it responds in kind.

### Can I use ArkaOS for non-coding tasks?

Absolutely. ArkaOS has departments for marketing, brand design, finance, strategy, sales, operations, compliance, content, communities, and more. Only 1 of 17 departments is development.

### How does the Quality Gate work?

Every workflow output is reviewed by three agents:
- **Marta** (CQO) — orchestrates the review
- **Eduardo** — checks text quality (spelling, grammar, tone, AI cliches)
- **Francisca** — checks technical quality (code, tests, UX, security)

The verdict is binary: APPROVED or REJECTED. There is no "good enough."

### Can I skip the Quality Gate?

No. It's a non-negotiable rule in the ArkaOS constitution. This is by design — consistent quality requires consistent review.

## Cognitive Layer

### What is the Cognitive Layer?

Three features that make ArkaOS learn over time:
1. **Institutional Memory** — captures and indexes every solution
2. **Dreaming** — nightly self-critique and insight generation
3. **Research** — daily intelligence gathering about your tech stack

### Does it run automatically?

Yes. The scheduler runs Dreaming at 02:00 and Research at 05:00 by default. Your computer needs to be on (or in a state where scheduled tasks can run).

### Can I change the schedule times?

Yes. Edit `~/.arkaos/schedules.yaml`:
```yaml
schedules:
  dreaming:
    time: "03:00"    # Change to your preferred time
  research:
    time: "06:00"
```

### Does it modify my code?

Never. The Dreaming and Research sessions are read-only for code. They can only read files, search the web, and write to Obsidian/knowledge databases. They never commit, push, install packages, or modify project files.

### How do I see what it learned?

- **Obsidian**: Check `WizardingCode Internal/ArkaOS/Dreaming/` and `Research/`
- **Insights**: Automatically presented when you open a project with pending insights
- **Knowledge Base**: Searchable via the vector DB — ArkaOS uses it automatically when relevant

### Can I disable it?

Yes. Set `enabled: false` in `~/.arkaos/schedules.yaml` for either or both features.

## Ecosystems

### What is an ecosystem?

A group of related projects for one client or product. For example, a client might have an API, frontend, admin panel, and docs — these are all part of one ecosystem.

### How do I create an ecosystem?

Add your projects to `~/.arkaos/ecosystems.json`. Each ecosystem needs a name, list of projects (with name, stack, path), and domain.

### Do I need ecosystems?

No. You can use ArkaOS with department commands (`/dev`, `/brand`, etc.) on any project without defining ecosystems. Ecosystems are for managing multiple related projects with dedicated squads.

## Troubleshooting

### ArkaOS doesn't respond to commands

1. Run `npx arkaos doctor` to check installation
2. Verify hooks are installed: check your runtime's hooks configuration
3. Try `npx arkaos install --force` to reinstall

### "Python not found" error

Install Python 3.11+:
- macOS: `brew install python@3.13`
- Linux: `sudo apt install python3.13`
- Windows: Download from python.org

### Scheduler isn't running

Check status:
```bash
arkaos scheduler status
```

If stopped, start it:
```bash
arkaos scheduler start
```

### Insights aren't appearing

1. Check that the scheduler is running
2. Check Dreaming logs: `~/.arkaos/logs/dreaming/`
3. Verify `captures.db` has data: the PreCompact hook needs to capture session data first
4. Insights only appear for projects that were worked on — if you didn't work on a project yesterday, there won't be insights for it

### Context injection seems slow

Synapse should be <1ms. If it feels slow:
1. Check Python is accessible: `python3 --version`
2. Check the hook timeout isn't being hit (default 10s)
3. Run `npx arkaos doctor` to verify dependencies

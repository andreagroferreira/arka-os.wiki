# Cognitive Layer (v2.10)

> The system that makes ArkaOS learn from experience.

---

## Overview

The Cognitive Layer transforms ArkaOS from a stateless command executor into an intelligent system that accumulates knowledge, reflects on its own decisions, and stays ahead of your technology stack — automatically, while you sleep.

It operates on a **24-hour learning cycle** built around three cognitive capabilities:

| Capability | When | Purpose |
|---|---|---|
| **Institutional Memory** | All day | Captures every pattern, solution, and lesson as work happens |
| **Dreaming** | 02:00 | Consolidates daily captures into structured knowledge |
| **Research** | 05:00 | Proactively fetches what matters to your projects |

### The 24-Hour Cycle

```
  08:00 You start work
    |  ArkaOS presents morning briefing (Dreaming + Research reports)
    |
    v
  [DAY] ─────────────────────────────────────────────────────────────────
    |  PreCompact hook captures patterns, decisions, solutions in real-time
    |  Every tool use, every architectural decision, every error and fix
    |
    v
  23:59 Day ends. Captures stored in ~/.arkaos/captures/
    |
    v
  02:00 ── DREAMING ──────────────────────────────────────────────────────
    |  7-phase pipeline consolidates all captures
    |  Self-critique, pattern detection, dual-write to Obsidian + Vector DB
    |  Quality score calculated, evolution metrics updated
    |
    v
  05:00 ── RESEARCH ──────────────────────────────────────────────────────
    |  6-phase pipeline fetches what changed in your stack overnight
    |  Security advisories, framework releases, ecosystem shifts
    |  Cross-referenced with Dreaming output
    |
    v
  08:00 You start work (smarter than yesterday)
```

Each morning ArkaOS knows more than it did the morning before. Over weeks and months, this compounds into a significant institutional advantage.

---

## Institutional Memory

Institutional Memory is the persistent knowledge layer that ensures nothing learned is ever lost — and that knowledge learned in one context is immediately available in all relevant contexts.

### Dual-Write Architecture

Every knowledge entry is written to two stores simultaneously:

```
Knowledge Capture
      |
      v
 ┌────────────────────────────────────────────────┐
 │              Dual-Write Engine                 │
 └──────────────────┬─────────────────────────────┘
                    |
        ┌───────────┴───────────┐
        v                       v
  Obsidian Vault          Vector Database
  (human-readable)        (semantic search)
  
  /knowledge/patterns/    ~/.arkaos/vectordb/
  auth-sanctum.md         embeddings.db
  
  - Markdown format       - Embedded with context
  - Browsable by you      - Searchable by meaning
  - Version controlled    - Cross-project retrieval
  - Linkable to specs     - Similarity scoring
```

Neither store is a backup of the other — they serve complementary roles. Obsidian is for humans to browse and audit. The Vector DB is for ArkaOS to retrieve semantically similar knowledge when approaching a new task.

### Raw Captures During the Day

The `PreCompact` hook fires automatically before each context compaction, extracting knowledge signals from the session:

- Architectural decisions made and their rationale
- Errors encountered and how they were resolved
- Patterns applied (or avoided)
- Configuration discoveries
- Performance optimisations

Captures land in `~/.arkaos/captures/YYYY-MM-DD/` as structured JSON, awaiting the Dreaming pipeline.

### Knowledge Categories

| Category | What it captures |
|---|---|
| `pattern` | Recurring solutions that work well |
| `anti_pattern` | Approaches that consistently cause problems |
| `solution` | Specific fixes for specific problems |
| `architecture` | Structural decisions and their trade-offs |
| `config` | Configuration that solved environment issues |
| `lesson` | Things that should have been done differently |
| `improvement` | Opportunities identified for future work |

### Confidence Scoring

Knowledge entries do not all carry equal weight. Each entry has a `confidence` score that starts at `0.5` and evolves over time:

```
confidence: 0.5   → First capture (unverified)
confidence: 0.65  → Applied successfully a second time
confidence: 0.80  → Consistent across multiple projects
confidence: 0.95  → Validated by multiple stack contexts
```

When ArkaOS retrieves knowledge to assist with a task, entries with higher confidence scores are weighted more heavily and surfaced first.

### Cross-Project Knowledge Transfer

Knowledge is not siloed per project. Each entry is tagged with stack context (e.g., `laravel`, `sanctum`, `api`), enabling semantic retrieval across all projects that share relevant characteristics.

**Real example:**

> You implement Sanctum authentication in Fovory — the exact token scopes, the middleware configuration, the `EnsureFrontendRequestsAreStateful` setup, and the SPA cookie handling. ArkaOS captures this as a `pattern` entry tagged `laravel`, `sanctum`, `auth`, `spa`.
>
> Three weeks later, you start a new Laravel project for ClubeFashion that needs authentication. Before you write a single line, ArkaOS retrieves the Fovory Sanctum pattern (confidence: 0.80) and presents it during planning. You implement it correctly in minutes instead of hours.

This is institutional memory in practice — not documentation you write, but knowledge that accumulates automatically from real work.

---

## Dreaming

Dreaming is the nightly consolidation pipeline that runs at **02:00** via the system scheduler. It processes every capture from the day and transforms raw observations into structured, reusable knowledge.

### The 7-Phase Pipeline

**Phase 1 — Total Collection**

Gathers all raw inputs for the night's processing:
- Git logs from all active projects (what changed and why)
- PreCompact captures from all sessions
- Session history summaries
- Previous Dreaming reports (for trend detection)

No filtering at this stage — everything is collected.

**Phase 2 — Critical Analysis**

An honest self-critique of every decision made during the day. This phase applies the ArkaOS constitution's `self-critique` principle systematically:

- Was the chosen approach the right one?
- Were there simpler alternatives that were overlooked?
- Did any decision introduce technical debt?
- Were quality gates followed correctly?

Critical Analysis is intentionally rigorous. The goal is to surface what could have been better, not to celebrate what went well.

**Phase 3 — Pattern Detection**

Compares today's captures against the existing knowledge base:

- **Promotion:** Solutions applied successfully again elevate their confidence score
- **Anti-pattern flagging:** If the same mistake appears across sessions, it becomes an `anti_pattern` entry
- **Emerging patterns:** Sequences that appear for the first time are held at `confidence: 0.5` until recurrence

**Phase 4 — Curation**

Groups related captures into coherent `KnowledgeEntry` objects. A curation result might combine three separate captures about API error handling into a single structured entry with category, tags, stack context, and a distilled description.

**Phase 5 — Dual-Write**

Writes all curated entries to both stores:

```yaml
# Example entry written to Obsidian
---
category: pattern
confidence: 0.80
stacks: [laravel, sanctum]
projects: [fovory, clubefashion]
created: 2026-04-08
updated: 2026-04-09
---

## Sanctum SPA Authentication Pattern

Configure `EnsureFrontendRequestsAreStateful` before all Sanctum routes.
Set `SESSION_DRIVER=cookie` in production. Always include `withCredentials: true`
in Axios config. Use `sanctum/csrf-cookie` endpoint before first auth request.
```

**Phase 6 — Report**

Generates the Dreaming report presented in the morning briefing:

```
DREAMING REPORT — 2026-04-09 02:00–02:18

Sessions processed:    3
Captures collected:   47
Patterns promoted:     4  (confidence increased)
New entries created:  12
Anti-patterns flagged: 1

Quality Score: 84/100  (+3 from yesterday)

Evolution Metrics:
  Knowledge base size:  847 entries  (+12)
  Avg confidence:       0.71         (+0.02)
  Cross-project hits:   23 this week
```

**Phase 7 — Strategic Reflection**

The final phase generates actionable insights per active project — not observations, but specific recommendations:

```
STRATEGIC INSIGHTS — 2026-04-09

[Fovory]
  → Payment webhook retry logic has failed 3 times this week with the same
    timeout pattern. Recommend adding exponential backoff (see: ops/patterns/
    webhook-retry.md).

[ClubeFashion]
  → CRM migration queries consistently slow on contact search. Pattern match:
    missing composite index on (email, created_at). Confidence: 0.85.

[ArkaOS]
  → PreCompact hook fires 40% more in dev sessions than ops sessions.
    Consider increasing capture granularity for architectural decisions only.
```

These insights are queued for the morning briefing and linked to the relevant project context.

---

## Research

Research is the early-morning intelligence pipeline that runs at **05:00**. Where Dreaming looks inward (what did we do?), Research looks outward (what changed in the world?).

### The 6-Phase Pipeline

**Phase 1 — Profile Update**

Builds the research profile from active project state:

- Active stacks per project (Laravel, Nuxt, Vue, Sanctum, etc.)
- Domains in use (auth, payments, e-commerce, search, etc.)
- Tools configured (GitHub Actions, Forge, Envoyer, etc.)
- Security posture (known vulnerabilities from previous research)

The profile is adaptive — a stack that appears in more projects gets more research depth.

**Phase 2 — Research by Topic**

Executes targeted searches across sources:

| Source type | What it fetches |
|---|---|
| Framework release feeds | New versions of Laravel, Nuxt, Vue, etc. |
| GitHub releases | Dependencies used across active projects |
| Security advisories | CVE feeds filtered to active dependency tree |
| Ecosystem blogs | Architecture patterns, best practices |
| Community signals | StackOverflow patterns, GitHub discussions |

**Phase 3 — Relevance Filtering**

Every item fetched is classified into one of four tiers:

| Tier | Criteria | Action |
|---|---|---|
| `urgent` | Security vulnerability in active dependency | Immediate morning alert |
| `important` | Breaking change or major version in active stack | Highlighted in briefing |
| `informative` | New feature or pattern worth knowing | Listed in briefing |
| `noise` | Unrelated to active projects | Discarded |

Only `urgent`, `important`, and `informative` items reach the briefing.

**Phase 4 — Learning**

For each relevant item, Research does not merely catalogue it — it reads and understands it in the context of active projects:

- Reads release notes and extracts breaking changes
- Maps breaking changes to files in active projects
- Identifies which projects need updates and estimates effort
- Relates new patterns to existing knowledge entries

**Phase 5 — Cross-reference with Dreaming**

Research output is compared against the Dreaming report from the same night:

- If Dreaming flagged a recurring problem and Research found a relevant solution, they are linked
- If Research found a security advisory for a package that Dreaming marked as heavily used, urgency is elevated
- Contradictions between Dreaming lessons and Research findings are flagged for review

**Phase 6 — Intelligence Briefing**

The final output, delivered at morning startup:

```
INTELLIGENCE BRIEFING — 2026-04-09 05:00–05:23

URGENT (1)
  [SECURITY] CVE-2026-1847 — laravel/framework <11.28.0
  Affected projects: Fovory, ClubeFashion
  Severity: High — authenticated SQL injection via raw query builder
  Fix: composer update laravel/framework
  Files at risk: app/Repositories/ContactRepository.php (line 47)

IMPORTANT (2)
  [UPDATE] Nuxt 3.16.0 released
  Affects: ArkaOS Platform, Cascais24Horas
  Notable: `useAsyncData` caching behaviour changed — existing composables
           using `lazy: false` may break. Review before updating.

  [UPDATE] Vue 3.6.0 released
  Affects: All Nuxt projects
  Notable: Vapour mode (opt-in) — no action required, informational

INFORMATIVE (3)
  Laravel Reverb 1.4 — WebSocket memory usage reduced 40%
  Relevant to: job queue implementation in Fovory roadmap

  Tailwind CSS v4.1 — new @starting-style support
  Relevant to: ClubeFashion UI modernisation planned for Q2

  PHP 8.5 RC1 — property hooks stable
  Relevant to: any project upgrading PHP this quarter

Research completed in 23 minutes. Next run: 2026-04-10 05:00.
```

---

## Scheduler

The Cognitive Layer runs on a cross-platform scheduler that integrates with the native OS task management system.

### Platform Support

| Platform | Backend | Config location |
|---|---|---|
| macOS | launchd | `~/Library/LaunchAgents/com.arkaos.*.plist` |
| Linux | systemd | `~/.config/systemd/user/arkaos-*.service` |
| Windows | Task Scheduler | `HKCU\Software\ArkaOS\Schedules` |

Installation configures the appropriate backend automatically. No manual setup required.

### CLI Commands

```bash
# Show status of all scheduled jobs
arkaos scheduler status

# Start all jobs (after installation or if stopped)
arkaos scheduler start

# Stop all jobs (temporarily)
arkaos scheduler stop

# Run a job immediately (for testing or manual trigger)
arkaos scheduler run dreaming
arkaos scheduler run research

# View logs from last run
arkaos scheduler logs dreaming
arkaos scheduler logs research --tail 50
```

### How Jobs Run

Each scheduled job launches a headless Claude Code session with a scoped system prompt. The session has access to:

- `~/.arkaos/` — state, captures, schedules, vector DB
- All configured project paths (from `~/.arkaos/projects.yaml`)
- Obsidian vault (read/write)
- Web access (Research phase only)

Sessions are ephemeral — they start, complete their pipeline, write outputs, and exit. They do not persist in Claude Code's session history.

### Schedule Configuration

Default schedule is defined in `~/.arkaos/schedules.yaml`:

```yaml
# ~/.arkaos/schedules.yaml

dreaming:
  enabled: true
  time: "02:00"
  timezone: "Europe/Lisbon"
  max_duration_minutes: 60

research:
  enabled: true
  time: "05:00"
  timezone: "Europe/Lisbon"
  max_duration_minutes: 90
  sources:
    - github_releases
    - security_advisories
    - framework_blogs
  depth: standard  # standard | deep | minimal
```

To change a schedule time, edit this file and run `arkaos scheduler start` to reload.

---

## The 24-Hour Cycle

Full cycle diagram with timing details:

```
╔══════════════════════════════════════════════════════════════════════════╗
║                    ARKAOS 24-HOUR COGNITIVE CYCLE                       ║
╚══════════════════════════════════════════════════════════════════════════╝

  08:00 ┌─────────────────────────────────────────────────────────────┐
        │  MORNING BRIEFING                                           │
        │  • Dreaming report (what we learned last night)             │
        │  • Research briefing (what changed in the world)            │
        │  • Strategic insights per project                           │
        │  • Urgent alerts surfaced first                             │
        └─────────────────────────────────────────────────────────────┘
             │
             ▼
  [DAY]  ════════════════════════════════════════════════════════════════
             │  Normal work continues
             │
             │  PreCompact Hook fires automatically:
             │  ├─ Captures patterns from session
             │  ├─ Records decisions and rationale
             │  ├─ Logs errors and resolutions
             │  └─ Stores to ~/.arkaos/captures/YYYY-MM-DD/
             │
             │  Multiple sessions throughout the day
             │  Each adds to the capture pool
             │
  23:59  ════════════════════════════════════════════════════════════════
             │  Day ends. Capture pool ready for processing.
             │
             ▼
  02:00  ┌─────────────────────────────────────────────────────────────┐
        │  DREAMING PIPELINE (~15-30 min)                             │
        │                                                             │
        │  1. Total Collection  → gather git logs + captures          │
        │  2. Critical Analysis → honest self-critique                │
        │  3. Pattern Detection → promote/flag/create entries         │
        │  4. Curation          → group into KnowledgeEntries         │
        │  5. Dual-Write        → Obsidian + Vector DB                │
        │  6. Report            → quality score, metrics              │
        │  7. Strategic Reflection → actionable insights              │
        └─────────────────────────────────────────────────────────────┘
             │
             ▼
  05:00  ┌─────────────────────────────────────────────────────────────┐
        │  RESEARCH PIPELINE (~20-40 min)                             │
        │                                                             │
        │  1. Profile Update    → adaptive to active stacks           │
        │  2. Research by Topic → web, GitHub, CVEs                   │
        │  3. Relevance Filter  → urgent/important/informative/noise  │
        │  4. Learning          → reads, understands, relates         │
        │  5. Cross-reference   → links with Dreaming output          │
        │  6. Intelligence Briefing → ready for 08:00                 │
        └─────────────────────────────────────────────────────────────┘
             │
             ▼
  08:00  You start work. ArkaOS is smarter than yesterday.
```

---

## Configuration

### Changing Schedule Times

Edit `~/.arkaos/schedules.yaml` and reload:

```bash
# Edit schedule
nano ~/.arkaos/schedules.yaml

# Reload scheduler
arkaos scheduler stop
arkaos scheduler start

# Verify
arkaos scheduler status
```

### Disabling Individual Features

```yaml
# ~/.arkaos/schedules.yaml

dreaming:
  enabled: false  # Disable nightly consolidation

research:
  enabled: true
  enabled: false  # Disable research
```

You can also disable specific Research sources:

```yaml
research:
  enabled: true
  sources:
    - github_releases       # Keep
    # - security_advisories # Disabled (comment out)
    - framework_blogs       # Keep
```

### Customising the Research Profile

By default, Research infers your profile from active projects. You can extend it manually:

```yaml
# ~/.arkaos/research-profile.yaml

additional_stacks:
  - redis
  - docker
  - github-actions

additional_domains:
  - devops
  - performance

watch_repositories:
  - laravel/framework
  - nuxt/nuxt
  - vuejs/core
  - spatie/laravel-permission

security_threshold: high  # high | medium | low | all
```

### Adjusting Research Depth

```yaml
research:
  depth: deep  # standard (default) | deep | minimal
```

| Depth | Duration | Coverage |
|---|---|---|
| `minimal` | ~10 min | Security advisories only |
| `standard` | ~25 min | Advisories + major releases + key blogs |
| `deep` | ~60 min | Full coverage across all configured sources |

### Obsidian Output Path

```yaml
# ~/.arkaos/config.yaml

obsidian:
  vault_path: ~/Documents/ArkaOS-Knowledge
  dreaming_path: knowledge/dreaming
  research_path: knowledge/research
  patterns_path: knowledge/patterns
```

---

## Evolution Over Time

The Cognitive Layer compounds. Each cycle makes the next cycle more accurate, and cross-project learning accelerates knowledge transfer across your entire portfolio.

### Week 1

The system is calibrating. Confidence scores are low (0.5–0.6). Pattern detection is finding genuine patterns but has little history to compare against. Research is establishing your profile.

**What you notice:** Dreaming reports show many new entries. Research briefings cover broad ground. Morning insights are general.

### Month 3

Knowledge base reaches ~500–800 entries. Confidence scores are differentiating — well-established patterns sit at 0.75–0.85. Research has learned which sources matter for your specific stack. Anti-patterns are well-identified.

**What you notice:** ArkaOS anticipates solutions before you ask. Cross-project hits appear regularly in the briefing. Strategic insights are specific and actionable.

### Month 6

Knowledge base exceeds 1,500 entries. High-confidence patterns (0.90+) are your institutional DNA — the things ArkaOS knows without hesitation. Research is precisely filtered to what matters, with low noise. Dreaming self-critique is identifying systemic improvement opportunities.

**What you notice:** Onboarding a new project is dramatically faster — ArkaOS already knows the stack deeply. Recurring mistakes have been eliminated by pattern reinforcement.

### Year 1

The system has seen your full annual cycle. Seasonal patterns (launch periods, audit seasons, major framework cycles) are understood. Knowledge base contains multi-year institutional memory that would take a human team years to accumulate.

**What you notice:** ArkaOS operates with a depth of context that feels qualitatively different from a stateless assistant. It knows the history of every decision. It knows what to avoid. It knows what your team is good at. It knows what changed in your stack before you do.

---

*Cognitive Layer is part of ArkaOS v2.10. For scheduler installation, see the [Installation Guide](Installation.md). For knowledge base management, see [Institutional Memory Management](Institutional-Memory.md).*

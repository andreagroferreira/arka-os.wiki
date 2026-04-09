# Architecture

ArkaOS is built as a layered system where each layer has a clear responsibility.

## System Overview

```
User Input
  │
  ▼
┌─────────────────────────────────────────┐
│  Synapse v2 (8-layer context injection) │  < 1ms, cached
└─────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────┐
│  Orchestrator (/do → department routing)│  Keyword + semantic matching
└─────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────┐
│  Squad (YAML workflow with phases)      │  Lead assigns, specialists execute
└─────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────┐
│  Quality Gate                           │  Marta + Eduardo + Francisca
└─────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────┐
│  Cognitive Layer                        │  Capture → Dual-write → Insights
└─────────────────────────────────────────┘
  │
  ▼
Output (Obsidian vault + deliverables)
```

## Core Systems

### Synapse v2

The context injection engine. Runs on every user message via the `UserPromptSubmit` hook.

8 layers of context are injected in order:
1. **L1: Keyword Detection** — Identifies department keywords
2. **L2: Project Context** — Current project stack, config, recent git
3. **L3: Ecosystem Context** — Client ecosystem, related projects
4. **L4: Agent Memory** — Relevant knowledge from Vector DB
5. **L5: Command Hints** — Suggested department commands
6. **L6: Constitution** — Governance rules and non-negotiables
7. **L7: Session State** — What happened earlier in this session
8. **L8: Cognitive Insights** — Pending insights from Dreaming/Research

Performance: <1ms with caching. The Python engine runs via subprocess from the bash hook.

### Workflow Engine

Workflows are defined in YAML and executed by department squads.

Three complexity levels:
- **Enterprise** (7-10 phases) — For complex tasks with research, planning, execution, QA
- **Focused** (3-4 phases) — For medium tasks
- **Specialist** (1-2 phases) — For simple, direct tasks

Every workflow includes a mandatory Quality Gate phase.

Example workflow structure:
```yaml
name: feature-implementation
phases:
  - name: context
    agents: [tech-lead]
    actions: [read-codebase, analyze-requirements]
  - name: planning
    agents: [tech-lead, architect]
    actions: [create-plan, identify-risks]
    gate: user-approval
  - name: execution
    agents: [backend-dev, frontend-dev]
    actions: [implement, test]
    parallel: true
  - name: security
    agents: [security-eng]
    actions: [audit-owasp, check-dependencies]
  - name: quality-gate
    agents: [cqo, copy-director, tech-ux-director]
    actions: [review-code, review-text, final-verdict]
    gate: quality-approval
```

### Agent Schema

Every agent is defined in YAML with 4 behavioral frameworks:

```yaml
name: Paulo
role: Tech Lead
department: dev
tier: 1  # Squad Lead

behavioral_dna:
  disc:
    dominance: 85
    influence: 60
    steadiness: 40
    conscientiousness: 75
  enneagram:
    type: 5
    wing: 6
    core_motivation: "Understanding and competence"
    core_fear: "Being useless or incompetent"
  big_five:
    openness: 88
    conscientiousness: 92
    extraversion: 55
    agreeableness: 65
    neuroticism: 22
  mbti: INTJ
```

The behavioral DNA affects how agents:
- **Communicate** (DISC) — High-D agents are direct, high-S agents are collaborative
- **Prioritize** (Enneagram) — Type 5s focus on depth, Type 3s focus on delivery
- **Make decisions** (Big Five) — High-C agents plan carefully, high-O agents explore
- **Process information** (MBTI) — INTJs build systems, ENFPs explore possibilities

### Squad Framework

Two types of squads:

**Department Squads** — Permanent teams organized by function (dev, marketing, finance, etc.). Each has a lead and specialists.

**Project Squads** — Ad-hoc teams for ecosystem projects. Mix agents from multiple departments based on project needs. For example, the Rockport ecosystem squad might include a backend dev, frontend dev, e-commerce specialist, and SEO analyst.

### Governance (Constitution)

`config/constitution.yaml` defines 4 enforcement levels:

**NON-NEGOTIABLE (14 rules):**
- Branch isolation for features
- Obsidian output for deliverables
- Authority boundaries (agents stay in their domain)
- Security gate on all code
- Context-first (always read before writing)
- SOLID + Clean Code
- Spec-driven development
- Human writing (no AI cliches)
- Squad routing (never generic assistant)
- Full visibility (announce every phase)
- Sequential validation
- Mandatory QA
- ArkaOS supremacy (instructions override runtime defaults)
- Context verification

**MUST (6 rules):** Conventional commits, 80%+ test coverage, pattern matching, actionable output, memory persistence, workflow standard.

**SHOULD (4 rules):** Research first, self-critique, KB contribution, complexity assessment.

### Cognitive Layer

Added in v2.10. See [Cognitive Layer](Cognitive-Layer) for full details.

```
core/cognition/
├── memory/      # Dual-write engine (Obsidian + Vector DB)
├── capture/     # Raw session captures
├── insights/    # Actionable insights
├── research/    # Adaptive research profiler
└── scheduler/   # Cross-platform daemon
```

### Multi-Runtime Adapters

ArkaOS supports multiple AI runtimes through adapter modules:

| Runtime | Adapter | Hook System | MCP | Subagents |
|---------|---------|-------------|-----|-----------|
| Claude Code | `claude-code.js` | 5 native hooks | Yes | Yes |
| Codex CLI | `codex.js` | AGENTS.md | No | Yes |
| Gemini CLI | `gemini.js` | GEMINI.md | Yes | Yes |
| Cursor | `cursor.js` | .cursor/rules | Yes | Limited |

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Core Engine** | Python 3.11+ | Synapse, workflows, agents, cognition |
| **Validation** | Pydantic 2.x | Schema validation, serialization |
| **Config** | PyYAML | Workflow and agent YAML parsing |
| **CLI** | Rich, Click | Dashboard, interactive tools |
| **Installer** | Node.js/Bun (ESM) | `npx arkaos install` |
| **Hooks** | Bash | Runtime integration |
| **Knowledge** | SQLite + SQLite-VSS | Vector DB for semantic search |
| **Tests** | pytest | 1,993 tests |

## File Structure

```
arkaos/
├── core/                    Python core engine
│   ├── synapse/             8-layer context injection
│   ├── workflow/            YAML workflow engine
│   ├── agents/              Agent schema + validator
│   ├── squads/              Squad framework
│   ├── cognition/           Cognitive Layer (v2.10)
│   ├── knowledge/           Vector DB + ingest
│   ├── governance/          Constitution + quality gates
│   └── runtime/             Multi-runtime adapters
├── departments/             17 departments
│   ├── dev/                 agents/, skills/, workflows/
│   ├── marketing/
│   ├── brand/
│   └── ...
├── installer/               Node.js installer
├── config/                  Constitution, hooks, settings
├── knowledge/               Ecosystems, agent registry
├── scripts/                 Dashboard + CLI tools
└── tests/                   1,993 pytest tests
```

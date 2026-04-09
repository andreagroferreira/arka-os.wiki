# Getting Started

Welcome to ArkaOS. This guide walks you through your first 10 minutes after installation.

## Prerequisites

Before installing, make sure you have:

- **Node.js 18+** (or Bun) — [download](https://nodejs.org/)
- **Python 3.11+** — [download](https://python.org/)
- One AI runtime:
  - [Claude Code](https://claude.ai/code) (recommended)
  - [Codex CLI](https://github.com/openai/codex)
  - [Gemini CLI](https://github.com/google-gemini/gemini-cli)
  - [Cursor](https://cursor.com)

## Step 1: Install

```bash
npx arkaos install
```

The installer auto-detects your runtime and sets up:
- Python dependencies
- 5 session hooks (context injection, error tracking, session management)
- 250+ department skills
- Cognitive Layer scheduler
- CLI wrapper (`arka-claude`)

You'll see a summary of what was installed when it completes.

## Step 2: Open Your AI Tool

Open Claude Code (or your chosen runtime). You should see the ArkaOS branded greeting with a personalized welcome message.

## Step 3: Try a Command

Just describe what you need in plain language:

```
"validate my SaaS idea for a scheduling tool"
```

ArkaOS routes it to the right department automatically. Or use explicit commands:

```
/dev feature "add user authentication with Sanctum"
/brand identity "create brand for my fitness app"
/fin budget "plan Q3 budget for 50k revenue target"
/strat analyze "competitor analysis for AI coding tools"
/ecom audit "full store audit for my Shopify store"
```

## Step 4: Understand the Flow

Every request follows this path:

```
Your request
  → Synapse (context analysis in <1ms)
  → Department routing (right squad selected)
  → Squad execution (specialists collaborate)
  → Quality Gate (3 reviewers: Marta, Eduardo, Francisca)
  → Output delivered to you
```

## Real-World Examples

### Example 1: Building a Feature

```
You: "add stripe subscription billing to the API"

What happens:
1. Routes to /dev department
2. Paulo (Tech Lead) plans: models, migrations, controllers, tests
3. Presents plan for your approval
4. Ana (Backend) implements with TDD
5. Sofia (Security) audits for OWASP vulnerabilities
6. Francisca (Tech QA) reviews code quality
7. You get: tested, secure implementation with docs
```

### Example 2: Creating a Brand

```
You: "create a complete brand identity for a fintech startup called PayFlow"

What happens:
1. Routes to /brand department
2. Valentina (Creative Director) leads the process
3. Mateus (Strategist) defines positioning, archetype, voice
4. Isabel (Visual Designer) creates color palette, logo concepts
5. Rafael (Motion Designer) plans brand animations
6. Eduardo (Copy QA) reviews all text for quality
7. You get: brand guidelines, color system, logo concepts, tone of voice
```

### Example 3: Financial Analysis

```
You: "evaluate if we should raise a seed round at 5M valuation"

What happens:
1. Routes to /fin department
2. Helena (CFO) leads the analysis
3. DCF valuation model with 3 scenarios
4. Unit economics breakdown
5. Investor pitch preparation with BATNA analysis
6. You get: go/no-go recommendation with financial models
```

## What's Next?

- **[Departments & Agents](Departments)** — Explore all 17 departments
- **[Cognitive Layer](Cognitive-Layer)** — How ArkaOS learns from your work
- **[Ecosystem Management](Ecosystems)** — Managing multiple client projects
- **[Configuration](Configuration)** — Customize hooks, MCP, settings

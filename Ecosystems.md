# Ecosystems

An **ecosystem** in ArkaOS is a group of related projects that belong to a single client or product. Instead of managing each project in isolation, ArkaOS treats the full portfolio as a single operational unit — with a dedicated squad, shared context, and unified command interface.

---

## What Is an Ecosystem?

Each ecosystem represents one client or product line, containing all its repositories, services, and moving parts. ArkaOS assigns a **dedicated squad** to every ecosystem, with specialized roles tuned to that client's stack, domain, and goals.

Key properties of an ecosystem:

- One client or product, many projects
- One dedicated squad with pre-configured roles
- Context loads automatically when you enter a project directory
- Overnight insights and reports are scoped per ecosystem
- A single command opens the full orchestrator

---

## Context Auto-Loading (CwdChanged Hook)

When you `cd` into any project directory that belongs to a registered ecosystem, ArkaOS automatically loads the relevant context via the **CwdChanged hook**. This means:

- The correct squad is activated
- Project-specific MCP servers connect
- Relevant specs, tasks, and recent changes are surfaced
- No manual setup required — context follows you

---

## Overnight Insights

Each ecosystem gets tailored async reports generated while you're away:

- Open PRs and blocked tasks
- Performance and error trends
- Dependency updates
- Suggested next actions scoped to that client's priorities

---

## Active Ecosystems

| Ecosystem | Projects | Domain |
|-----------|----------|--------|
| **Rockport** | API, frontend, admin, docs | E-commerce |
| **Fovory** | Supplier sync, Shopify theme | Marketplace |
| **ClubeFashion** | CRM, store, API, migration (6 projects) | Fashion retail |
| **EDP** | Portal, API, analytics | Energy sector |
| **ZugaTV** | Frontend | Media / streaming |

---

## How to Use Ecosystems

Each ecosystem has a dedicated slash command that opens its orchestrator. The orchestrator presents the available squad roles and asks for your task.

```
/rockport          — opens Rockport ecosystem orchestrator
/fovory            — opens Fovory ecosystem
/clubefashion      — opens ClubeFashion ecosystem
/edp               — opens EDP ecosystem
/zugatv            — opens ZugaTV ecosystem
```

You can also pass a task directly inline:

```
/rockport fix "CORS issue on product API"
/fovory feature "add bulk supplier import"
/edp report "weekly analytics summary"
```

The orchestrator routes the task to the correct specialist agent within the squad, applies the relevant department workflow, and runs the Quality Gate before surfacing output.

---

## Ecosystem Registration

Ecosystems are defined in `knowledge/ecosystems.json`. Each entry specifies:

- Client/product name
- List of projects (name, path, stack, status)
- Squad configuration
- MCP server mappings
- Obsidian vault links

To register a new ecosystem, add an entry to `knowledge/ecosystems.json` and optionally create a dedicated ecosystem skill for a custom `/command`. See [Creating Projects](Creating-Projects) for the scaffolding flow.

---

## Ecosystem vs. Department Commands

| Use case | Command style |
|----------|---------------|
| Client-specific work | `/rockport`, `/fovory`, etc. |
| Cross-client dev work | `/dev`, `/ops`, `/pm` |
| Strategy across all clients | `/strat` |
| New project in an ecosystem | `/dev scaffold` |

Ecosystem commands take priority — they carry pre-loaded client context that department commands do not have.

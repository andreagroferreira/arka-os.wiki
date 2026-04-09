# Creating Projects

ArkaOS includes a full project scaffolding system that creates production-ready codebases from real git template repositories. A single command handles cloning, dependency installation, environment configuration, MCP setup, Herd linking, and Obsidian registration.

---

## Command

```
/dev scaffold
```

This invokes the **Dev department scaffolding workflow**, which walks through the project creation flow with full visibility at each step.

---

## Supported Stacks

| Stack | Output directory | Template source |
|-------|-----------------|-----------------|
| Laravel | `~/Herd/` | Private Laravel template repo |
| Nuxt | `~/Work/` | Private Nuxt template repo |
| Vue | `~/Work/` | Private Vue template repo |
| React | `~/Work/` | Private React template repo |
| Next.js | `~/Work/` | Private Next.js template repo |

---

## Scaffolding Rules

- **Laravel projects always go to `~/Herd/`** — automatic HTTPS via Laravel Herd
- **Nuxt, Vue, React, Next.js always go to `~/Work/`**
- Each stack has one fixed template repository — no freeform setup
- The project name is derived from the client name or task description
- All steps are automated: clone, install, configure, link, commit

---

## What Happens During Scaffolding

Here is a real example of the full flow:

```
You: /dev scaffold "new Laravel project for client Acme"

ArkaOS:
1. Clones Laravel template to ~/Herd/acme
2. Runs composer install
3. Configures .env with project name
4. Links in Laravel Herd (automatic HTTPS)
5. Configures MCP servers (laravel-boost, obsidian, etc.)
6. Creates Obsidian project page
7. Initial git commit
8. Ready to code!
```

Each step is announced before execution. If any step fails, the squad surfaces the error with context and a recovery path — no silent failures.

---

## Step-by-Step Breakdown

### 1. Clone Template

The appropriate template repo is cloned into the target directory with the project name. No manual `git init` or boilerplate copying.

### 2. Install Dependencies

- Laravel: `composer install`
- Nuxt/Vue/React/Next.js: `npm install` or `bun install`

### 3. Configure Environment

`.env` is generated from `.env.example` and pre-filled with:
- Application name
- Local database credentials
- Project-specific values

### 4. Laravel Herd Linking (Laravel only)

The project is registered with Laravel Herd, providing automatic HTTPS at `https://acme.test` with zero nginx config.

### 5. MCP Server Configuration

ArkaOS auto-configures MCP servers based on the stack:

| Stack | MCP servers added |
|-------|------------------|
| Laravel | `laravel-boost`, `obsidian`, `clickup` |
| Nuxt/Vue | `nuxt-mcp`, `obsidian`, `clickup` |
| React/Next.js | `obsidian`, `clickup` |

The `.mcp.json` file is written to the project root. Use `/mcp` to manage servers later.

### 6. Obsidian Project Page

A new page is created in the Obsidian vault under the client or project area, with frontmatter pre-filled: stack, status, paths, team, links.

### 7. Initial Git Commit

```
git commit -m "chore: initial scaffold from ArkaOS template"
```

The project is ready for feature branches immediately.

---

## Registering a New Project as an Ecosystem

Once a project exists, you can promote it to a full ecosystem for dedicated squad access:

1. Add an entry to `knowledge/ecosystems.json` with the project definition
2. Optionally create a dedicated ecosystem skill for a `/clientname` command
3. Or use the project directly with department commands (`/dev`, `/ops`, `/pm`)

For most new projects, starting with department commands and adding a dedicated ecosystem skill later (once the project grows) is the recommended path.

---

## Related

- [Ecosystems](Ecosystems) — how client ecosystems work
- [Update and Sync](Update-and-Sync) — keeping MCP configs in sync after updates

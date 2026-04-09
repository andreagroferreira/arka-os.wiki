# CLI Reference

## Terminal Commands

These commands run in your regular terminal (not inside Claude Code).

### Installation & Management

| Command | Description |
|---------|-------------|
| `npx arkaos install` | Fresh install, auto-detects runtime |
| `npx arkaos install --runtime <name>` | Install for specific runtime |
| `npx arkaos install --force` | Force reinstall (overwrites config) |
| `npx arkaos install --path <dir>` | Install to custom directory |
| `npx arkaos update` | Update to latest version |
| `npx arkaos migrate` | Migrate from v1 to v2 |
| `npx arkaos doctor` | Health check |
| `npx arkaos uninstall` | Remove ArkaOS |

### Dashboard & Keys

| Command | Description |
|---------|-------------|
| `npx arkaos dashboard` | Start monitoring dashboard (React + FastAPI) |
| `npx arkaos keys` | Manage API keys |

### Scheduler

| Command | Description |
|---------|-------------|
| `arkaos scheduler status` | Show scheduler state, schedules, last runs |
| `arkaos scheduler start` | Start the scheduler daemon |
| `arkaos scheduler stop` | Stop the scheduler daemon |
| `arkaos scheduler run dreaming` | Run Dreaming manually (for testing) |
| `arkaos scheduler run research` | Run Research manually (for testing) |
| `arkaos scheduler logs` | View recent scheduler logs |

## In-Session Commands

These commands work inside your AI runtime (Claude Code, Codex, Gemini, Cursor).

### Main Orchestrator

| Command | Description |
|---------|-------------|
| `/arka` | Main orchestrator, routes natural language |
| `/arka update` | Sync all project configs after core update |
| `/arka status` | System status |
| `/arka conclave` | Start advisor board profiling |
| `/arka conclave ask` | Ask all advisors |
| `/arka conclave debate` | Advisors debate a topic |

### Development (`/dev`)

| Command | Description |
|---------|-------------|
| `/dev feature "desc"` | Plan and implement a feature |
| `/dev fix "desc"` | Debug and fix an issue |
| `/dev review` | Code review recent changes |
| `/dev api "desc"` | Design and build API endpoints |
| `/dev architecture "desc"` | Architecture decision |
| `/dev security-audit` | OWASP security audit |
| `/dev test` | Run tests and report |
| `/dev scaffold "desc"` | Scaffold new project |
| `/dev refactor "desc"` | Refactor code |

### Marketing (`/mkt`)

| Command | Description |
|---------|-------------|
| `/mkt seo-audit "url"` | Full SEO audit |
| `/mkt growth-loop "desc"` | Design growth loop |
| `/mkt email-flow "desc"` | Create email sequence |
| `/mkt content-calendar` | Plan content calendar |
| `/mkt social-strategy "desc"` | Social media strategy |

### Brand (`/brand`)

| Command | Description |
|---------|-------------|
| `/brand identity "desc"` | Full brand identity |
| `/brand naming "desc"` | Brand naming |
| `/brand voice "desc"` | Brand voice definition |
| `/brand mockup "desc"` | Create mockups |
| `/brand logo "desc"` | Logo concepts |

### Finance (`/fin`)

| Command | Description |
|---------|-------------|
| `/fin dcf` | DCF valuation model |
| `/fin unit-economics` | Unit economics analysis |
| `/fin budget "desc"` | Budget planning |
| `/fin investor-prep "desc"` | Investor pitch preparation |

### Strategy (`/strat`)

| Command | Description |
|---------|-------------|
| `/strat brainstorm "topic"` | Structured brainstorming |
| `/strat competitive-analysis "desc"` | Competitor analysis |
| `/strat five-forces "industry"` | Porter's Five Forces |
| `/strat blue-ocean "desc"` | Blue Ocean strategy |
| `/strat bmc "desc"` | Business Model Canvas |

### E-Commerce (`/ecom`)

| Command | Description |
|---------|-------------|
| `/ecom store-audit` | Full store audit (5 parallel agents) |
| `/ecom cro "desc"` | Conversion rate optimization |
| `/ecom pricing "desc"` | Pricing strategy |
| `/ecom product-listing "desc"` | Optimize product listings |

### Knowledge (`/kb`)

| Command | Description |
|---------|-------------|
| `/kb ingest "url"` | Ingest YouTube, PDF, web, audio |
| `/kb research "topic"` | Deep research on a topic |
| `/kb persona-build "source"` | Build persona from content |
| `/kb search "query"` | Search knowledge base |

### Operations (`/ops`)

| Command | Description |
|---------|-------------|
| `/ops gdpr-compliance` | GDPR compliance audit |
| `/ops sop "process"` | Create Standard Operating Procedure |
| `/ops automation "desc"` | Process automation |
| `/ops risk "desc"` | Risk assessment |

### SaaS (`/saas`)

| Command | Description |
|---------|-------------|
| `/saas validate "idea"` | SaaS idea validation |
| `/saas metrics` | SaaS metrics dashboard |
| `/saas plg "desc"` | PLG strategy |
| `/saas pricing "desc"` | SaaS pricing model |

### Ecosystem Commands

| Command | Description |
|---------|-------------|
| `/rockport` | Rockport ecosystem |
| `/fovory` | Fovory ecosystem |
| `/clubefashion` | ClubeFashion ecosystem |
| `/edp` | EDP ecosystem |
| `/zugatv` | ZugaTV ecosystem |
| `/platform-arka` | ArkaOS self-management |
| `/wizardingcode` | WizardingCode internal |

### MCP Management

| Command | Description |
|---------|-------------|
| `/mcp apply <profile>` | Apply MCP profile (laravel, nuxt, react) |
| `/mcp add <server>` | Add MCP server to project |
| `/mcp remove <server>` | Remove MCP server |
| `/mcp list` | List active MCP servers |

## Python CLI Tools

Standalone analysis tools. No dependencies beyond Python stdlib.

```bash
python scripts/tools/headline_scorer.py "Your Headline" --json
python scripts/tools/seo_checker.py page.html --json
python scripts/tools/dcf_calculator.py --revenue 1000000 --growth 20 --json
python scripts/tools/rice_prioritizer.py features.json --json
python scripts/tools/saas_metrics.py --new-mrr 50000 --json
python scripts/tools/tech_debt_analyzer.py src/ --json
python scripts/tools/brand_voice_analyzer.py content.txt --json
python scripts/tools/okr_cascade.py growth --json
```

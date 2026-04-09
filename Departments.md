# ArkaOS Departments

> 17 departments. 62 agents. ~190 commands. Every business domain covered.

ArkaOS routes every request through a specialized department squad. No request is handled by a generic assistant — each one lands with agents who have domain-specific behavioral DNA (DISC + Enneagram + Big Five + MBTI) and enterprise framework knowledge.

---

## Table of Contents

| # | Department | Prefix | Lead | Agents |
|---|-----------|--------|------|--------|
| 1 | [Development](#1-development-dev) | `/dev` | Paulo | 10 |
| 2 | [Marketing & Growth](#2-marketing--growth-mkt) | `/mkt` | Luna | 4 |
| 3 | [Brand & Design](#3-brand--design-brand) | `/brand` | Valentina | 4 |
| 4 | [Finance & Investment](#4-finance--investment-fin) | `/fin` | Helena | 3 |
| 5 | [Strategy & Innovation](#5-strategy--innovation-strat) | `/strat` | Tomas | 3 |
| 6 | [E-Commerce](#6-e-commerce-ecom) | `/ecom` | Ricardo | 4 |
| 7 | [Knowledge Management](#7-knowledge-management-kb) | `/kb` | Clara | 3 |
| 8 | [Operations & Automation](#8-operations--automation-ops) | `/ops` | Daniel | 4 |
| 9 | [Project Management](#9-project-management-pm) | `/pm` | Carolina | 3 |
| 10 | [SaaS & Micro-SaaS](#10-saas--micro-saas-saas) | `/saas` | Tiago | 4 |
| 11 | [Landing Pages & Funnels](#11-landing-pages--funnels-landing) | `/landing` | Ines | 4 |
| 12 | [Content & Viralization](#12-content--viralization-content) | `/content` | Rafael | 4 |
| 13 | [Communities & Groups](#13-communities--groups-community) | `/community` | Beatriz | 2 |
| 14 | [Sales & Negotiation](#14-sales--negotiation-sales) | `/sales` | Miguel | 2 |
| 15 | [Leadership & People](#15-leadership--people-lead) | `/lead` | Rodrigo | 2 |
| 16 | [Organization & Teams](#16-organization--teams-org) | `/org` | Sofia | 1 |
| 17 | [Quality Gate](#17-quality-gate) | *(automatic)* | Marta (CQO) | 3 |

---

## 1. Development (`/dev`)

**Lead:** Paulo (Engineering Lead) | **Agents:** 10 | **Frameworks:** SOLID, DDD, TDD, DORA, OWASP, Clean Code

The Development department handles every stage of the software lifecycle — from greenfield feature work to legacy refactoring, security audits, CI/CD pipelines, and AI/RAG integrations. Paulo leads a 9-specialist team with full-stack coverage across Laravel, Vue/Nuxt, React/Next.js, and Python.

### Key Commands

| Command | Description |
|---------|-------------|
| `/dev feature` | Build a new feature end-to-end (spec → implementation → tests) |
| `/dev fix` | Diagnose and resolve bugs with root cause analysis |
| `/dev review` | Code review with SOLID, security, and performance checks |
| `/dev api` | Design and implement REST or GraphQL APIs |
| `/dev architecture` | Architect systems using DDD, CQRS, hexagonal patterns |
| `/dev security-audit` | OWASP-based security audit of endpoints and data flows |
| `/dev test` | Write unit, feature, and integration tests (80%+ coverage target) |
| `/dev ci-cd` | Configure GitHub Actions, Docker, deployment pipelines |
| `/dev refactor` | Restructure code to meet Clean Code and SOLID standards |
| `/dev rag-build` | Build Retrieval-Augmented Generation pipelines |
| `/dev agent-build` | Scaffold and configure AI agents within the ArkaOS framework |
| `/dev scaffold` | Bootstrap new projects from validated templates |

### Real-World Example

**User:** `/dev feature "add user authentication with Sanctum"`

**Paulo (Engineering Lead):**
> Understood. Routing to the full-stack team. This covers API token issuance, SPA cookie auth, middleware guards, Form Request validation, and feature tests. Running the 7-phase workflow.

**Phase 1 — Spec Review:** Authentication scope confirmed: Sanctum SPA + API token modes. Checking existing User model for fillables and casts.

**Phase 2 — Implementation:**
- `AuthController` with login/logout/refresh
- `LoginRequest` Form Request with rate limiting
- Sanctum middleware registered on API routes
- Personal access token scopes defined

**Phase 3 — Tests:**
```
PASS  Tests\Feature\Auth\LoginTest
PASS  Tests\Feature\Auth\LogoutTest
PASS  Tests\Feature\Auth\TokenScopeTest
Coverage: 94%
```

**Marta (Quality Gate):** APPROVED — implementation follows SOLID, no raw SQL, tests cover happy path + edge cases.

---

## 2. Marketing & Growth (`/mkt`)

**Lead:** Luna (Growth Lead) | **Agents:** 4 | **Frameworks:** AARRR, Growth Loops, Schwartz Persuasion, PLG, STEPPS

The Marketing department drives acquisition, activation, and retention using data-driven growth frameworks. Luna's team covers SEO, paid media, email automation, and product-led growth strategy — always grounded in funnel metrics and conversion evidence.

### Key Commands

| Command | Description |
|---------|-------------|
| `/mkt seo-audit` | Technical + on-page SEO audit with prioritised action list |
| `/mkt paid-campaign` | Design paid acquisition campaigns (Meta, Google, LinkedIn) |
| `/mkt email-flow` | Build automated email sequences for onboarding or nurture |
| `/mkt growth-loop` | Design viral or retention loops using AARRR frameworks |
| `/mkt programmatic-seo` | Build programmatic SEO systems for scalable organic traffic |
| `/mkt social-strategy` | Platform-specific social media strategy and content cadence |
| `/mkt content-calendar` | Monthly content calendar aligned to growth objectives |
| `/mkt ab-test` | Design A/B tests for landing pages, emails, or ads |

### Real-World Example

**User:** `/mkt growth-loop "design PLG acquisition funnel"`

**Luna (Growth Lead):**
> On it. Designing a Product-Led Growth acquisition loop using the AARRR framework + growth loop architecture. This will cover the viral mechanism, activation trigger, and retention hook.

**Output:**

**Acquisition Loop — Freemium Invite Model**
- User signs up free → completes core action → shares output (viral artefact)
- Invite link embedded in artefact → new user activation
- Loop coefficient target: k > 1.1

**Activation Gate**
- "Aha moment" defined: user creates first AI-generated report within 5 min
- Onboarding email sequence: 3 emails over 48h, each nudging toward aha moment

**Retention Hook**
- Weekly digest email with personalised insights
- In-app streak mechanic tied to core feature usage

**Metrics to track:** Activation rate, viral coefficient (k), D7/D30 retention, CAC payback.

---

## 3. Brand & Design (`/brand`)

**Lead:** Valentina (Creative Director) | **Agents:** 4 | **Frameworks:** Primal Branding, StoryBrand, Brand Archetypes, Nielsen Heuristics, Atomic Design, Laws of UX

The Brand department builds complete brand identities — from naming and visual language to voice, design systems, and video production direction. Valentina's team ensures every brand expression is strategically grounded and visually coherent.

### Key Commands

| Command | Description |
|---------|-------------|
| `/brand identity` | Full brand identity system (archetype, positioning, visual language) |
| `/brand naming` | Brand name generation with linguistic and trademark screening |
| `/brand voice` | Brand voice and tone guide with copy examples |
| `/brand design-system` | Atomic design system with tokens, components, and usage rules |
| `/brand mockup` | High-fidelity UI or marketing mockup direction |
| `/brand logo` | Logo concept brief and creative direction |
| `/brand color-palette` | Colour palette with psychological rationale and accessibility check |
| `/brand product-photoshoot` | Art direction for product photography |
| `/brand brand-video` | Brand video concept, script, and shot list |

### Real-World Example

**User:** `/brand identity "fintech startup called PayFlow"`

**Valentina (Creative Director):**
> Starting a full brand identity sprint for PayFlow. Assigning: Brand Strategist (archetype + positioning), Visual Designer (palette + typography), Copywriter (voice + tagline).

**Brand Archetype:** Ruler + Sage — conveys authority, clarity, and financial mastery.

**Positioning Statement:**
> For ambitious SMBs who are tired of fragmented finance tools, PayFlow is the payment intelligence platform that gives you a CFO-level view in one dashboard.

**Visual Language:**
- Primary: Deep Sapphire `#0F2B6B` — trust, depth
- Accent: Electric Teal `#00D4B4` — innovation, flow
- Neutral: Slate White `#F8FAFC`
- Typography: Inter (UI) + Playfair Display (headlines)

**Voice:** Direct, precise, empowering. Never jargon-heavy. Speaks to founders, not accountants.

**Tagline:** *"Money, finally clear."*

---

## 4. Finance & Investment (`/fin`)

**Lead:** Helena (CFO) | **Agents:** 3 | **Frameworks:** Damodaran DCF, Unit Economics, COSO ERM, Investor Narrative

The Finance department handles financial modelling, investor preparation, budget planning, risk analysis, and bank negotiations. Helena leads with CFO-level rigour — every output is board-ready.

### Key Commands

| Command | Description |
|---------|-------------|
| `/fin dcf` | Discounted Cash Flow valuation model with sensitivity tables |
| `/fin unit-economics` | LTV, CAC, payback period, contribution margin analysis |
| `/fin budget` | Annual or quarterly budget with department-level breakdown |
| `/fin investor-prep` | Investor pitch narrative, data room checklist, Q&A prep |
| `/fin bank-negotiation` | Loan structuring, term sheet review, negotiation strategy |
| `/fin financial-report` | Monthly/quarterly P&L, cash flow, and balance sheet report |
| `/fin risk-analysis` | COSO ERM risk register with mitigation strategies |

### Real-World Example

**User:** `/fin dcf --revenue 1000000 --growth 20`

**Helena (CFO):**
> Running DCF valuation. Base revenue: €1,000,000. Growth rate: 20% YoY. Applying Damodaran methodology with 3 scenarios.

| Scenario | 5Y Revenue CAGR | EBIT Margin | Terminal Growth | WACC | Enterprise Value |
|----------|----------------|-------------|----------------|------|-----------------|
| Bear | 12% | 15% | 2% | 14% | €3.2M |
| Base | 20% | 22% | 3% | 12% | €6.8M |
| Bull | 28% | 30% | 4% | 10% | €14.1M |

**Key assumptions:** SaaS cost structure, 80% gross margin, capex-light model.

**Recommendation:** Base case valuation of €6.8M is defensible for a seed/pre-Series A raise. Strengthen with 12-month actuals before presenting to institutional investors.

---

## 5. Strategy & Innovation (`/strat`)

**Lead:** Tomas (Strategy Director) | **Agents:** 3 | **Frameworks:** Porter's Five Forces, Blue Ocean, Business Model Canvas, Wardley Mapping, 7 Powers

The Strategy department provides rigorous competitive and market analysis to support high-stakes decisions. Tomas applies proven strategy frameworks to identify differentiation opportunities, validate business models, and map competitive dynamics.

### Key Commands

| Command | Description |
|---------|-------------|
| `/strat five-forces` | Porter's Five Forces competitive analysis |
| `/strat blue-ocean` | Blue Ocean strategy canvas and value innovation map |
| `/strat bmc` | Business Model Canvas with 9-block analysis |
| `/strat wardley` | Wardley Map for technology and capability landscape |
| `/strat competitive-analysis` | Deep competitor profiling and positioning gaps |
| `/strat brainstorm` | Structured multi-perspective brainstorm (5 agent views) |
| `/strat swot` | SWOT analysis with strategic implications |

### Real-World Example

**User:** `/strat competitive-analysis "AI coding tools market"`

**Tomas (Strategy Director):**
> Running competitive intelligence sweep on the AI coding tools market. Applying Porter's differentiation lens + 7 Powers framework to identify sustainable advantages.

**Market Map:**

| Player | Moat | Weakness | Opportunity Gap |
|--------|------|----------|----------------|
| GitHub Copilot | Distribution (GitHub) | Generic, no specialisation | Domain-specific coding agents |
| Cursor | IDE integration depth | Single runtime, no orchestration | Multi-runtime orchestration |
| Devin | Autonomous execution | High cost, unpredictable | Supervised agent workflows |
| ArkaOS | Multi-domain + multi-runtime | Brand awareness | First-mover in agent OS category |

**7 Powers Assessment for ArkaOS:** Network Effects (growing ecosystem) + Switching Costs (deep project integration) = defensible position if distribution is solved.

**Strategic recommendation:** Prioritise developer community flywheel. Every open-source contributor is a distribution node.

---

## 6. E-Commerce (`/ecom`)

**Lead:** Ricardo (E-Commerce Director) | **Agents:** 4 | **Frameworks:** ResearchXL (CRO), RFM Segmentation, MACH Architecture, Baymard UX

The E-Commerce department covers the full commerce stack — store audits, conversion rate optimisation, pricing strategy, customer segmentation, product listings, and paid acquisition. Ricardo's team is quantitative-first: every recommendation is backed by data and ranked by revenue impact.

### Key Commands

| Command | Description |
|---------|-------------|
| `/ecom store-audit` | Full store audit: UX, SEO, performance, content, conversion |
| `/ecom cro` | Conversion rate optimisation with prioritised test backlog |
| `/ecom pricing` | Pricing strategy with psychological pricing and elasticity analysis |
| `/ecom rfm` | RFM customer segmentation and re-engagement campaigns |
| `/ecom product-listing` | SEO-optimised product titles, descriptions, and schema markup |
| `/ecom store-launch` | Pre-launch checklist and go-live strategy |
| `/ecom ad-campaign` | Performance marketing campaign design (Meta, Google Shopping) |
| `/ecom seo` | E-commerce SEO audit with category and PDP optimisation |

### Real-World Example

**User:** `/ecom store-audit "full audit with CRO recommendations"`

**Ricardo (E-Commerce Director):**
> Launching 5-agent parallel audit. UX agent, SEO agent, Performance agent, Content agent, and Conversion agent running simultaneously.

**Audit Summary:**

| Area | Score | Critical Issues |
|------|-------|----------------|
| UX / Navigation | 62/100 | No breadcrumbs, 4-click depth to product |
| SEO | 71/100 | Missing H1 on category pages, duplicate meta |
| Performance | 58/100 | LCP 4.2s (target: <2.5s), unoptimised images |
| Content | 74/100 | Product descriptions thin (<80 words avg) |
| Conversion | 55/100 | No trust badges at checkout, single CTA variant |

**Top 3 Revenue-Impact Fixes:**
1. Add trust badges + social proof at checkout — estimated +8% CVR
2. Fix LCP (compress hero images, defer non-critical JS) — estimated +5% CVR
3. Add size guide modal on PDPs — estimated −12% returns

---

## 7. Knowledge Management (`/kb`)

**Lead:** Clara (Knowledge Director) | **Agents:** 3 | **Frameworks:** Zettelkasten, BASB (Building a Second Brain), SECI Model

The Knowledge department ingests, structures, and retrieves institutional knowledge from any source — YouTube videos, PDFs, web articles, audio files. Clara's team powers the ArkaOS knowledge base, enabling AI-assisted research and persona building from curated knowledge corpora.

### Key Commands

| Command | Description |
|---------|-------------|
| `/kb research` | Deep research on a topic, synthesised into structured notes |
| `/kb ingest` | Ingest a URL (YouTube, web, PDF) into the knowledge base |
| `/kb persona-build` | Build an AI persona from a knowledge corpus |
| `/kb zettelkasten` | Create atomic notes with links and tags from raw content |
| `/kb search` | Semantic search across the knowledge base |
| `/kb export` | Export knowledge notes to Obsidian or markdown |

### Real-World Example

**User:** `/kb ingest "https://youtube.com/watch?v=dQw4w9WgXcQ"`

**Clara (Knowledge Director):**
> Queuing YouTube ingestion. Downloading transcript, chunking into atomic concepts, extracting key insights, and generating Zettelkasten-style notes.

**Ingestion Summary:**
- Source: YouTube — *"How to Build a Second Brain"* (47 min)
- Transcript extracted: 8,400 words
- Atomic notes created: 23
- Key concepts tagged: `#knowledge-management` `#productivity` `#BASB` `#PKM`
- Saved to Obsidian vault: `/Knowledge/BASB/`

**Top Insights Extracted:**
1. The CODE framework: Capture, Organise, Distil, Express
2. Intermediate Packets reduce creative friction
3. Progressive Summarisation as a retrieval technique

---

## 8. Operations & Automation (`/ops`)

**Lead:** Daniel (Operations Director) | **Agents:** 4 | **Frameworks:** Lean, Theory of Constraints, ISO 27001, SOC 2, GDPR

The Operations department designs and automates business processes, ensures regulatory compliance, and manages the operational backbone. Daniel's team handles everything from SOP creation to GDPR audits, ISO 27001 readiness, and process mapping.

### Key Commands

| Command | Description |
|---------|-------------|
| `/ops automation` | Design and implement workflow automations (Zapier, n8n, custom) |
| `/ops sop` | Write Standard Operating Procedures for any business process |
| `/ops gdpr` | GDPR compliance audit and data processing documentation |
| `/ops iso27001` | ISO 27001 readiness assessment and control gap analysis |
| `/ops soc2` | SOC 2 Type II preparation and evidence collection plan |
| `/ops risk` | Operational risk register with likelihood/impact matrix |
| `/ops process-map` | BPMN process mapping and optimisation |
| `/ops email-draft` | Professional email drafting for operational communications |
| `/ops meeting-prep` | Meeting agenda, pre-read, and decision framework |

### Real-World Example

**User:** `/ops gdpr-compliance "audit our data processing"`

**Daniel (Operations Director):**
> Initiating GDPR compliance audit. Covering lawful basis, data subject rights, processor agreements, retention schedules, and breach notification procedures.

**Audit Findings:**

| Area | Status | Action Required |
|------|--------|----------------|
| Lawful basis documented | Partial | Define basis per data category (consent vs. legitimate interest) |
| Privacy Policy | Outdated | Update to reflect new processing activities |
| DPA with sub-processors | Missing | Execute DPAs with Stripe, SendGrid, Intercom |
| Retention schedule | Not defined | Create and implement per-category schedule |
| Breach response plan | Missing | Draft 72h notification procedure |
| Data subject rights | Partial | Automate erasure and portability request handling |

**Priority:** Sign DPAs with sub-processors within 30 days — this is the highest regulatory risk.

---

## 9. Project Management (`/pm`)

**Lead:** Carolina (PM Lead) | **Agents:** 3 | **Frameworks:** Scrum, Kanban, Shape Up, Continuous Discovery, OKRs

The Project Management department owns delivery planning, sprint cycles, product discovery, roadmap strategy, and retrospectives. Carolina's team bridges business goals and engineering execution, ensuring teams ship with predictability and purpose.

### Key Commands

| Command | Description |
|---------|-------------|
| `/pm sprint-plan` | Sprint planning with task breakdown, estimates, and capacity |
| `/pm shape-up` | Shape Up pitch and bet scoping for 6-week cycles |
| `/pm discovery` | Continuous discovery sprint with user interview synthesis |
| `/pm roadmap` | Product roadmap with themes, milestones, and dependencies |
| `/pm retrospective` | Sprint retrospective with action items and team health check |
| `/pm backlog` | Backlog refinement with prioritisation scoring (RICE/ICE) |
| `/pm okr` | OKR design with measurable key results and initiatives |

### Real-World Example

**User:** `/pm sprint-plan "Q3 sprint for the billing feature"`

**Carolina (PM Lead):**
> Scoping Q3 billing sprint. Running capacity planning, task breakdown, and dependency mapping.

**Sprint Goal:** Ship billing v1 — subscription creation, upgrade/downgrade flows, invoice generation.

**Capacity:** 2 engineers × 10 days = 20 story points available.

| Task | Points | Owner | Dependencies |
|------|--------|-------|-------------|
| Stripe webhook handler | 3 | BE | Stripe account setup |
| Subscription model + migrations | 2 | BE | — |
| Billing portal UI | 5 | FE | BE endpoints |
| Invoice PDF generation | 3 | BE | Subscription model |
| Email notifications (billing events) | 2 | BE | Email service |
| E2E tests | 3 | QA | All above |
| Staging deployment + smoke test | 2 | DevOps | All above |

**Total:** 20 points. Sprint is at capacity — no buffer tasks added.

---

## 10. SaaS & Micro-SaaS (`/saas`)

**Lead:** Tiago (SaaS Director) | **Agents:** 4 | **Frameworks:** PLG, T2D3, Micro-SaaS Playbook, SaaS Metrics (Bessemer)

The SaaS department validates ideas, defines go-to-market strategies, and tracks the metrics that matter for subscription businesses. Tiago's team applies proven SaaS playbooks to help founders avoid the most common scaling mistakes.

### Key Commands

| Command | Description |
|---------|-------------|
| `/saas validate` | Idea validation with ICP definition, demand signals, and risk scoring |
| `/saas metrics` | SaaS metrics dashboard design (MRR, churn, LTV, NPS) |
| `/saas plg` | Product-Led Growth strategy and in-product growth design |
| `/saas pricing` | Pricing model design with tier logic and value metric selection |
| `/saas churn-analysis` | Churn root cause analysis and retention intervention design |
| `/saas scaffold` | Technical scaffold for a SaaS product (auth, billing, admin) |
| `/saas mvp` | MVP scope definition with build/measure/learn cycle design |

### Real-World Example

**User:** `/saas validate "scheduling tool for small businesses"`

**Tiago (SaaS Director):**
> Running idea validation for a scheduling tool targeting SMBs. Applying ICP analysis, competitive density check, and demand signal scoring.

**ICP Definition:**
- Primary: Service businesses with 1–20 staff (salons, clinics, coaches, consultants)
- Pain: Manual booking via WhatsApp/phone causes no-shows and double-bookings
- Willingness to pay: €15–€49/mo validated by Calendly, Fresha, Acuity pricing

**Demand Signals:**
- Google Trends: "online booking software" — stable upward trend
- Reddit SMB communities: scheduling pain mentioned 47x in top threads
- AppSumo: 3 competing tools sold 5,000+ lifetime deals each

**Competitive Density:** High (Calendly, Fresha, Acuity) — but niche gaps exist in: multilingual support, WhatsApp-native booking, and offline-first markets.

**Validation Score:** 74/100 — Validated with a differentiation requirement. Recommend: WhatsApp-native booking as unique entry point.

---

## 11. Landing Pages & Funnels (`/landing`)

**Lead:** Ines (Conversion Director) | **Agents:** 4 | **Frameworks:** AIDA, PAS, Value Ladder, Grand Slam Offer (Hormozi), StoryBrand, Brunson Funnel Architecture

The Landing Pages department writes, structures, and optimises high-converting landing pages and sales funnels. Ines applies direct response copywriting frameworks to turn traffic into revenue.

### Key Commands

| Command | Description |
|---------|-------------|
| `/landing sales-page` | Full long-form sales page with AIDA or PAS structure |
| `/landing funnel` | Multi-step funnel design (lead magnet → tripwire → core offer) |
| `/landing offer` | Grand Slam Offer construction with stacking and bonuses |
| `/landing headline` | Headline generation (30 variants, ranked by conversion potential) |
| `/landing page-generate` | Complete landing page HTML/copy ready for deployment |
| `/landing ab-copy` | A/B test copy variants for headlines, CTAs, and value props |
| `/landing squeeze-page` | Lead capture page optimised for email opt-in |

### Real-World Example

**User:** `/landing sales-page "AI productivity tool at $29/mo"`

**Ines (Conversion Director):**
> Writing a full-length sales page for an AI productivity tool at $29/mo. Applying StoryBrand + PAS structure with a Hormozi-style offer stack.

**Above the Fold:**
> **Headline:** *Stop Drowning in Tasks. Let AI Handle the Work You Hate.*
> **Sub-headline:** The AI productivity co-pilot that plans your day, drafts your emails, and clears your backlog — in under 5 minutes.
> **CTA:** *Start Free for 14 Days → No credit card required*

**Problem Section (PAS):**
> You wake up to 47 unread messages. Your to-do list has 30 items. You spend 3 hours on admin before doing a single minute of real work. Sound familiar?

**Solution Section:**
> [Product Name] plugs into your calendar, email, and task manager. It learns how you work. Then it does the boring parts for you.

**Offer Stack:**
- AI Daily Planner — value $97/mo
- Email Draft Engine — value $49/mo
- Meeting Summary Automator — value $29/mo
- **Total value: $175/mo. Your price: $29/mo.**

---

## 12. Content & Viralization (`/content`)

**Lead:** Rafael (Content Director) | **Agents:** 4 | **Frameworks:** STEPPS (Berger), Hook Architecture, Content OS, Repurposing Engine

The Content department creates viral-ready content across every format — short-form hooks, long-form scripts, email sequences, blog posts, and carousel copy. Rafael's team applies proven viralization frameworks to maximise organic reach and audience growth.

### Key Commands

| Command | Description |
|---------|-------------|
| `/content viral-hook` | Scroll-stopping hooks for TikTok, Reels, LinkedIn, X |
| `/content script` | Full video script (short-form or long-form) with hook + body + CTA |
| `/content repurpose` | Repurpose one piece of content into 10+ formats |
| `/content content-calendar` | 30-day content calendar with themes, formats, and captions |
| `/content email-sequence` | Email drip sequence for launch, onboarding, or nurture |
| `/content blog` | SEO-optimised long-form blog post with internal linking strategy |
| `/content carousel` | LinkedIn or Instagram carousel with slide-by-slide copy |

### Real-World Example

**User:** `/content viral-hook "3 hooks for our SaaS launch"`

**Rafael (Content Director):**
> Writing 3 viral hooks for a SaaS launch. Applying the STEPPS framework (Social Currency, Triggers, Emotion, Public, Practical Value, Stories) + Pattern Interrupt architecture.

**Hook 1 — Curiosity Gap (X/LinkedIn):**
> *We built a SaaS tool in 30 days. It made €8,000 in week one. Here's everything we did differently:*

**Hook 2 — Pattern Interrupt (TikTok/Reels):**
> *Everyone said build in public. We built in secret. Here's why we were right.*

**Hook 3 — Social Currency (LinkedIn):**
> *I just cancelled my Notion, Calendly, and Loom subscriptions. One tool replaced all three. Thread 🧵*

**Rafael's note:** Hook 1 has the highest click-through potential for a launch. Hook 3 will drive the most shares from an existing audience. Use Hook 2 for cold traffic video ads.

---

## 13. Communities & Groups (`/community`)

**Lead:** Beatriz (Community Director) | **Agents:** 2 | **Frameworks:** SPACES Model, Membership Economy, Platform Matrix, Dunbar's Number

The Community department designs and grows engaged communities — from strategy and member onboarding to gamification, moderation, and long-term retention. Beatriz applies the SPACES model (Support, Production, Acquisition, Contribution, Engagement, Success) to build communities with purpose.

### Key Commands

| Command | Description |
|---------|-------------|
| `/community group-strategy` | Full community strategy with purpose, platform, and growth model |
| `/community membership` | Membership tiers, benefits, and pricing design |
| `/community gamification` | Points, badges, leaderboards, and achievement systems |
| `/community engagement` | 30-day engagement calendar with discussion prompts and events |
| `/community onboarding` | New member onboarding flow and welcome sequence |
| `/community moderation` | Community guidelines, moderation framework, and escalation policy |

### Real-World Example

**User:** `/community group-strategy "build community for our dev tool"`

**Beatriz (Community Director):**
> Designing a community strategy for a developer tool. Applying the SPACES model to define purpose and the Platform Matrix to select the right home.

**Community Purpose (SPACES):**
- Primary: **Production** — members build and share integrations, plugins, and workflows
- Secondary: **Support** — peer-to-peer troubleshooting reduces support burden

**Platform Recommendation:** Discord (async + synchronous, developer-native) + GitHub Discussions (linked to repo for technical depth)

**Growth Model:**
1. Seed with 50 power users from beta program
2. Weekly "Build in Public" showcase thread
3. Monthly integration contest with lifetime deal prize
4. Public leaderboard for contributors (GitHub + Discord combined score)

**Target:** 1,000 active members within 6 months. Success metric: 30% of members post at least once per month.

---

## 14. Sales & Negotiation (`/sales`)

**Lead:** Miguel (Sales Director) | **Agents:** 2 | **Frameworks:** SPIN Selling, Challenger Sale, MEDDIC, Negotiation (Harvard Method)

The Sales department handles the full revenue cycle — pipeline management, proposal writing, cold outreach, objection handling, and high-stakes negotiation. Miguel combines consultative selling techniques with evidence-based negotiation to close enterprise and SMB deals.

### Key Commands

| Command | Description |
|---------|-------------|
| `/sales pipeline` | CRM pipeline design with stage definitions and conversion benchmarks |
| `/sales spin-selling` | SPIN Selling question framework for discovery calls |
| `/sales negotiation` | Negotiation strategy with BATNA, anchoring, and concession plan |
| `/sales proposal` | Tailored sales proposal with ROI case and social proof |
| `/sales cold-outreach` | Personalised cold email or LinkedIn sequence |
| `/sales objection-handling` | Objection library with evidence-based responses |

### Real-World Example

**User:** `/sales proposal "enterprise deal for 50 seats"`

**Miguel (Sales Director):**
> Writing a tailored enterprise proposal for a 50-seat deal. Structuring around the Challenger Sale insight lead + ROI case + risk mitigation.

**Executive Summary:**
> Based on our discovery call, your team loses approximately 11 hours per developer per week to context-switching and manual coordination. At your blended dev rate, that's €220,000/year in lost productivity. [Product] solves this with a structured AI workflow layer — at €29/seat/month, your payback period is 6 weeks.

**Proposed Package — Enterprise (50 seats):**
- Dedicated onboarding (2 sessions)
- Custom SSO and SCIM provisioning
- Priority support SLA (4h response)
- Quarterly business reviews
- **Price: €1,250/month (annual) — 14% below standard list**

**Risk Mitigation:**
- 60-day money-back guarantee
- Data portability guarantee in contract
- SOC 2 Type II report available on request

---

## 15. Leadership & People (`/lead`)

**Lead:** Rodrigo (People Director) | **Agents:** 2 | **Frameworks:** Lencioni (5 Dysfunctions), Radical Candor, OKRs, Situational Leadership, Netflix Culture Deck

The Leadership department supports founders and managers with team health diagnostics, culture design, hiring frameworks, performance feedback, and 1:1 coaching structures. Rodrigo combines behavioural science with operational pragmatism.

### Key Commands

| Command | Description |
|---------|-------------|
| `/lead team-health` | Team health assessment with dysfunction diagnosis and action plan |
| `/lead okr` | OKR coaching session — design, align, and cascade objectives |
| `/lead culture` | Culture design: values, behaviours, and hiring/firing criteria |
| `/lead hiring` | Job description, interview scorecard, and hiring process design |
| `/lead feedback` | Radical Candor feedback framework with specific language examples |
| `/lead 1on1` | 1:1 meeting structure with coaching questions and follow-up system |

### Real-World Example

**User:** `/lead team-health "assess engineering team morale"`

**Rodrigo (People Director):**
> Running an engineering team health assessment using Lencioni's 5 Dysfunctions model as the diagnostic lens. This will surface the root cause, not just the symptoms.

**Diagnostic Questions (sample):**
1. Do team members admit mistakes and weaknesses without fear?
2. Do meetings end with clear, committed decisions?
3. Is there healthy conflict, or does the team avoid difficult conversations?

**Common Pattern for Engineering Teams (12–30 people):**

| Dysfunction | Signal | Intervention |
|------------|--------|-------------|
| Absence of Trust | No one asks for help | Vulnerability-based trust exercises in retrospectives |
| Fear of Conflict | Silent agreement in planning | Structured "devil's advocate" role in sprint planning |
| Lack of Commitment | Missed deadlines, scope creep | Written sprint goals signed by all contributors |

**Recommendation:** Run an anonymous team survey (15 questions, Lencioni-based) before the next quarterly planning. Share results publicly with the team — transparency is the first trust signal.

---

## 16. Organization & Teams (`/org`)

**Lead:** Sofia (COO) | **Agents:** 1 | **Frameworks:** Team Topologies, Lencioni, Matrix Organisation, Requisite Organisation (Jaques)

The Organization department handles structural design for growing companies — org charts, team topology decisions, matrix structure design, headcount planning, and restructuring strategy. Sofia operates at the COO level: systems thinking, not just org charts.

### Key Commands

| Command | Description |
|---------|-------------|
| `/org org-design` | Full organisational design with team topology and reporting structure |
| `/org team-topologies` | Apply Team Topologies (Stream-aligned, Platform, Enabling, Complicated Subsystem) |
| `/org matrix` | Matrix organisation design with dual-reporting clarity |
| `/org restructure` | Restructure plan with change management and communication strategy |
| `/org headcount` | Headcount planning model with role sequencing by growth stage |

### Real-World Example

**User:** `/org org-design "restructure for 50-person company"`

**Sofia (COO):**
> Designing an organisational structure for a 50-person company. Applying Team Topologies to reduce cognitive load and accelerate delivery. This is the inflection point where informal structures break.

**Recommended Structure:**

```
CEO
├── CTO
│   ├── Platform Team (4 engineers) — owns infra, developer experience
│   ├── Product Squad A — Stream-aligned, owns customer-facing features
│   └── Product Squad B — Stream-aligned, owns data and analytics
├── COO
│   ├── Operations (3) — finance, legal, compliance
│   └── People (2) — recruiting, culture
├── CMO
│   ├── Growth (3) — paid, SEO, partnerships
│   └── Content (2) — brand, community
└── Head of Sales (5 AEs + 1 SDR)
```

**Key decisions:**
- Platform Team is an Enabling team — it serves squads, not the CEO
- No matrix reporting at this stage — clean lines prevent accountability diffusion
- First VP hire should be VP Engineering (complexity outpacing CTO bandwidth at 50 people)

---

## 17. Quality Gate

**Lead:** Marta (CQO) | **Agents:** 3 (Marta, Eduardo, Francisca) | **Authority:** Absolute veto on all workflow outputs

The Quality Gate is not an optional step — it runs automatically at the end of every ArkaOS workflow. Marta (Chief Quality Officer) orchestrates Eduardo (Copy Quality) and Francisca (Technical Quality) to review every deliverable before it reaches the user. The gate produces a binary decision: **APPROVED** or **REJECTED**.

> The Quality Gate cannot be skipped, bypassed, or overridden by any department lead or agent.

### How It Works

```
Any workflow → Phase N-1 (output ready) → Quality Gate triggers automatically
                                                ↓
                                   Marta assigns reviewers:
                                   ├── Eduardo → copy, tone, clarity, brand alignment
                                   └── Francisca → technical correctness, security, test coverage
                                                ↓
                                   Binary decision:
                                   ├── APPROVED → output delivered to user
                                   └── REJECTED → returned to department with specific defects
```

### Review Criteria

**Eduardo (Copy Quality):**
- Clarity and readability (Flesch-Kincaid target)
- Brand voice alignment
- Factual accuracy of claims
- No hallucinated metrics or references

**Francisca (Technical Quality):**
- Code follows SOLID and Clean Code standards
- Test coverage meets 80% minimum
- No security vulnerabilities (OWASP top 10)
- No hardcoded credentials or environment leaks
- Migrations are reversible

### Quality Gate Example

**Marta:** Reviewing Development output for the Sanctum authentication feature.

**Eduardo:** Copy review — API documentation is clear, no ambiguous parameter names, README updated. ✓

**Francisca:** Technical review — SOLID compliance confirmed. Test coverage: 94%. No SQL injection vectors. Sessions use `httpOnly` cookies. One finding: password reset token not rate-limited. Flagging for fix before approval.

**Marta:** **REJECTED** — Rodrigo, fix rate limiting on the password reset endpoint. Resubmit for re-review.

*(After fix)*

**Marta:** Re-review complete. **APPROVED** — output delivered.

---

## Universal Orchestrator (`/do`)

**Route:** Any natural language request → correct department

When you're not sure which department to use, write your request in plain English and prefix it with `/do`. The orchestrator analyses intent, maps it to the correct department squad, and routes it automatically.

**Examples:**
- `/do I need to raise prices but I'm scared of churn` → routes to `/fin unit-economics` + `/saas pricing`
- `/do help me write a job post for a senior engineer` → routes to `/lead hiring`
- `/do our landing page isn't converting` → routes to `/landing sales-page` + `/ecom cro`

---

*ArkaOS v2 — WizardingCode. All departments operate under the ArkaOS Constitution. Quality Gate is mandatory on all workflows.*

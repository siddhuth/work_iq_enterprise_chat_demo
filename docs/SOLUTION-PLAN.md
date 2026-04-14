# Work IQ × Dynamics 365 × Enterprise Chat — Solution Plan

Status: Draft v0.1
Branch: `claude/work-iq-crm-integration-LZCAZ`
Target repo: `siddhuth/work_iq_enterprise_chat_demo`

---

## 1. Purpose

Build a **fully offline, educational reference solution** that demonstrates how Microsoft Work IQ (`github.com/microsoft/work-iq`) can be fused with a Dynamics 365 CRM and surfaced inside a custom Azure-hosted enterprise chat, targeted at organizations whose sales professionals live in CRM.

The repo is explicitly a **brainstorm + education artifact**, not a shippable product. Developers should be able to clone it, run one command on a laptop with no network, and explore the patterns — mock MCP servers, skill recipes, orchestration flow, UI composition — before committing to a real integration.

### Who this is for
- App developers at the customer evaluating Work IQ + CRM integration patterns
- Solution architects scoping the production build that follows this demo
- Sales-enablement stakeholders who want to see hero scenarios working end-to-end

### Why now
Work IQ is in public preview and already exposes an MCP surface (`ask_work_iq`), which collapses weeks of Graph plumbing. The fastest way to de-risk the customer's eventual build is a walkable reference that they can run, read, and react to.

---

## 2. Scope

### In scope
- Runs fully offline on a laptop (no tenant, no Azure, no internet required)
- Mock MCP servers that mimic the shape of Work IQ and Dynamics 365 Sales
- Chat shell with rich rendering: entity cards, citation chips, relationship graph, briefing cards, right-rail agent feed
- Five hero demo scenarios + one proactive-agent track
- Scripted deterministic "LLM" for reproducible demos, with a pluggable real-LLM adapter interface
- Seed dataset for a fictional company (Northwind Cloud) with realistic sales signals

### Non-goals
- Real Microsoft Graph calls, tenant consent, or Entra auth
- Real Dynamics 365 writes or OData calls
- Production concerns: telemetry, PII handling, i18n, a11y beyond basics, mobile, multi-tenant
- A full LLM evaluation harness — the scripted resolver is the contract

---

## 3. Architecture

```
+------------------------------------------------------------+
|                    Chat UI (React / Fluent)                |
|   prompt bar | thread | entity cards | heatmap | agents    |
+------------------------+-----------------------------------+
                         | HTTP (SSE for streaming turns)
                         v
+------------------------------------------------------------+
|                 Orchestrator (Node / TS)                   |
|   skill runner | tool registry | scripted-LLM resolver     |
+------+------------------+---------------------+------------+
       |                  |                     |
       v                  v                     v
+-------------+    +---------------+    +----------------+
|  Work IQ    |    |   D365 Mock   |    |  Proactive     |
|  Mock MCP   |    |   MCP Server  |    |  Agents (cron) |
|  (stdio)    |    |   (stdio)     |    |                |
+-------------+    +---------------+    +----------------+
       |                  |
       v                  v
  JSON fixtures      JSON fixtures
  (mail, meetings,   (accounts, opps,
  transcripts,       contacts,
  Teams, docs,       activities)
  people graph)
```

Two MCP servers, one orchestrator, one UI. The orchestrator is the only component that talks to both data planes; the chat shell only talks to the orchestrator.

### Component responsibilities

| Component | Responsibility | Notes |
|---|---|---|
| Chat UI | Render conversation + rich widgets; capture user input; stream turns | Read-only view of orchestrator state |
| Orchestrator | Resolve prompts → skill plans → tool calls → composed responses | Owns tool registry; pluggable LLM adapter |
| Work IQ Mock MCP | Answer `ask_work_iq(query)` against fixtures, returning structured payloads with citations | Mirrors the real `@microsoft/workiq` tool surface |
| D365 Mock MCP | Expose typed tools for accounts/opps/contacts/activities (read + write) | Write-capable so demos show round-trips |
| Proactive Agents | Background workers that periodically run skills and post to the agent feed | Demonstrates agent experiences vs. interactive chat |

---

## 4. Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Monorepo | pnpm workspaces | Clean multi-package boundaries, fast installs |
| Language | TypeScript across UI + services | One language, shared types for mock schemas |
| Frontend | React 18 + Vite + Fluent UI v9 | Azure-flavored look matches the customer's existing chat surface |
| Orchestrator | Node + Fastify (or similar) | Minimal HTTP + SSE streaming |
| MCP | `@modelcontextprotocol/sdk` over stdio | Same transport real Work IQ uses |
| Charts | `react-flow` for relationship graph, `recharts` for week-in-review | Pragmatic, well-documented |
| "LLM" | In-repo scripted resolver (default) + adapter interface for live providers | Reproducibility first |
| Testing | Vitest for units, Playwright for one end-to-end "golden demo" run | Minimal but enough |

No auth, no secrets, no external services required for the default demo path.

---

## 5. Repo Layout

```
work_iq_enterprise_chat_demo/
├── apps/
│   └── chat-ui/                    # Fluent UI chat shell
├── services/
│   ├── orchestrator/               # Agent loop + skill runner + LLM adapter
│   ├── mock-mcp-workiq/            # Work IQ mock MCP server
│   ├── mock-mcp-d365/              # Dynamics 365 mock MCP server
│   └── proactive-agents/           # Scheduled skill runners
├── packages/
│   ├── shared-types/               # Zod schemas for MCP payloads + D365 shapes
│   ├── skill-runtime/              # Skill definition + execution helpers
│   └── ui-kit/                     # Shared components (entity card, citation chip, etc.)
├── skills/                         # Prompt-driven skill recipes (one folder each)
│   ├── pre-call-briefing/
│   ├── deal-pulse/
│   ├── relationship-heatmap/
│   ├── follow-up-composer/
│   ├── week-in-review/
│   └── _proactive/
│       ├── renewal-sentinel/
│       ├── crm-hygiene/
│       └── competitor-watcher/
├── seed/
│   ├── northwind-cloud/            # Fictional company dataset
│   │   ├── accounts.json
│   │   ├── opportunities.json
│   │   ├── contacts.json
│   │   ├── activities.json
│   │   ├── mail.json
│   │   ├── meetings.json
│   │   ├── transcripts/
│   │   ├── teams-messages.json
│   │   ├── documents.json
│   │   └── people-graph.json
│   └── README.md
├── scripts/                        # One-command dev runner, seed loader
├── docs/
│   ├── SOLUTION-PLAN.md            # (this file)
│   ├── ARCHITECTURE.md             # (follow-on, per-branch)
│   ├── DEMO-STORYBOARD.md          # (branch 13)
│   └── SKILL-AUTHORING.md          # (branch 13)
├── .github/workflows/              # Lint + typecheck + unit tests
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── README.md
```

---

## 6. Branch Slicing

Each branch is designed to be a self-contained PR reviewable on its own. Foundation (1–6) must land before feature branches. Feature branches (7–12) can parallelize after the foundation.

| # | Branch | Deliverable | Depends on |
|---|---|---|---|
| 1 | `chore/repo-bootstrap` | pnpm workspace, tsconfig base, linting, prettier, CI lint+typecheck, root README | — |
| 2 | `feat/seed-data` | `seed/northwind-cloud/*` fixtures, loader utility, seed README with persona + account catalog | 1 |
| 3 | `feat/shared-types` | Zod schemas for Work IQ response payload + D365 entities + skill I/O | 1 |
| 4 | `feat/mock-mcp-workiq` | MCP server exposing `ask_work_iq`, `accept_eula`, `get_debug_link` over fixtures | 2, 3 |
| 5 | `feat/mock-mcp-d365` | MCP server exposing typed D365 tools (read + write) | 2, 3 |
| 6 | `feat/orchestrator` | Skill runner, tool registry, scripted-LLM resolver, SSE streaming endpoint | 3, 4, 5 |
| 7 | `feat/chat-shell` | Fluent UI chat, entity cards, citation chips, agent feed, theming, routing | 3, 6 |
| 8 | `feat/demo-pre-call-briefing` | Skill recipe + briefing-card widget + scripted turns + test | 6, 7 |
| 9 | `feat/demo-deal-pulse` | Skill recipe + health-radar widget + scripted turns + test | 6, 7 |
| 10 | `feat/demo-relationship-heatmap` | Skill recipe + react-flow graph widget + scripted turns + test | 6, 7 |
| 11 | `feat/demo-follow-up-composer` | Skill recipe + D365 write-back + draft preview widget + scripted turns | 6, 7 |
| 12 | `feat/demo-week-in-review` | Skill recipe + dashboard widget + scripted turns | 6, 7 |
| 13 | `feat/proactive-agent-feed` | Cron runners + right-rail feed UI + three proactive skills | 6, 7 |
| 14 | `docs/storyboard-and-script` | Full demo storyboard, 5/15/30-minute demo scripts, skill-authoring guide | 8–13 |
| 15 | `chore/dev-experience` | `pnpm dev` one-command runner, VS Code launch configs, `.env.example`, troubleshooting | any |

### PR size guidance
- Branches 1–3: very small, infra only
- Branches 4–6: moderate, primarily TypeScript + schemas
- Branch 7: moderate, UI scaffolding only (no demos wired)
- Branches 8–13: each is a vertical slice touching a skill + widget + scripted turns, kept independent

### Parallelization opportunities
After branch 7 lands, 8 through 13 can proceed in parallel across multiple developers. Each demo branch owns one skill folder + one widget in `packages/ui-kit`, minimizing merge conflicts.

---

## 7. Hero Demo Scenarios (Summary)

Full storyboard, scripts, and wireframes land in branch 14. Summary here to anchor the build:

| # | Demo | One-line value | Primary Work IQ signals | CRM interaction |
|---|---|---|---|---|
| 1 | Pre-Call Briefing | "Acme in 15 min — what do I need to know?" | Mail + meetings + transcripts + people graph | Read account/opp/activities |
| 2 | Deal Pulse | "Is Globex renewal actually healthy?" | Sentiment, cadence decay, stakeholder silence, competitor mentions | Read opp + stakeholders |
| 3 | Relationship Heatmap | "Who has the strongest tie into Northwind?" | Email/meeting frequency, response latency, org graph | Read contacts |
| 4 | Smart Follow-Up Composer | "Draft the follow-up from yesterday's call" | Transcript + rep's past winning emails | Create activity, update opp |
| 5 | Week in Review | "Where did my selling time go? What's going dark?" | Calendar load, mail volume, silence detection | Read activity history |
| 6 | Proactive Agent Feed | Renewal sentinel, CRM hygiene, competitor watcher — running in background | All of the above, on a schedule | Read + draft writes |

---

## 8. Mock Data Contract

### Fictional company: Northwind Cloud
B2B SaaS data platform vendor. ~800 sellers. Enterprise AEs carry ~15 accounts each.

### Personas (embedded in seed)
- **Alex Chen** — Senior AE. 8 accounts including Globex (renewal at risk) and Acme (late-stage expansion). Primary demo persona.
- **Morgan Patel** — Sales Manager, 6 reports including Alex. Manager view demos.
- **Jordan Rivera** — Sales Ops analyst. Territory/analytics demos.

### Key seed accounts (drive specific demo moments)
- **Globex** — strategic, $4.2M ARR, renewal T-58 days, CFO silent 18 days, competitor mentions rising
- **Acme Aerospace** — late-stage expansion, meeting today, multiple stakeholders
- **Contoso Manufacturing** — new logo, early stage, exec sponsor engagement weak
- **Fabrikam** — "going dark" — no touches in 24 days despite active opp
- **Initech** — closed-won reference account, source of "what worked" email patterns

### Seed scale (approximate)
- 12 accounts, 18 opportunities, ~60 contacts (internal + external)
- ~200 mail messages across personas
- ~40 meetings, 8 with full transcripts (realistic length, 400–800 words)
- ~80 Teams channel messages, ~30 DMs
- ~30 documents with metadata
- People graph with plausible interaction weights

### Work IQ response shape (what our mock returns from `ask_work_iq`)
```ts
{
  answer: string,                    // natural-language synthesis
  citations: Array<{
    kind: 'mail' | 'meeting' | 'transcript' | 'chat' | 'document' | 'person',
    id: string,
    title: string,
    excerpt?: string,
    timestamp?: string,
  }>,
  entities: Array<{
    kind: 'person' | 'account' | 'document',
    id: string,
    displayName: string,
  }>,
  signals?: Record<string, number | string>,  // optional structured signals
}
```

### D365 mock tool surface (first cut)
Read: `d365.getAccount`, `d365.listOpps`, `d365.getOpp`, `d365.listContacts`, `d365.listActivities`, `d365.getMyPipeline`
Write: `d365.createActivity`, `d365.updateOpp`, `d365.logNote`, `d365.createTask`

Entity shapes mirror stock D365 Sales field names (`accountid`, `opportunityid`, `statecode`, `estimatedvalue`, etc.) so a real integration later can swap the mock for the live OData adapter without changing orchestrator code.

---

## 9. Offline LLM Strategy

The default demo runs on a **scripted turn resolver**: each recognized prompt intent maps to a deterministic orchestration plan (ordered list of tool calls + a response template). This guarantees:
- Demos are reproducible turn-for-turn
- No network, no rate limits, no flakiness mid-pitch
- Learners can read the plan directly — the skill is the teaching artifact

An adapter interface `LLMAdapter { plan(prompt, tools, context): Plan }` is defined from day one so a live provider (Azure OpenAI, Ollama + Phi, etc.) can be slotted in later for free-form Q&A beyond the canned scenarios. The scripted resolver implements the same interface.

---

## 10. Definition of Done per Branch

- `pnpm -w lint && pnpm -w typecheck && pnpm -w test` all green
- Runs via `pnpm dev` from repo root
- Has a local README in its folder explaining purpose + how to exercise it
- For feature branches: at least one scripted demo turn exercises the new code end-to-end
- For widget branches: the widget renders against seed data in isolation (Storybook or a dev page)

---

## 11. Open Decisions

These need answers before or during branch 1. Parking them here explicitly:

1. **D365 entity naming** — use stock D365 Sales names (`account`, `opportunity`, `contact`) or customer-specific? → *Recommend stock; swap later.*
2. **Node vs Python for orchestrator** → *Recommend Node/TS for type-sharing with the UI.*
3. **React-flow vs a lighter custom SVG** for relationship heatmap → *Recommend react-flow for the demo; revisit if bundle size matters.*
4. **Include an OpenAI-compatible adapter stub now or later?** → *Recommend later (branch 15), to keep foundation focused.*
5. **One monorepo or split repos?** → *Recommend monorepo; easier single-clone demo.*
6. **Unit test depth** → *Recommend smoke tests only on foundation; stronger coverage on skill recipes since they are the teaching artifact.*

---

## 12. Immediate Next Steps

1. Merge this solution plan (branch: `claude/work-iq-crm-integration-LZCAZ`) so it's the shared anchor
2. Lock the open decisions in section 11
3. Open branch 1 (`chore/repo-bootstrap`) and branch 2 (`feat/seed-data`) in parallel
4. In branch 14, land the full demo storyboard + narrative arc before feature branches 8–12 so the UI composition is informed by the script

---

## Appendix A: How this maps to Microsoft Work IQ

Every pattern in this repo maps back to something in `github.com/microsoft/work-iq`:

| This repo | Work IQ reference |
|---|---|
| `services/mock-mcp-workiq` | The real `@microsoft/workiq` MCP server (`workiq mcp`) |
| `services/orchestrator` registering MCP tools | Any MCP client (Claude, Copilot CLI, VS Code) |
| `skills/pre-call-briefing` | Recipe style of `plugins/workiq-productivity/skills/daily-outlook-triage` |
| `skills/follow-up-composer` | Extends `plugins/workiq-productivity/skills/action-item-extractor` with CRM write |
| `skills/week-in-review` | Combines `meeting-cost-calculator` + `email-analytics` patterns |
| `skills/_proactive/*` | Shows the agent-experience flavor hinted at by the declarative-agents toolkit |
| Graph scopes referenced in seed | `Mail.Read`, `OnlineMeetingTranscript.Read.All`, `Chat.Read`, `ChannelMessage.Read.All`, `Sites.Read.All`, `People.Read.All`, `ExternalItem.Read.All` |

The deliberate fidelity is so that the step from "walk this demo" to "point at a real tenant" is a configuration swap (MCP endpoint + auth), not a rewrite.

# Claude Code App Portfolio — Build Plan

A portfolio of three Claude Code apps targeting product managers and solo business operators.
Each app is standalone, open-source, and built to be forked and adapted — not just read.

**Theme:** Run the business. Grow the business. Know your numbers.

---

## The Three Apps

| App | Audience | Core Job | Status |
|-----|----------|----------|--------|
| [Executive Assistant](#1-executive-assistant) | PMs, solo founders | Reduce daily cognitive overhead | Planned |
| [Growth Hacker](#2-growth-hacker) | Solo business owners | Turn market signals into experiments | Planned |
| [Runway](#3-runway) | Small business owners | Financial clarity without a finance team | Planned |

---

## Build Sequence

Build in this order — each one is more complex than the last, and the skills compound.

1. **Executive Assistant** — establishes the pattern: Claude Code app + MCP integrations + daily utility
2. **Growth Hacker** — adds external data sources, competitive intel, and content generation loops
3. **Runway** — adds structured data, financial logic, and anomaly detection

---

## 1. Executive Assistant

**Tagline:** Your AI chief of staff — briefings, priorities, and comms, every morning.

**Target:** Product managers and solo founders who start the day scattered and end it behind.

### Core Problem
Knowledge workers spend the first 90 minutes of their day orienting — scanning email, checking calendars, triaging Slack, deciding what matters. This app does that orientation for them.

### v1 Capabilities

| Command | What it does |
|---------|-------------|
| `daily-brief` | Pulls calendar events, open tasks, and flagged emails — outputs a prioritized morning briefing |
| `triage` | Reads unread email, categorizes by urgency/type, drafts replies for the top 5 |
| `capture` | Takes a meeting summary (paste or transcript) and extracts decisions, action items, and owners |
| `comms-draft` | Takes a topic and context, drafts a stakeholder update, Slack message, or async brief |

### MCP Integrations
- **Google Calendar** — pull today's and tomorrow's events
- **Gmail** — read and draft emails (no auto-send in v1)
- **Notion** — read open tasks, write decision log entries
- **Slack** (stretch) — read channel summaries, draft messages

### Architecture
```
claude (CLI)
└── CLAUDE.md (agent instructions + persona)
└── commands/
    ├── daily-brief.md
    ├── triage.md
    ├── capture.md
    └── comms-draft.md
└── .mcp.json (MCP server config)
└── context/
    └── user-profile.md (role, priorities, communication style)
```

### What Makes It Portfolio-Worthy
- Shows MCP integration with real productivity tools
- Opinionated defaults (it makes decisions, not clarifying questions)
- `user-profile.md` demonstrates how to personalize an agent without changing code
- Every output is copy-paste ready — no post-processing needed

### Repo Name
`executive-assistant`

---

## 2. Growth Hacker

**Tagline:** Turn market signals into experiments. Ship faster than you think.

**Target:** Solo business owners and early-stage founders who need growth leverage but can't afford a growth team.

### Core Problem
Solo operators know they should be doing competitive research, content marketing, and outreach — but the work of synthesizing signals into actions is too slow to do manually. This app collapses the loop from signal to experiment.

### v1 Capabilities

| Command | What it does |
|---------|-------------|
| `intel` | Takes a competitor URL or name — scrapes public signals (pricing, messaging, reviews) and returns a positioning brief |
| `content-ideas` | Takes your product/service description and a topic — returns 5 content ideas with hooks and formats |
| `experiment` | Takes a growth hypothesis — returns a one-page experiment brief: metric, variant, timeline, success criteria |
| `outreach` | Takes a target profile and context — drafts a personalized cold email or LinkedIn message |

### MCP Integrations
- **Web search / Brave Search** — competitor and market research
- **Web fetch** — scrape public pages (pricing, landing pages, G2 reviews)
- **Notion** — write experiment briefs and content calendars
- **Airtable** (stretch) — manage experiment tracker

### Architecture
```
claude (CLI)
└── CLAUDE.md (agent instructions + growth mindset persona)
└── commands/
    ├── intel.md
    ├── content-ideas.md
    ├── experiment.md
    └── outreach.md
└── .mcp.json
└── context/
    ├── company-profile.md (what you do, for whom, your edge)
    └── experiments-log.md (running list of past experiments)
```

### What Makes It Portfolio-Worthy
- Demonstrates web search + fetch MCP integrations
- `experiments-log.md` gives the agent memory across sessions — a simple but powerful pattern
- `company-profile.md` shows how to inject business context without hardcoding it
- The experiment brief format is structured output — shows prompt engineering for consistent schemas

### Repo Name
`growth-hacker`

---

## 3. Runway

**Tagline:** Know your numbers. Know your runway. No finance team required.

**Target:** Small business owners and solo operators who manage finances reactively — checking accounts when something feels off rather than proactively monitoring.

### Core Problem
Most small business owners don't have a CFO, don't read their own P&L regularly, and have no early warning system for financial trouble. They find out they have a cash flow problem the month it becomes a crisis. Runway gives them a lightweight financial intelligence layer.

### v1 Capabilities

| Command | What it does |
|---------|-------------|
| `snapshot` | Pulls current account balances, last 30 days of transactions, and outputs a financial health summary |
| `runway` | Calculates months of runway based on current cash and average monthly burn — flags if under 3 months |
| `anomalies` | Scans recent transactions for unusual patterns — categories spiking, unexpected recurring charges, one-off large expenses |
| `forecast` | Takes known upcoming expenses and revenue — projects next 90-day cash position |
| `report` | Generates a monthly summary: revenue, expenses by category, burn rate, runway, top 3 risks |

### MCP Integrations
- **Plaid MCP** — connect bank and credit card accounts (read-only)
- **QuickBooks or Wave MCP** — pull categorized transactions and P&L (for users on accounting software)
- **CSV import** (fallback) — for users who export from their bank manually
- **Notion** — write monthly reports and track flagged anomalies

### Architecture
```
claude (CLI)
└── CLAUDE.md (agent instructions + financial analyst persona)
└── commands/
    ├── snapshot.md
    ├── runway.md
    ├── anomalies.md
    ├── forecast.md
    └── report.md
└── .mcp.json
└── context/
    ├── business-profile.md (business type, revenue model, fixed costs)
    ├── thresholds.md (user-defined alert thresholds: min runway, max burn, etc.)
    └── reports/ (monthly report archive)
```

### What Makes It Portfolio-Worthy
- Most ambitious MCP integration in the portfolio (Plaid = real financial data)
- `thresholds.md` demonstrates user-configurable agent behavior without code changes
- Report archive in `context/reports/` shows agent memory and longitudinal tracking
- Safety-first design: read-only data access, no write permissions to financial accounts

### Repo Name
`runway`

---

## Shared Conventions Across All Three Apps

These patterns are consistent across the portfolio — once you learn one app, the others feel familiar.

### Repo Structure Pattern
```
├── README.md          # Sharp tagline, quick start, architecture diagram
├── CLAUDE.md          # Agent instructions, persona, constraints
├── .mcp.json          # MCP server configuration
├── commands/          # One .md file per command — the agent's "skills"
└── context/           # User-editable files that personalize the agent
```

### Design Principles
1. **No magic** — every agent behavior is readable in a markdown file
2. **Context files over code** — users customize via markdown, not by editing prompts
3. **Opinionated defaults** — the agent decides, it doesn't ask clarifying questions
4. **Copy-paste ready output** — every response is immediately usable, no post-processing
5. **Read-only external access** — no app writes to external systems in v1 (except Notion for notes)

### README Template (all three repos)
Each README will include:
- One-line description
- Who it's for and what problem it solves
- Quick start (under 5 minutes to first output)
- Commands table with examples
- MCP setup instructions
- Architecture section with diagram
- "How to personalize" section pointing to `context/` files
- Built with Claude Code badge

---

## Success Criteria

Each app is considered "portfolio-ready" when:
- [ ] Runs end-to-end with at least one real MCP integration
- [ ] `daily-brief` / primary command produces genuinely useful output on first run
- [ ] README enables a non-technical PM to get started in under 10 minutes
- [ ] At least one demo GIF or screenshot in the README
- [ ] `context/` files are documented and user-editable without touching prompts

---

## What This Portfolio Demonstrates

| Skill | Where It Shows |
|-------|---------------|
| Claude Code app architecture | All three repos |
| MCP integration | Google Calendar, Gmail, Brave Search, Plaid |
| Agent personalization patterns | `context/` files across all apps |
| Structured output / prompt engineering | Experiment briefs, financial reports |
| Real-world utility | Each app solves a problem the builder actually has |
| AI literacy for non-technical builders | README + context file pattern anyone can follow |

This is the portfolio of someone who doesn't just talk about AI adoption — they build with it.

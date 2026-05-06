# Tech Seller OS

**An agentic operating system for enterprise technology sellers.**  
*Solutions engineers. Presales architects. Technical sales executives.*

---

## What This Is

Tech Seller OS is an open-source agentic framework that gives enterprise technology sellers a personal AI operating system — one that compounds intelligence across client engagements, maintains structured memory of every technical conversation, generates client-specific architecture assessments with current and target state analysis, and challenges your thinking before you walk into the room.

It is built on a seven-layer stack. You deploy it with Claude Code and a file system. Your working memory lives in YAML and markdown files you own. Every agent invocation is transparent. Nothing writes to memory without your confirmation. The system augments your judgment — it does not replace it.

**This is not for account executives.** It is built for technical sellers — the people in the room who can engage with a CTO's engineering team at a peer level, who run architecture workshops, produce technical assessments, and build proof-of-concept architectures. If that is you, this system is designed around your workflow.

<img width="4064" height="2290" alt="Tech Seller OS — Seven-Layer Stack" src="https://github.com/user-attachments/assets/15548bd7-1556-4ee4-8aa8-483eb11cad6d" />

---

## What You Get

- **The Orchestrator** — a master CLAUDE.md file that transforms Claude Code into Tech Seller OS, routing your natural language requests to the right specialist agents automatically
- **Nine specialist agents** — Researcher, Architect, Strategist, Scribe, Devil's Advocate, Coach, Connector, Diagrams, Stakeholder Map — each with focused expertise and clear operating principles
- **Ten reusable skills** — Pre-Meeting Cockpit, Post-Meeting Debrief, Technical Assessment (current + target state), Use Case Generation, Architecture Diagrams, Weekly Review, and more
- **A complete Working Memory system** — structured file templates for client records with current/target state architecture and maturity scoring, seller identity and portfolio, industry context, and portfolio alignment
- **Suggestion-first ingestion** — ingest URLs, PDFs, annual reports, architecture documents, and analyst reports; the Researcher extracts intelligence and surfaces it for your review before anything writes to memory
- **Architecture diagrams** — current state, target state, gap visualization, and domain drill-downs in Mermaid (renders in Obsidian, GitHub, Notion) or HTML (opens in browser, exports to PDF)
- **Full example deployment** — First Heartland Bank example client with all files populated so you can see what a working system looks like before building your own

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/claude-code) installed and authenticated
- [VS Code](https://code.visualstudio.com/) or any text editor
- An Anthropic account with Claude access
- Git (to clone this repository)
- 30–60 minutes for initial setup

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/[your-username]/tech-seller-os
cd tech-seller-os

# 2. Launch Claude Code
claude

# Tech Seller OS initializes automatically.
# Follow the first-run setup to configure your seller identity
# and add your first client.
```

That is it. Claude Code reads CLAUDE.md on launch and the OS is running.

---

## First Run

When you launch Claude Code for the first time in this directory, the OS detects that your identity has not been configured and walks you through setup:

**Step 1 — Seller Identity (10 minutes)**  
Fill in `memory/seller/IDENTITY.md` with your professional context, operating principles, and technical depth. This is the file the OS reads first on every session. Be honest about where you have genuine operator depth and where you are still building.

**Step 2 — Solution Portfolio (15 minutes)**  
Fill in `memory/seller/profile.yaml` with your solution portfolio. For each solution, document capabilities, the customer problems it addresses, fit signals, fit anti-patterns, and known limitations. Add source URLs — the Researcher can ingest product documentation and reference architectures to help you populate and keep this current.

**Step 3 — First Client (10 minutes)**  
Copy `memory/clients/_template/` to `memory/clients/[your-client-slug]/` and fill in `account.yaml`. Start at Tier 1 — you can upgrade to Tier 2 when the engagement deepens.

**Step 4 — Run Your First Ritual**  
Type `pre [client-slug]` before your next customer meeting. The OS runs the Pre-Meeting Cockpit: Researcher checks recent signals, Strategist drafts a differentiated POV, Scribe builds a meeting brief, Devil's Advocate challenges your preparation.

---

## How to Use It

### Shortcuts

Type these in Claude Code to trigger predefined skill sequences:

```
pre [client]       Pre-Meeting Cockpit (Researcher → Strategist → Scribe → Devil's Advocate)
post [client]      Post-Meeting Debrief (Coach → Scribe → Memory Update)
weekly             Weekly Review (Connector → Coach)
research [client]  Signal Extraction
ingest [url/file]  Ingest external source (suggestion-first)
assess [client]    Technical Assessment (current + target state)
usecases [client]  Use Case Generation
diagram [client]   Architecture Diagram
brief [client]     Strategy Brief
pov [client]       POV Draft + Review
map [client]       Stakeholder Map Update
score [client]     Coach Score Review
connect            Cross-Client Pattern Analysis
help               Show all commands + client list
```

### Free Text

You can also describe what you need in plain language:

```
"I have a meeting with the CTO at Acme in 90 minutes"
→ Pre-Meeting Cockpit for Acme

"Just finished a discovery call with First Heartland's cloud team"
→ Post-Meeting Debrief for First Heartland

"Analyze this architecture document: [paste URL or file path]"
→ Source Ingestion → Signal Extraction
```

---

## File Structure

```
tech-seller-os/
├── CLAUDE.md                    The Orchestrator — do not modify
├── README.md                    This file
├── docs/
│   ├── SETUP.md                 Detailed setup guide
│   ├── framework.md             The Tech Seller OS framework
│   ├── stack-guide.md           Seven-layer stack in detail
│   ├── framework-principles.md  The core principles behind Tech Seller OS
│   └── examples/                Fully populated example files
├── prompts/                     Specialist agent system prompts
├── stack/                       Seven-layer OS stack templates
├── memory/
│   ├── seller/                  Your identity and portfolio (you fill in)
│   ├── clients/                 One folder per client (you create)
│   ├── industries/              Industry context files
│   └── portfolio-alignment/     Per-client portfolio fit (seller-only)
└── artifacts/                   Deliverable templates
```

---

## The Seven-Layer Stack

Tech Seller OS is built on seven layers. Each layer is a set of files. Each builds on the one below it.

| Layer | Name | What it is |
|-------|------|-----------|
| 7 | Automations | Trusted workflows, draft-first, active log |
| 6 | Verification | Daily output checks, periodic system audits |
| 5 | Connections | Read-only first, earned write access |
| 4 | Memory | Structured vault — agents never start from scratch |
| 3 | Skills | Reusable instruction sets — written once, fires forever |
| 2 | Context | Focused, single-page situation files — dated and fresh |
| 1 | Identity | Who you are and the rules enforced — written once |

The CLAUDE.md file implements all seven layers as operating instructions for Claude Code.

---

## Client Engagement Tiers

**Tier 1 — Signal Capture**  
For new prospects, inactive accounts, or large territory coverage. Minimal record — account details and signal capture. The Researcher runs pre-meeting intel. No full assessment or strategy work.

**Tier 2 — Active Technical Engagement**  
Full system. Architecture landscape and maturity scoring with current AND target state. Use case library and roadmap. All nine specialists available. For accounts where technical strategy work is actively underway.

**Tier 3 — Strategic Technical Partnership**  
Everything in Tier 2 plus longitudinal history — hypothesis versioning, maturity movement tracking, relationship health over time. For long-term dedicated accounts.

Set the tier in `memory/clients/[client-slug]/account.yaml`. The Orchestrator reads it and assembles the appropriate context depth automatically.

---

## Operating Principles

These are enforced by the Orchestrator and cannot be overridden:

1. **Portfolio products never appear in client-facing output.** Capabilities and outcomes only.
2. **Nothing writes to memory without your confirmation.** The OS always shows pending updates and waits for your sign-off.
3. **Ingestion is always suggestion-first.** External sources surface as reviewed suggestions — you accept, modify, or reject each one.
4. **Stakeholder map content never reaches clients.** Political intelligence is permanently seller-only.
5. **Conflicts surface to you.** When two specialists disagree, you decide — the OS does not silently resolve disagreements.
6. **Every output is a draft.** You evaluate, modify, and own what you use. If you cannot defend it as your own thinking, do not use it.

---

## Contributing

This framework is open source under CC BY-NC-SA 4.0. Contributions are welcome:

- **Prompt improvements** — sharper agent calibration, better output formatting
- **Industry context files** — populated industry templates for specific sectors
- **Skill additions** — new skill cards for workflows that belong in the library
- **Portfolio templates** — anonymized examples for common solution categories

See CONTRIBUTING.md for guidelines.

**Contribution standard:** Contributions must maintain the framework's core commitment: every agent augments the practitioner's judgment, it does not replace it. Contributions that lower the quality bar or remove the human judgment requirement will not be accepted.

---

## License

Tech Seller OS · Open Source · CC BY-NC-SA 4.0  
Free for individual practitioner use.  
Commercial deployment requires a separate license.  
Contact: info@roseiq.co

---

*Rose Brandolino · RoseIQ · May 2026*

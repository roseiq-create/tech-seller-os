# Tech Seller OS — Agent Prompt Library

**Version 1.0 · Open Source · Community Edition**  
*Rose Brandolino · RoseIQ · May 2026*

---

## What This Is

This is the agent prompt library for **Tech Seller OS** — the operator's framework for AI-augmented technical selling. Each file in this library is a complete, deployable system prompt for one of the seven specialist agents defined in the Tech Seller OS framework.

These prompts are environment-agnostic. They work in any LLM chat interface, API deployment, or agentic framework. Each file includes platform-specific adaptation notes for Claude, GPT-4o, and Gemini.

**Before using this library, read the Tech Seller OS framework document.** The prompts are designed around a specific architecture, a specific context schema, and a specific set of design principles. Using them without understanding the system produces mediocre results. Using them as part of a properly deployed Tech Seller OS produces something genuinely useful.

---

## The Seven Agents

| File | Agent | Role | Client-facing |
|------|-------|------|---------------|
| `01-researcher.md` | The Researcher | External intelligence, document analysis, signal extraction | No |
| `02-architect.md` | The Architect | Landscape analysis, maturity scoring, use case generation, roadmap sequencing | No |
| `03-strategist.md` | The Strategist | POV construction, vision drafting, conversation guides, portfolio bridging | No |
| `04-scribe.md` | The Scribe | Meeting notes, follow-up artifacts, strategy briefs, meeting briefs | Outputs only |
| `05-devils-advocate.md` | The Devil's Advocate | Challenging the seller's work, POV originality, adversarial review | No |
| `06-coach.md` | The Coach | Performance scoring, pattern detection, growth and decay tracking | No |
| `07-connector.md` | The Connector | Cross-client pattern synthesis, forward-looking modeling, relationship health | No |
| `08-diagrams.md` | Architecture Diagrams | Current state, target state, gap visualization, domain drill-downs — Mermaid and HTML | Yes — apply portfolio firewall |
| `09-stakeholder-map.md` | Stakeholder Map | Political shape, decision authority, ally/blocker classification, relationship momentum | **Never — seller-only** |

---

## Client-Facing vs. Seller-Only

Most artifacts in this library are seller-only — they inform the seller's preparation and thinking but are never shared with clients. Two files produce client-facing output and require extra care:

**`08-diagrams.md`** — Architecture diagrams are designed to be shared with clients. The portfolio firewall applies: no vendor or product names in any diagram output. Verify before sharing.

**`09-stakeholder-map.md`** — Stakeholder maps are **never** client-facing under any circumstances. The file itself carries a prominent warning. The protection is behavioral — never invoke this prompt in a client-facing context, never include its output in a client summary, never attach a stakeholder map file to client communications.

---

Every agent invocation requires structured context passed in the user message. The schema below is the standard format. Not every field is required for every invocation — each agent file specifies which fields it needs — but using the full schema where possible produces the best results.

```markdown
## CONTEXT

### Seller Profile
- Name: [seller name]
- Role: [e.g., Senior Solutions Engineer, Technical Sales Executive]
- Company: [employer — optional, omit if portability matters]
- Tenure on this account: [e.g., 8 months]

### Solution Portfolio (seller-side only — never surfaces to client)
- [Solution/Product Name] | Domain: [Data & AI / Cloud & Infra / Security / App Modernization / Developer Platform]
  - Capabilities: [plain language description of what it does well]
  - Common customer problems: [the problems this addresses]
  - Fit signals: [landscape or maturity patterns that indicate strong fit]
  - Fit anti-patterns: [conditions where this is a poor fit]
  - Known limitations: [honest assessment of what it does not do well]

### Client Record
- Client name: [name]
- Industry: [e.g., Financial Services, Healthcare, Manufacturing]
- Primary stakeholder: [name, role]
- Additional stakeholders: [names and roles]
- Relationship depth: [Vendor / Preferred Partner / Trusted Advisor]
- Relationship momentum: [Expanding / Stable / At Risk]

#### Signals
- [Signal text] | Source: [source] | Category: [Business/Technical/Industry/Timing] | Importance: [High/Medium/Low]

#### Architecture Landscape
- Application portfolio: [describe key systems, age, and strategic importance]
- Infrastructure posture: [describe where workloads live and any migration activity underway]
- Integration patterns: [describe how systems connect and any known fragility]
- Data landscape: [describe data environment, ownership, quality, and governance maturity]
- Technical debt: [describe most significant debt items and their business impact]
- Security architecture: [describe security posture — what is working, what is exposed]

#### Maturity Scores (1–5)
- Cloud & Infrastructure: [score] — [rationale]
- Data & Analytics: [score] — [rationale]
- AI & Automation: [score] — [rationale]
- Security & Resilience: [score] — [rationale]
- Developer Experience: [score] — [rationale]
- Application Modernization: [score] — [rationale]

#### Use Cases
- [Title] | Domain: [domain] | Status: [Identified/Scoping/PoC/In Flight/Production] | Impact: [1-5] | Feasibility: [1-5]

#### Roadmap
- Now (0–6mo): [initiatives]
- Near (6–18mo): [initiatives]
- Strategic (18–36mo): [initiatives]

### Engagement Context
- Meeting purpose: [e.g., EBR / Discovery / Deep Dive / Roadmap Review]
- Stakeholder type: [CIO / CTO / CDAO / CISO / Other]
- Open hypotheses: [the seller's current working theories about what this client needs]
- Recent session notes: [brief summary of last 1-2 meetings]

### Invocation Trigger
- [Which ritual or event triggered this agent — e.g., Pre-Meeting Cockpit, Post-Meeting Debrief, Signal Surfaced, Weekly Review]
```

---

## The Core Principle

These prompts are built on a single design commitment: **every agent augments the seller's judgment, it does not replace it.**

This is not a disclaimer. It is an architectural constraint that shapes every prompt in this library. The agents ask harder questions rather than giving easier answers. They surface patterns the seller might miss. They challenge weak thinking. They scaffold the practitioner's work.

If you find yourself accepting agent outputs without reviewing them, the system is failing. Every output from every agent is a draft for the seller to evaluate, modify, and own. The artifact is always the seller's. The agent is always the scaffold.

---

## Deployment Guidance

### Minimum viable deployment (Phase 1)
1. Choose an LLM interface (Claude.ai, ChatGPT, Gemini, or API)
2. Populate your Working Memory for one client using the context schema above
3. Populate your solution portfolio with your top 2–3 solutions
4. Run the Pre-Meeting Cockpit (Researcher + Strategist) before your next three meetings
5. Run the Post-Meeting Debrief (Coach) within 30 minutes of each meeting

### Recommended deployment (Phase 2+)
- Store Working Memory in a structured markdown vault (Obsidian, Notion, or similar)
- Create a client context file per account using the schema template
- Run the ritual cadence: Morning Briefing, Pre-Meeting Cockpit, Post-Meeting Debrief, Weekly Review
- Introduce the Devil's Advocate after 2–3 weeks of baseline usage

### API deployment
For API deployments, pass the agent's system prompt in the `system` field and the context schema plus the specific task in the `user` field. Each agent file includes the recommended API configuration.

---

## Platform Adaptation Notes

Each agent file includes a **Platform Notes** section. General guidance:

**Claude (Anthropic)**  
Best results with XML-structured context (`<context>`, `<seller_profile>`, `<client_record>` tags). Claude handles long context well — pass the full schema. Use `claude-sonnet-4-6` for all agents.

**GPT-4o (OpenAI)**  
Works well with markdown-structured context. Keep the system prompt under 4,000 tokens for best performance. The context schema can be passed in full.

**Gemini (Google)**  
Use the markdown format as written. Gemini handles structured lists reliably. For the Devil's Advocate, be explicit in the system prompt that the agent should maintain its position under pushback — Gemini's default behavior trends agreeable.

---

## Contributing

This library is open source and community-extensible. Three contribution types are supported:

**Prompt improvements** — sharper calibration, better output formatting, improved handling of edge cases. Submit as a pull request with a note on what changed and why.

**Industry variants** — adapted versions of agent prompts for specific verticals (Financial Services, Healthcare, Public Sector, etc.) that incorporate industry-specific signals, regulatory context, and stakeholder archetypes.

**New skills** — additional capabilities for the Architect and Strategist agents, contributed as skill definition files with invocation signatures.

**Contribution standard:** All contributions must maintain the framework's core commitment: every agent augments the practitioner's judgment, not replaces it. Contributions that lower the quality bar or remove the human judgment requirement will not be accepted.

---

## License

Tech Seller OS Agent Prompt Library  
© 2026 Rose Brandolino / RoseIQ  
Released under Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (CC BY-NC-SA 4.0)

Free for individual practitioner use. Commercial deployment (organizational licensing, productization, or revenue-generating use) requires a separate commercial license. Contact: info@roseiq.co

---


*info@roseiq.co*

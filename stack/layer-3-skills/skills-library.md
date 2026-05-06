# Skills Library
## Tech Seller OS · Layer 3 · Skills

Skills are reusable instruction sets for workflows you execute repeatedly.
Each skill has a defined trigger, a defined agent sequence, and a defined
output. Written once — fires consistently without re-description.

**How to invoke a skill:**
- In Claude Code: type the shortcut (e.g. `pre first-heartland`)
- In free text: describe your intent (e.g. "prepare me for my CTO meeting")
- The Orchestrator routes to the correct skill automatically

**How to add a custom skill:**
Copy the skill card format below, define your trigger, agent sequence,
and output, and add it at the bottom of this file. The Orchestrator
will recognize it as a valid skill if you add its shortcut to CLAUDE.md.

---

## SKILL 01 — Pre-Meeting Cockpit

**Shortcut:** `pre [client]`  
**Trigger:** Any customer meeting within 90 minutes, or manual invocation before any technical customer interaction  
**Time to run:** ~60–90 seconds  

### Agent Sequence
```
Researcher → Strategist → Scribe → Devil's Advocate
```

### What Each Agent Does
**Researcher:** Reads the client record and sessions history. Summarizes the most relevant recent signals. Flags anything that has changed or emerged since the last meeting. Surfaces any overnight news or public developments about the client.

**Strategist:** Using the Researcher output and full client context, drafts a differentiated four-component POV (observed reality, tension, implication, direction) specific to this client and this meeting. Pulls from the POV corpus to check for structural repetition. Bridges relevant portfolio capabilities to client gaps without naming products.

**Scribe:** Using the POV and client context, generates a six-section meeting brief: 30-second read (win/risk/must-answer), stakeholder context, POV to land, discovery questions, likely friction, the ask.

**Devil's Advocate:** Reviews the meeting brief at the configured intensity level. Challenges weak POV components, softball discovery questions, and vague closes. Holds position on pushback unless a better argument is made.

### Output
- Meeting brief displayed in terminal
- Devil's Advocate critique displayed below
- Brief written to `sessions.yaml` as a pending pre-meeting entry
- Memory update confirmation prompt

### Configuration
```yaml
# In CLAUDE.md or per-invocation override:
challenge_intensity: 2  # 1=Constructive, 2=Direct, 3=Adversarial
```

---

## SKILL 02 — Post-Meeting Debrief

**Shortcut:** `post [client]`  
**Trigger:** Within 30 minutes of any customer meeting ending  
**Time to run:** ~10 minutes (seller input) + ~45 seconds (agent processing)  

### Agent Sequence
```
Coach → Scribe → Memory Update
```

### What Each Agent Does
**Coach:** Reads the seller's debrief answers and self-estimate. Scores performance across all eight dimensions using the dimension's definition. Provides specific observations from the debrief answers — not generic feedback. Identifies two practice priorities for the next session.

**Scribe:** Using the debrief and client context, drafts a follow-up email and session decision log. Decision log captures: decisions made, open questions, agreed actions, hypothesis updates.

**Memory Update (Orchestrator):** Lists all pending Working Memory updates based on what was learned. Waits for seller confirmation before writing anything.

### Seller Input Required
The seller answers six debrief questions before the agents run:
1. Most important thing learned that was not known before
2. Question that produced the most useful response — and why
3. Question avoided — and why
4. Moment momentum was lost and what caused it
5. How the meeting closed and the specific next step committed to
6. What is now known about the stakeholder's real technical constraint

Plus self-estimate: talk/listen ratio and overall quality score (1–10).

### Output
- Coach scores displayed (eight dimensions with specific observations)
- Two practice priorities named
- Follow-up email draft displayed
- Session decision log displayed
- Pending memory updates listed for confirmation

---

## SKILL 03 — Signal Extraction

**Shortcut:** `research [client]`  
**Trigger:** New document available, recent news on a client, or pre-meeting research request  
**Time to run:** ~30–60 seconds per source  

### Agent Sequence
```
Researcher → Suggestion Surface
```

### What the Researcher Does
Analyzes the provided source (URL fetched, document read, or free text) and extracts structured signals organized by category: Business, Technical, Industry, Timing. Each signal carries: text, source, source type, category, importance rating (High/Medium/Low), and whether it is stated or inferred.

Flags gaps — what this source suggests should exist but is notably absent.

### Suggestion Surface (Orchestrator)
Presents each extracted signal as a numbered suggestion. The seller accepts, modifies, or rejects each one. Nothing writes to Working Memory until confirmed.

### Output
- Numbered suggestion list displayed for review
- Confirmed signals written to `client.yaml → signals`
- Source registry updated with ingestion date and signal count

---

## SKILL 04 — Source Ingestion

**Shortcut:** `ingest [url or file path]`  
**Trigger:** Any external source — URL, PDF, DOCX, PPTX, architecture diagram, analyst report, product documentation  
**Time to run:** ~45–90 seconds depending on source length  

### Agent Sequence
```
Researcher (with source content) → Suggestion Surface → Selective Write
```

### Source Classification
The Orchestrator classifies the source before invoking the Researcher:
- **Portfolio source** (describes seller's solutions) → intelligence routes to `profile.yaml` portfolio update suggestions
- **Client source** (annual report, architecture doc, earnings call) → intelligence routes to `client.yaml` signal and landscape suggestions
- **Industry source** (regulatory doc, analyst report, competitive intel) → intelligence routes to `memory/industries/[slug]/` update suggestions

### What the Researcher Does
For each source type, applies the appropriate extraction lens:
- Annual reports and earnings calls: business themes, technology investment language, risk factors, regulatory mentions, CIO/CTO quotes
- Architecture documents and Visio diagrams: component names, integration patterns, infrastructure signals, technology stack indicators, gaps and fragility visible in the structure
- Presentations: slide titles as strategic signals, speaker notes as the honest version, roadmap slides, initiative names
- Analyst reports: industry benchmarks, maturity comparisons, specific client or competitor mentions
- Product documentation: capabilities, use cases, fit patterns, integration requirements

### Output
- Classified suggestion list by destination (portfolio / client signals / landscape / industry)
- Each suggestion labeled as stated or inferred with source citation
- Seller confirms, modifies, or rejects each suggestion
- Confirmed items written to the appropriate memory files

---

## SKILL 05 — Technical Assessment

**Shortcut:** `assess [client]`  
**Trigger:** First engagement assessment, post-discovery when enough landscape intelligence exists, or annual reassessment  
**Time to run:** ~90 seconds  

### Agent Sequence
```
Architect (dimension resolution → current state → target state → gap analysis)
```

### Dimension Resolution (pre-step)
Before the Architect runs, the Orchestrator resolves the active dimension set:
1. Reads `memory/seller/profile.yaml → maturity_dimensions`
2. Checks `client.yaml → maturity_dimensions_override`
3. Passes resolved set to the Architect — the Architect scores only these dimensions

### What the Architect Does
For each dimension in the resolved set:
- **Current score:** 1–5 using the dimension's scale definition from profile.yaml. Evidence cited from specific signals and landscape entries.
- **Target score:** Minimum sufficient for this client's stated priorities. Not necessarily 5. Rationale explains why this level is appropriate for their specific context. Industry-specific regulatory minimums noted.
- **Gap:** Specific capabilities, practices, or organizational changes required to close from current to target.

For each landscape domain (six fixed domains regardless of dimension customization):
- **Current state:** What exists today
- **Target state:** What the architecture needs to look like
- **Gap:** Specific changes required, with sequencing dependencies noted

### Output
- Full assessment displayed by dimension: current score, rationale, target score, rationale, gap
- Architecture landscape assessment: current and target state per domain
- Gap analysis summary: critical path, sequencing dependencies, quick wins, strategic gaps
- 3–4 diagnostic questions per dimension for live working session use
- Pending writes to `client.yaml` displayed for confirmation

---

## SKILL 06 — Use Case Generation

**Shortcut:** `usecases [client]`  
**Trigger:** Maturity assessment complete, or sufficient landscape intelligence exists to identify meaningful gaps  
**Time to run:** ~60 seconds  

### Agent Sequence
```
Architect (use case generation) → Portfolio Alignment Check
```

### Prerequisite Check
The Orchestrator verifies before running:
- `client.yaml → maturity` has at least some scores populated
- `client.yaml → landscape` has at least partial entries
- `client.yaml → signals` has at least 3 High importance signals

If prerequisites are not met, the Orchestrator prompts the seller to run `assess [client]` first.

### What the Architect Does
**Pass 1 — Vendor-neutral use cases:** Generates use cases based purely on the client's landscape gaps and maturity delta (current to target). Each use case is tied to a specific maturity gap and a stated client priority. No portfolio influence.

**Pass 2 — Portfolio-aligned use cases:** Reads `memory/portfolio-alignment/[client-slug].yaml` if it exists, or `profile.yaml` portfolio for fit patterns. Generates use cases where seller solutions are a plausible fit. Labels each use case as portfolio-aligned and describes the capability category — never the product name.

Both sets are presented clearly labeled. The seller decides what to take forward.

### Use Case Structure
Each use case includes: title, description, domain, business outcome link, dimension gap addressed, current-vs-target relationship, impact score, feasibility score, time horizon, dependencies, and voice attribution.

### Output
- Vendor-neutral use cases displayed
- Portfolio-aligned use cases displayed (labeled separately)
- Pending writes to `client.yaml → use_cases` for confirmation

---

## SKILL 07 — Architecture Diagram

**Shortcut:** `diagram [client]`  
**Trigger:** Pre-meeting with CTO/CDA/principal architect, strategy session preparation, or explicit request  
**Time to run:** ~60–90 seconds  

### Agent Sequence
```
Architect (two-pass: analysis → rendering)
```

### Diagram Types Available
When invoked, the Orchestrator asks which type:
- **Current state** — what the client's architecture looks like today
- **Target state** — where the architecture needs to go
- **Gap visualization** — current and target side by side with gaps annotated
- **Domain drill-down** — one domain in full detail (specify which domain and which stakeholder it is for)

### Two-Pass Generation
**Pass 1 — Structured analysis:** The Architect builds an intermediate representation: components by layer, their status, connections, and gaps. This analytical step ensures the diagram reflects client-specific intelligence rather than generic patterns.

**Pass 2 — Rendering:** The intermediate representation is translated into the output format.

### Output Formats
- **Mermaid (default):** Raw Mermaid code block, renders in Obsidian, GitHub, Notion, VS Code with plugin, and mermaid.live for PNG/SVG export
- **HTML (Claude Code):** Self-contained styled file written to `memory/clients/[slug]/diagrams/[type].html`, opens in browser, exports to PDF via browser print

### Portfolio Firewall
Architecture diagrams are client-facing artifacts. The Orchestrator verifies no portfolio product names appear before returning output.

---

## SKILL 08 — POV Draft and Review

**Shortcut:** `pov [client]`  
**Trigger:** Pre-meeting POV needed, or standalone POV development for a specific conversation  
**Time to run:** ~45 seconds  

### Agent Sequence
```
Strategist → Devil's Advocate
```

### What the Strategist Does
Drafts a four-component POV grounded in the client record:
- **Observed reality:** What is specifically true about this client's technical situation, cited from signals and landscape
- **Tension:** What is in conflict — two things that cannot both be true, or an approaching deadline and an unprepared organization
- **Implication:** What happens if the tension is not resolved — specific, consequential, not generic
- **Direction:** Where they need to go and why this direction is right for their specific context

Checks the POV corpus for structural repetition — the Strategist notes if this POV follows a pattern the seller has used recently.

Portfolio bridge: where the seller's solutions are relevant, the Strategist frames capabilities and outcomes — never product names.

### What the Devil's Advocate Does
Reviews at configured intensity. Checks for: generic category arguments, missing components, company-name-swap problem (could this be delivered to any client in this industry?), softness in the implication, vagueness in the direction.

### Output
- POV draft displayed with all four components labeled
- Devil's Advocate critique displayed
- Seller modifies and authors the final version
- Option to append final version to `pov-corpus.yaml` for originality tracking

---

## SKILL 09 — Weekly Review

**Shortcut:** `weekly`  
**Trigger:** Friday afternoon, or first day after a week with 3+ customer interactions  
**Time to run:** ~60 seconds  

### Agent Sequence
```
Connector → Coach
```

### What the Connector Does
Reads all active client folders. Surfaces:
- Cross-client patterns: themes appearing across multiple accounts simultaneously
- Relationship health flags: accounts showing cooling momentum or staleness signals
- One forward-looking opportunity alert: the single highest-priority proactive move
- One staleness flag: the workspace most overdue for an update

### What the Coach Does
Reviews this week's session scores across all clients. Identifies:
- What improved this week (with specific evidence)
- What declined (with specific evidence and when the pattern started)
- Two practice priorities for next week
- One POV worth writing nominated based on cross-client patterns

### Output
- Cross-client pattern summary displayed
- Relationship health flags displayed
- Opportunity alert displayed
- Coach weekly review displayed
- Practice priorities written to `memory/seller/context-strategy.md` for confirmation

---

## SKILL 10 — Strategy Brief Generation

**Shortcut:** `brief [client]`  
**Trigger:** Before an executive business review, quarterly strategy session, or explicit request  
**Time to run:** ~90 seconds  

### Agent Sequence
```
Scribe (full brief) + Scribe (client summary with portfolio firewall)
```

### Full Strategy Brief (Seller-Only — 10 Sections)
1. Client overview: name, industry, key stakeholders, relationship health, tenure
2. Signal summary: top signals by category, sourced and dated
3. Architecture landscape: current and target state summary by domain
4. Maturity snapshot: all active dimensions with current scores, target scores, and gap summary
5. Vision and direction: technology vision statement and target state narrative
6. Use case library: full use case list with scores, statuses, and business outcome links
7. Roadmap summary: three-horizon summary with key dependencies
8. Portfolio alignment: where seller solutions map to client gaps (internal — never in client summary)
9. Conversation guide: tailored for the primary technical stakeholder type
10. Health indicators: workspace completeness, relationship momentum, open risks

### Client Summary (Client-Facing — 6 Sections)
Portfolio firewall applied — no product names, no commercial context, no internal scores, no health ratings.
1. Engagement summary: what we have been working on and why it matters
2. Where you are today: honest current state in business language
3. Where you need to go: the technology direction and target state
4. Priority initiatives: top use cases in outcome language
5. Roadmap direction: three-horizon plan in plain language
6. Next steps: specific, named, dated

### Output
- Full strategy brief written to `memory/clients/[slug]/briefs/[date]-full-brief.md`
- Client summary written to `memory/clients/[slug]/briefs/[date]-client-summary.md`
- Both displayed for review before writing
- Portfolio firewall verification run on client summary before write

---

## ADDING CUSTOM SKILLS

Copy this template and fill in your skill:

```markdown
## SKILL [NUMBER] — [SKILL NAME]

**Shortcut:** `[shortcut] [client]`  
**Trigger:** [When this fires]  
**Time to run:** [Estimate]  

### Agent Sequence
```
[Agent1] → [Agent2] → [Agent3]
```

### What Each Agent Does
[Agent1]: [What it does]
[Agent2]: [What it does]

### Output
[What the seller sees and what gets written to memory]
```

After adding your skill here, add its shortcut to the `SHORTCUT VOCABULARY`
table in `CLAUDE.md` so the Orchestrator can route to it.

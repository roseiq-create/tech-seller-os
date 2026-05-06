# Layer 4 — Memory Protocol
## Tech Seller OS · Seven-Layer Stack

Build structured memory so your agents never start from scratch.
Do not assume the important stuff was retained.

---

## The Core Principle

Every LLM interaction starts with an empty context window. The only
intelligence available is what you explicitly provide. Working Memory
is the mechanism that makes every session smarter than the last —
but only if it is actively maintained.

The most common failure mode: a seller runs the system for three weeks,
gets value, then stops updating Working Memory after meetings. Within
two weeks, the pre-meeting briefs feel generic. Within a month, the
system is producing outputs disconnected from where the engagement
actually is. The compounding loop breaks silently.

The deliberate memory protocol prevents this.

---

## The File Structure

```
memory/
├── seller/                        PERMANENT — travels with you
│   ├── IDENTITY.md                Who you are and your rules
│   ├── profile.yaml               Portfolio + maturity dimensions
│   ├── context-strategy.md        Your priorities, skill focus, OS agenda
│   └── pov-corpus.yaml            Authored POVs over time
│
├── clients/
│   └── [client-slug]/             PER CLIENT — depth varies by tier
│       ├── account.yaml           Always exists — tier tag lives here
│       ├── ENGAGEMENT.md          Tier 2+ — hypothesis and health
│       ├── context-stakeholders.md Tier 2+
│       ├── context-client-strategy.md Tier 2+
│       ├── context-operating.md   Tier 2+
│       ├── client.yaml            Tier 2+ — signals, landscape, maturity
│       ├── sessions.yaml          All tiers — meeting history
│       ├── stakeholder-map.yaml   Tier 2+ — SELLER ONLY
│       └── diagrams/              Generated diagram files
│
├── industries/
│   └── [industry-slug]/           SHARED across clients in same sector
│       ├── industry-context.md
│       └── source-registry.md
│
└── portfolio-alignment/           PER CLIENT — SELLER ONLY
    └── [client-slug].yaml         Portfolio fit against current + target state
```

---

## The Deliberate Memory Protocol

### After Every Meeting (within 30 minutes)

These are non-negotiable. The 30-minute window matters — memory degrades
and the debrief becomes reconstruction rather than reflection.

- [ ] Run `post [client]` — this handles Coach scoring and Scribe draft
- [ ] Confirm or modify the memory updates the Orchestrator surfaces
- [ ] Update `ENGAGEMENT.md` hypothesis if your working theory changed
- [ ] Add any new High importance signals to `client.yaml`

### Same Day

- [ ] Update any maturity score rationale that changed based on what you learned
- [ ] Update use case statuses if they progressed or regressed
- [ ] Update open questions in `context-client-strategy.md`
- [ ] Note any stakeholder political observations in `context-stakeholders.md`

### Weekly (during weekly review)

- [ ] Update relationship momentum in `ENGAGEMENT.md` and `account.yaml`
- [ ] Update `stakeholder-map.yaml` for any political shifts
- [ ] Add a POV to `pov-corpus.yaml` if you authored one this week
- [ ] Update `memory/seller/context-strategy.md` with Coach practice priority

### Monthly

- [ ] Review all active client `ENGAGEMENT.md` files — are hypotheses current?
- [ ] Check industry context files — are signals still current?
- [ ] Refresh portfolio sources: `ingest [url]` for each source in `profile.yaml`
- [ ] Archive session entries older than 6 months to a separate history file

---

## What the Orchestrator Writes Automatically

The Orchestrator handles these writes after seller confirmation:
- Session entries to `sessions.yaml` after every Post-Meeting Debrief
- Signal additions to `client.yaml` after Signal Extraction or Source Ingestion
- Maturity score updates to `client.yaml` after Technical Assessment
- Use case additions to `client.yaml` after Use Case Generation
- Brief files to `memory/clients/[slug]/briefs/` after Strategy Brief Generation
- Diagram files to `memory/clients/[slug]/diagrams/` after Architecture Diagram

The Orchestrator NEVER writes without showing you what it will write first.
The confirmation prompt always appears before any write executes.

---

## What the Seller Maintains Manually

These require human judgment — the Orchestrator cannot update them reliably
without seller input:

- `IDENTITY.md` — your principles evolve through experience, not extraction
- `context-operating.md` — relationship norms are observed, not inferred
- `ENGAGEMENT.md → hypothesis` — your working theory is your intellectual work
- `profile.yaml → portfolio` — capabilities are best documented by you, then enriched by ingestion
- `stakeholder-map.yaml` — political assessments require human judgment

---

## Memory Health Indicators

The Connector agent flags these during the Weekly Review:

| Signal | What it means |
|--------|--------------|
| `sessions.yaml` last entry > 21 days | Engagement may be cooling |
| `ENGAGEMENT.md` hypothesis unchanged > 60 days | Hypothesis may be stale |
| `client.yaml` last_updated > 30 days | Landscape intelligence drifting |
| No High signals added in > 45 days | Signal capture has stopped |
| `context-stakeholders.md` not updated in > 30 days | Stakeholder map going cold |
| `profile.yaml` sources last_ingested > 60 days | Portfolio knowledge aging |

---

## The POV Corpus

`memory/seller/pov-corpus.yaml` is the seller's most valuable long-term
memory asset. Every POV you author — accepted, modified from AI suggestion,
or written from scratch — should be added here with:

```yaml
- date: "[DATE]"
  client: "[client-slug or industry if generic]"
  title: "[One-line description of the POV]"
  components:
    observed_reality: "[What was true about the client's situation]"
    tension: "[What was in conflict]"
    implication: "[What the consequence was]"
    direction: "[Where you recommended they go]"
  outcome: "[What happened — did it land? Did the client respond?]"
  originality_score: null  # Coach populates this
```

The Devil's Advocate reads the last five POVs before reviewing a new one.
A growing corpus that the Devil's Advocate challenges is the mechanism
by which your strategic thinking sharpens over time.

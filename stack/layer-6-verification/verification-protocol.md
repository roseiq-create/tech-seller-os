# Layer 6 — Verification
## Tech Seller OS · Seven-Layer Stack

Verify daily outputs in under a minute.
Periodically audit the agents and the OS to prevent the system going stale.

---

## Why Verification Exists

An AI system that you trust without verification is a system that will
eventually embarrass you in front of a client. The failure modes are
predictable: a hallucinated signal that sounds plausible, a portfolio
product name that slipped through the firewall, a POV that recycled
framing from a different client, a Coach score that accepted a deceptive
debrief at face value.

Verification is not about distrust of the agents. It is about maintaining
the calibration that makes the system trustworthy over time.

---

## The Daily Check (under 60 seconds)

Run this before sharing any agent output with a client or using it in
a meeting. Five questions:

```
DAILY OUTPUT CHECK

□ Output accuracy: Does this reflect what I actually know about this client?
  Is every claim traceable to a real signal or observation?

□ Tone match: Does this sound like peer-level technical communication,
  not a vendor pitch or a consulting report?

□ Facts correct: Are specific details (dates, numbers, system names,
  executive names) accurate to my knowledge?

□ Nothing hallucinated: Are there any claims that sound plausible but
  that I cannot trace to a specific source or observation?

□ Would I send this? If this were going directly to the CTO right now,
  would I be comfortable with every sentence?
```

If any check fails: do not use the output. Regenerate with corrected
context, or edit the output manually before using.

---

## The Portfolio Firewall Check (before any client-facing output)

Run this specifically on anything that will be shared with a client:

```
PORTFOLIO FIREWALL CHECK

□ No product names: Does this output contain any portfolio product names?
  (The Orchestrator runs this automatically, but verify manually for
  content you have edited after generation.)

□ No commercial context: Does this contain any reference to pricing,
  contracts, competitive positioning, or commercial terms?

□ No internal scores: Does this contain maturity scores, health ratings,
  relationship depth assessments, or Coach scores?

□ No stakeholder map content: Does this contain any political assessments,
  ally/blocker classifications, or relationship depth ratings for
  specific individuals?

□ Outcome language: Are all capability references described in terms of
  what the technology does for the client — not what it is called?
```

---

## The Macro Audit (monthly — 30 minutes)

Run this once a month to catch system-level drift before it becomes a problem.

### Agent Performance Audit
For each agent, ask: is it producing outputs I would trust and use?

```
AGENT AUDIT

Researcher:
□ Are extracted signals specific and sourced, or vague and generic?
□ Is it distinguishing stated from inferred intelligence?
□ Is it flagging gaps rather than filling them with assumptions?

Architect:
□ Are maturity scores evidence-based, or pattern-matched from industry defaults?
□ Are target scores genuinely calibrated to this client's priorities,
  or defaulting to 5 everywhere?
□ Are use cases client-specific, or could they be delivered to any
  company in this industry?

Strategist:
□ Are POVs containing all four components?
□ Is there a company-name-swap problem — would the POV work for a
  different client with the name changed?
□ Are portfolio bridges specific to this client's gaps?

Scribe:
□ Is client-facing output genuinely clean of internal context?
□ Are meeting briefs concise and scannable, or verbose?

Devil's Advocate:
□ Is it actually challenging weak work, or becoming agreeable?
□ Does it hold its position on pushback, or capitulate too easily?
□ Has challenge_intensity drifted toward 1 when 2 or 3 would be appropriate?

Coach:
□ Are scores honest, or is the system rewarding deceptive debriefs?
□ Are practice recommendations specific and actionable?
□ Are declining dimensions being flagged, or only improving ones surfaced?

Connector:
□ Are cross-client patterns genuine, or forced?
□ Are staleness flags appearing when accounts are genuinely inactive?
```

### Memory Health Audit
```
MEMORY AUDIT

□ Active clients: Is every Tier 2+ client record current within 30 days?
□ Hypotheses: Is every ENGAGEMENT.md hypothesis still my best read
  of what the client needs, or is it stale?
□ Signals: Are there High importance signals that should have been added
  after recent meetings but were not?
□ Portfolio: When did I last ingest the product documentation sources?
  Is my portfolio knowledge current?
□ POV corpus: Have I been adding authored POVs? Is the corpus growing?
□ Industry context: Are industry signal files current? When were sources
  last refreshed?
```

### System Health Audit
```
SYSTEM AUDIT

□ CLAUDE.md: Are the shortcuts still matching how I actually use the system?
  Have I added skills that need to be added to the shortcut table?
□ Dimension set: Are my maturity dimensions still the right ones for my
  current portfolio focus? Should any be added or removed?
□ Challenge intensity: Is the Devil's Advocate calibrated correctly?
  Am I running it too easy and getting softened output?
□ Working Memory writes: Am I confirming all pending writes, or skipping
  the confirmation and accepting without reviewing?
```

---

## Acting on Audit Findings

| Finding | Action |
|---------|--------|
| Agent producing generic outputs | Check if Working Memory is current; refresh context files |
| Devil's Advocate too agreeable | Increase challenge_intensity; check if it is updating on pushback without real arguments |
| Stale client records | Run `research [client]` and update context files |
| Portfolio knowledge aging | Run `ingest [url]` on product documentation sources |
| POV corpus not growing | Commit to adding one POV per week after the weekly review |
| Dimension set feels wrong | Update `profile.yaml → maturity_dimensions` and note the change date |

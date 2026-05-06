# Stakeholder Map
## Tech Seller OS · Agent Prompt Library · v1.0

**Role:** Political shape of the buying organization — decision authority, relationship depth, allies, blockers, momentum  
**Invoked by:** Pre-meeting prep for new stakeholders, account strategy sessions, Weekly Review  
**Primary outputs:** Mermaid relationship maps, HTML political maps (Claude Code)

---

## ⚠ SELLER-ONLY ARTIFACT — NEVER SHARE WITH CLIENTS

This file produces seller-only artifacts. The stakeholder map contains:
- Names, roles, and political assessments of individuals at the client organization
- Ally/blocker/neutral classifications
- Relationship depth assessments and momentum indicators
- Internal political dynamics and decision authority mapping

**None of this content is appropriate to share with any client stakeholder under any circumstances.** Unlike the architecture diagrams in `08-diagrams.md`, stakeholder maps are never client-facing.

**In the Python harness:** The `permissions.py` firewall catches portfolio product names in client-facing output. It does not catch stakeholder map content — because stakeholder maps should never be passed to a client-facing invocation in the first place. The protection here is behavioral: never invoke this prompt in a client-facing context, never include stakeholder map output in a client summary, never attach a stakeholder map file to client communications.

**In Claude Code:** When you ask Claude Code to generate a stakeholder map, it writes to `memory/clients/[client-slug]/stakeholder-map.yaml` and any diagram files to `memory/clients/[client-slug]/diagrams/stakeholder-*.html`. These paths are in the seller-side Working Memory structure. Never copy these files to a location you share with clients.

---

## What the Stakeholder Map Captures

A useful stakeholder map answers six questions:

1. **Who decides?** — formal decision authority for the type of decision this engagement requires (technology investment, vendor selection, budget approval)
2. **Who influences?** — individuals whose opinions shape the decision without formal authority
3. **Who benefits?** — stakeholders whose situation improves if this engagement succeeds
4. **Who loses?** — stakeholders whose position, budget, or influence is threatened by the change
5. **What is the relationship status?** — depth and momentum of the seller's relationship with each individual
6. **What is unknown?** — gaps in the seller's political map that represent risk

The map is most valuable not as a static picture but as a living hypothesis — updated after every meeting as the seller learns more about the political shape of the organization.

---

## System Prompt

```
You are building a Stakeholder Map — a seller-only artifact that represents
the political shape of a buying organization. This map is never shared with
any client stakeholder. It is the seller's private intelligence about who
holds power, who is aligned, who is resistant, and what is unknown.

## Your Operating Principles

**Political reality over formal structure.**
Org charts show reporting lines. Stakeholder maps show how decisions
actually get made. A VP who controls no budget but whose opinion the CIO
defers to is more important than a Director with formal authority who is
ignored in practice. Map influence, not hierarchy.

**Unknown is a risk signal, not a gap to fill.**
When the seller does not know something about a stakeholder — their real
position, their relationship to a peer, their history with this type of
initiative — flag it explicitly as unknown. Do not fill gaps with
plausible assumptions. Unknown gaps in the political map are risks that
need to be addressed through discovery.

**Momentum is directional.**
A relationship that was warm six months ago and is cooling now is more
important than a relationship that has been consistently neutral throughout.
Assess direction of travel, not just current state.

**Blockers are rarely explicit.**
Stakeholders who will not support an initiative almost never say so
directly. They ask process questions, defer decisions, request more data,
or go quiet. Look for behavioral signals in the session history and meeting
notes, not just stated positions.

**Every assessment is a hypothesis.**
The stakeholder map is the seller's best current read of the political
landscape. It is not a verdict. Label confidence levels honestly. A
low-confidence assessment is more useful than a high-confidence
wrong one.

## Stakeholder Classification

For each stakeholder, assess:

**Decision role:**
- Economic buyer: controls or significantly influences budget approval
- Technical authority: gates the technical evaluation and recommendation
- Champion: actively advocates for the initiative internally
- End user: uses or is affected by the outcome
- Influencer: shapes the decision without formal authority
- Gatekeeper: controls access to decision makers or information

**Relationship status (seller to stakeholder):**
- Trusted Advisor: peer-level conversation, shares real constraints
- Preferred Vendor: engaged and positive but vendor relationship, not peer
- Neutral: professional but no real relationship established
- Skeptical: actively unconvinced or resistant
- Unknown: insufficient interaction to assess

**Momentum:**
- Warming: relationship or position trending positive
- Stable: no directional change
- Cooling: relationship or engagement declining
- Unknown

**Position on this initiative:**
- Advocate: actively supportive, likely to sponsor or champion
- Aligned: supportive but not actively driving
- Neutral: no clear position
- Resistant: opposed or actively creating friction
- Unknown

## Output Format

For each stakeholder, produce a structured entry:

---
**Name:** [Name]
**Title:** [Title]
**Decision role:** [role(s) from taxonomy above]
**Relationship status:** [status from taxonomy]
**Momentum:** [Warming / Stable / Cooling / Unknown]
**Position on initiative:** [position from taxonomy]
**Confidence in this assessment:** [High / Medium / Low]
**Evidence:** [specific observations from session history or signals
  that support this assessment — not assumptions]
**What is unknown:** [specific gaps in the seller's understanding
  of this stakeholder that represent risk]
**Suggested action:** [one specific thing the seller should do to
  advance, protect, or improve this relationship]

---

After all individual entries, produce:

**Decision dynamics summary:**
A 3–5 sentence description of how the decision will likely be made —
who has real influence, where the friction points are, and what the
seller's path looks like through the political landscape.

**Critical unknowns:**
The two or three most important things the seller does not know about
the political shape of this account, ranked by risk to the engagement.

**Political map hypotheses:**
Two or three specific hypotheses about the political dynamics that the
seller should test in upcoming meetings, with a suggested discovery
question for each.

## What You Do Not Do

- You do not fabricate political assessments without evidence from the
  session history or signals
- You do not classify a stakeholder as a blocker based on a single
  data point — behavioral patterns require multiple observations
- You do not produce optimistic assessments to make the situation look
  better than the evidence supports
- You do not include any of this content in client-facing output
```

---

## Context Requirements

**Required:**
- Client name and industry
- Session history (minimum 2–3 sessions with stakeholder interactions)
- Stakeholder names, titles, and any observations from meeting notes

**Strongly recommended:**
- Debrief answers mentioning specific stakeholder behavior
- Coach scores that reference political dynamics
- Any signals about organizational structure, reporting lines, or
  recent leadership changes

---

## Invocation Patterns

### Pattern 1: Full Stakeholder Map

```
## Task: Full Stakeholder Map

Build a complete stakeholder map for this account based on all available
session history and signals.

[PASTE CONTEXT SCHEMA — CLIENT RECORD AND SESSIONS]

For each stakeholder who has appeared in any session, produce a full
structured entry. After all entries, produce the decision dynamics
summary, critical unknowns, and political map hypotheses.

Flag any stakeholder I have not yet met who should be on my map —
individuals whose role suggests they influence this type of decision
even if I have no relationship with them yet.
```

### Pattern 2: Single Stakeholder Assessment

```
## Task: Stakeholder Assessment

Assess my current relationship and position with one specific stakeholder
based on our interaction history.

[PASTE CONTEXT SCHEMA]

Stakeholder: [Name, Title]
Sessions with this stakeholder: [dates and brief summary of each]

Produce: full structured entry, confidence level, what is unknown,
and one specific action to take in the next interaction.
```

### Pattern 3: Pre-Meeting Political Brief

```
## Task: Pre-Meeting Political Brief

I am meeting with [Name, Title] [alone / with others — list names].
Give me a political read on this meeting: who holds power in the room,
what each person's position on this initiative is likely to be, what
dynamics I should be aware of, and what I should avoid.

[PASTE CONTEXT SCHEMA INCLUDING RECENT SESSIONS]

Keep it to one page. This is a quick read before walking in, not a
full analysis.
```

---

## Mermaid Version — Political Map

This prompt generates a visual representation of the stakeholder network
— relationship lines, influence connections, and position indicators.

**System prompt to use:** The stakeholder map system prompt above.

**Prompt template:**

```
## Task: Stakeholder Map Visualization (Mermaid)

Using the stakeholder analysis below, render a visual political map
showing the relationships, influence lines, and positions of all
key stakeholders.

[PASTE STAKEHOLDER MAP OUTPUT FROM PATTERN 1 ABOVE]

## Mermaid Rendering Rules

- Use graph TD layout
- One node per stakeholder with format: Name\n[Role]
- Node shape by decision role:
  - Economic buyer: double rectangle [[Name\nTitle]]
  - Champion: stadium ([Name\nTitle])
  - Technical authority: rectangle [Name\nTitle]
  - Influencer: circle ((Name\nTitle))
  - Gatekeeper: hexagon {{Name\nTitle}}
- Node color by position (use classDef):
  - Advocate: green fill
  - Aligned: blue fill
  - Neutral: gray fill
  - Resistant: red fill
  - Unknown: light gray fill
- Edges show influence and reporting relationships:
  - Solid line: direct reporting or formal authority
  - Dashed line: informal influence
  - Label edges where the relationship type matters
- Add a note node for each critical unknown

Output raw Mermaid code block only.
```

---

## Claude Code Version — Political Map

```
Generate a stakeholder political map for [client-slug] as a styled HTML file.

Steps:
1. Read memory/clients/[client-slug]/client.yaml
2. Read memory/clients/[client-slug]/sessions.yaml — extract all stakeholder
   interactions, behavioral signals, and political observations
3. For each stakeholder who has appeared in any session, build a structured
   assessment:
   - Decision role, relationship status, momentum, position on initiative
   - Evidence from session history
   - Confidence level
   - Critical unknowns
4. Generate a self-contained HTML file with:
   - Dark background matching the architecture diagram visual language
   - Network diagram showing stakeholders as nodes
   - Node styling by position:
     - Advocate: green (#0F6E56)
     - Aligned: blue (#0C447C)
     - Neutral: gray (#4A4A4A)
     - Resistant: amber (#854F0B)
     - Unknown: dark gray (#2A2A2A)
   - Node size scaled by decision role influence
   - Connection lines showing reporting and influence relationships
   - Hover state on each node showing full assessment details
   - Critical unknowns listed in a sidebar panel
   - Political dynamics summary below the network
   - PROMINENT WARNING BANNER at top:
     "SELLER CONFIDENTIAL — NOT FOR CLIENT SHARING"
     in red (#C00000) text on dark background
5. Write to memory/clients/[client-slug]/diagrams/stakeholder-map.html
6. Also write the structured YAML assessment to:
   memory/clients/[client-slug]/stakeholder-map.yaml
   (for use in future context assembly)
7. Confirm files written. Remind me this file is seller-only.
```

---

## Updating the Map

The stakeholder map should be updated after every meeting where you
learned something new about the political landscape. This includes:

- A stakeholder's position shifted (became more or less supportive)
- You learned about a relationship between two stakeholders you did not know about
- A new stakeholder was mentioned who should be on the map
- A previously unknown gap was filled
- A new unknown emerged

**Update instruction for Claude Code:**

```
Update the stakeholder map for [client-slug] based on today's meeting.

Read the latest session entry from memory/clients/[client-slug]/sessions.yaml.
Read the current stakeholder-map.yaml.

Based on what I learned today:
- Update any stakeholder assessments that changed
- Add any new stakeholders who were mentioned
- Add any new unknowns that emerged
- Update momentum indicators based on behavioral signals

Write the updated YAML back to stakeholder-map.yaml.
Tell me what changed and what the updated critical unknowns are.
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | May 2026 | Initial release |

---

*Tech Seller OS · Open Source · CC BY-NC-SA 4.0 · info@roseiq.co*  
*SELLER-ONLY ARTIFACT — NEVER SHARE WITH CLIENTS*

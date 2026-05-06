# Artifacts
## Tech Seller OS · Deliverable Templates

Artifacts are the outputs the OS produces for use in client conversations
and internal strategy work. Each template ships as a markdown file with
embedded agent invocation prompts — you can fill it in manually (operator
mode) or invoke the relevant agent to scaffold your thinking (augmented
mode). The artifact is always yours. The agent is always the scaffold.

---

## Artifact Index

### Client-Facing Artifacts
These are designed to be shared with clients. The portfolio firewall
applies — no vendor names, no internal scores, no commercial context.

| File | Artifact | Agent | When to use |
|------|----------|-------|-------------|
| `strategy-brief-client.md` | Client Strategy Summary | Scribe | EBR, quarterly review, new stakeholder onboarding |
| `meeting-brief.md` | Meeting Brief | Scribe | Before every customer meeting |
| `architecture-current-state.md` | Current State Architecture | Architect | Architecture review sessions |
| `architecture-target-state.md` | Target State Architecture | Architect | Strategy and vision sessions |
| `architecture-gap.md` | Gap Visualization | Architect | Roadmap and prioritization sessions |
| `use-case-summary.md` | Use Case Summary | Architect | Prioritization workshops |

### Seller-Only Artifacts
These are internal — they contain commercial context, scores, and
strategic intelligence not appropriate for client sharing.

| File | Artifact | Agent | When to use |
|------|----------|-------|-------------|
| `strategy-brief-full.md` | Full Strategy Brief | Scribe | Internal prep, EBR preparation |
| `pov-template.md` | POV Template | Strategist + Devil's Advocate | Pre-meeting POV development |
| `account-hypothesis.md` | Account Hypothesis | Strategist | Ongoing hypothesis tracking |
| `discovery-guide.md` | Discovery Guide | Architect | Technical discovery sessions |
| `coach-scorecard.md` | Coach Scorecard | Coach | Post-meeting debrief |
| `stakeholder-map-brief.md` | Stakeholder Map Brief | Connector | Political landscape summary |

---

## How to Use These Templates

### Manual (Operator Mode)
Open the template, read the field descriptions, fill in from your
knowledge of the client. This is the highest-fidelity version —
filling in manually forces you to notice what you do not know.

### Augmented (Claude Code)
Tell Claude Code which artifact you need and for which client:
```
Generate a meeting brief for first-heartland using the meeting-brief.md template
```
The Orchestrator invokes the relevant agent, assembles context from
Working Memory, and populates the template. Review and modify before using.

### Quality Check Before Using
Before sharing any client-facing artifact:
- [ ] No portfolio product names anywhere
- [ ] No internal scores or health ratings
- [ ] Every claim is something you can stand behind
- [ ] Tone is peer-level technical, not vendor-pitched
- [ ] Length is appropriate for the audience

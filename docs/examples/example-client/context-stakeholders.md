# STAKEHOLDER CONTEXT
# Client: First Heartland Bank
# Last updated: 2026-04-28

---

## PRIMARY TECHNICAL STAKEHOLDER

Name: Sarah Chen
Title: Chief Technology Officer
Reports to: CEO
Time in role: 20 months

### Technical Background
Prior technical experience: Software engineer early career, moved into platform architecture at a Series C fintech (payments infrastructure), then VP Engineering at a mid-size bank before this CTO role. Has personally shipped cloud-native systems and understands containerization, CI/CD, and event-driven architecture at a hands-on level.
Technical depth: Deep in cloud-native architecture patterns, API design, payments systems. Less deep in legacy core banking systems — she inherited the landscape, did not build it.
Architectural orientation: Strong preference for cloud-native patterns, event-driven integration, open standards. Skeptical of monolithic approaches and vendor lock-in. Values architectural reversibility.

### What She Cares About Most
Technical priorities:
- Unblocking the cloud migration — the 12% rate after 18 months frustrates her
- Establishing a data architecture that can support future AI initiatives
- Reducing the integration fragility that makes change expensive and risky

Business priorities (as she has expressed them):
- Positioning the bank's technology for the core banking decision — she wants to make the right call, not a rushed one driven by the contract deadline
- Building internal engineering credibility — the two failed migrations have affected team confidence

### How She Makes Technical Decisions
Decision style: Thinks architecturally, wants to understand the reasoning and trade-offs before committing. Not impulsive. Will take time to think through implications. Consensus-builder with her technical leads but makes the final call.
What triggers her confidence: Peer-level technical conversation that acknowledges the complexity of her specific situation. Reference patterns from similar-scale financial institutions. Honesty about what does not work.
What creates friction: Generic vendor positioning, lack of specificity about her actual constraints, solutions that ignore the organizational change required.

### Build vs. Buy Posture
Orientation: Shifting from strong build to pragmatic
Rationale: Engineering culture has historically been build-first. Sarah is pragmatic — she came from fintech where buying components and integrating well was the norm. Managing the cultural shift carefully.

### AI and Automation Maturity Orientation
Her read on AI: Pragmatist. Aware of the OCC model risk guidance implications. Wants AI capability but will not move faster than the data architecture and governance foundation can support. Has said: "We cannot build AI on a data landscape we do not understand."

### Relationship Status
Current depth: Preferred Partner
Momentum: Stable
Last substantive technical conversation: 2026-04-28
How she engages: Excellent in whiteboard working sessions — she draws, challenges, and thinks out loud. Disengages during presentations. Prefers peer conversation to formal briefings.

### What Has Landed Well
- 2026-01-20: Leading with the integration architecture as the real migration blocker — she had not heard it framed that way before
- 2026-02-15: Architecture pattern comparisons from fintech context she has lived in — peer reference resonates
- 2026-04-28: Naming the IAM fragility directly — she responded to the honesty

### What Has Not Landed
- 2025-12-01: Product capability overview — she shut down after 8 minutes. Does not want to see features.
- Generic cloud migration frameworks — she has seen them all. Needs specificity to her situation.

### Credibility Signals Observed
- 2026-01-20: When I described the specific failure mode of migrating fragile integrations before rationalizing them — she stopped and said "that's exactly what happened in attempt two." Shifted from evaluating-vendor to talking-to-peer.

---

## ADDITIONAL TECHNICAL STAKEHOLDERS

---
Name: Mark Torres
Title: Head of Cloud Infrastructure
Technical role: Cloud architecture decision authority for workload migration
Engagement role: Technical evaluator — his buy-in is required before Sarah will commit
Technical depth: Strong AWS practitioner — has done landing zones and cloud operating models at scale. Skeptical of vendor assessments from experience with low-quality work.
Position on this engagement: Moving from Neutral toward Aligned — the Feb 2026 maturity session shifted him
Key technical concern: He wants to see architectural rigor, not a vendor playbook. Will challenge generic recommendations.
Last interaction: 2026-04-28 (was in the architecture session)
Relationship status: Neutral — professional, no real relationship yet
Notes: Key ally to develop. If Mark is aligned, Sarah's confidence in the technical direction increases significantly. Focus on peer-level depth with him specifically.

---
Name: Priya Nair
Title: Head of Data Engineering
Technical role: Data architecture authority
Engagement role: Influencer — data architecture decisions go through her. Not currently engaged in this work.
Technical depth: Strong in data platform architecture, Spark/Databricks ecosystem, data governance. Less exposure to cloud migration or core banking.
Position on this engagement: Unknown — has not been in any sessions
Key technical concern: Unknown — need to get her in a session before finalizing any data architecture recommendations
Last interaction: None
Relationship status: Unknown
Notes: CRITICAL GAP. The CTO/CDAO organizational split means data architecture recommendations that do not include Priya will be challenged. Need to bring her in by May 2026.

---

## BUSINESS STAKEHOLDERS

---
Name: James Whitfield
Title: Chief Financial Officer
How they engage with technical decisions: Does not engage with technical detail. Focused on total cost of ownership, risk, and regulatory implications. The core banking decision will require his sign-off.
What they need: Business case with risk quantification and regulatory framing — not architecture diagrams.
Relationship status: No direct relationship — Sarah manages the CFO interface.

---

## POLITICAL SHAPE

Decision authority (formal): CTO for technology architecture. CFO for capital investment > $5M.
Decision authority (real): CTO makes the architecture call. CFO controls the budget that enables it.
Technical champion: Mark Torres is the emerging champion if we can win his confidence.
Key risk: The core banking vendor will be in front of Sarah with a migration narrative before we have established our strategic position. This is the most important competitive timing risk.
Budget owner: CFO — but Sarah controls the technology budget for assessment and advisory work.

Critical political unknown: How the CTO/CDAO relationship works on data architecture decisions. Priya Nair reports to the CDAO (Thomas Reid) who we have not met. If the CDAO has a different view of the data architecture direction, our recommendations could be caught in an internal disagreement.

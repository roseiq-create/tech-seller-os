# ENGAGEMENT IDENTITY
# Client: First Heartland Bank
# Created: 2025-11-01 | Last updated: 2026-04-28

---

## THIS ENGAGEMENT

Client: First Heartland Bank
Industry: Financial Services (Regional Banking)
Client size: Large Enterprise (~$4B assets under management)
Engagement type: Active technical strategy engagement
Tier: 2
Engagement started: 2025-11-01
Current phase: Architecture Assessment and Use Case Development

---

## MY GOAL IN THIS ENGAGEMENT

90-day goal: Complete the cloud migration sequencing assessment and get Sarah's team aligned on a phased migration approach that addresses the operating model gap before moving additional workloads. Have a named internal sponsor for the engagement by end of Q2 2026.

Longer-term goal: Become the technical strategy partner for First Heartland's core banking modernization decision — the most significant technology investment they will make in the next decade. Position this engagement as the strategic context in which that decision gets made, not as a separate vendor pitch.

---

## CURRENT HYPOTHESIS

2026-04-28: First Heartland's cloud migration is stalled not because of a technology gap but because of a sequencing problem. The 12% migration rate after 18 months reflects the easy workloads — the remaining 88% includes applications with fragile point-to-point integrations and no data portability plan. Moving those without establishing a cloud operating model and addressing the integration layer first would import the on-premises fragility into the cloud environment. The core banking contract expiry in 14 months creates a forcing function, but the risk is that the contract deadline drives a migration decision before the technical prerequisites are in place. The real conversation is about sequencing, not cloud adoption.

Previous hypotheses:
2026-01-15: First Heartland's cloud investment is underperforming because they lack a defined cloud operating model. The 12% migration rate is a symptom of this gap — without a landing zone, cost governance, and a defined migration pattern, workload migration stalls.
2025-12-01: First Heartland needs cloud migration support. [Note: this hypothesis was too generic — evolved significantly after the Q1 architecture review]

---

## TECHNICAL ENGAGEMENT CONTEXT

Primary technical problem area: Cloud migration sequencing + data architecture as a prerequisite for both successful migration and future AI/analytics capability

Technical complexity level: High — 22-year-old core banking system, multiple failed migration attempts, significant point-to-point integration debt, no cloud operating model

Build vs. buy orientation: Historically strong build preference driven by legacy engineering culture. CTO came from fintech and is shifting this — pragmatic mix emerging. Core banking is likely buy/SaaS replacement.

Architecture decision-making: CTO has final authority on architecture. Defers to the cloud infrastructure lead (Mark Torres) on cloud-specific decisions. Data architecture decisions involve the Head of Data Engineering (Priya Nair) who reports to the CDAO, not the CTO — this creates a coordination dependency.

Current technical momentum: AWS account active, initial cloud team formed, cloud operating model work stalled at framework stage. Core banking assessment working group meeting quarterly. Data governance initiative just started.

---

## ENGAGEMENT HEALTH

Last substantive technical interaction: 2026-04-28 (architecture working session)
Meeting frequency: Bi-weekly
Momentum: Stable
Momentum rationale: Consistent engagement but CTO bandwidth constrained by ongoing regulatory examination. Meetings happening but decision velocity is slow.

Primary risk to this engagement: The core banking vendor contract expiry creates urgency that could push First Heartland toward a vendor selection decision before we have established strategic context — making the engagement reactive rather than advisory.

---

## KEY MILESTONES

[x] Initial discovery calls with CTO and cloud infrastructure lead — Nov 2025
[x] Architecture landscape documented — Jan 2026
[x] Maturity assessment completed — Feb 2026
[ ] Cloud migration sequencing recommendation delivered — target May 2026
[ ] Core banking modernization options framework presented — target Jun 2026
[ ] Named internal sponsor engaged — target Jun 2026
[ ] Use case library prioritized with stakeholders — target Jul 2026

---

## ENGAGEMENT NOTES

2026-04-28: Good session on integration architecture. Sarah confirmed the IAM fragility concern — "inherited landmines" is her phrase. This is a bigger blocker than she had previously shared. The CTO/CDAO coordination issue on data architecture came up — Priya Nair needs to be brought into the conversation before we finalize any data architecture recommendations.

2026-02-15: Maturity assessment session with Sarah and Mark Torres (cloud infrastructure lead). Mark is skeptical of external assessments but engaged well when the conversation moved to specific technical patterns. Strong ally if we can demonstrate architectural depth.

2026-01-20: First architecture session. Sarah's fintech background means she can go deep — she was more candid about the failed migration attempts than expected. Two prior attempts both stalled on integration complexity, not cloud readiness. This is the key insight that changed my hypothesis.

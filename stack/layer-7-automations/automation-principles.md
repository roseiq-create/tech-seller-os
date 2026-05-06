# Layer 7 — Automations
## Tech Seller OS · Seven-Layer Stack

The top of the stack. Only automate trusted workflows.
Produce drafts instead of direct actions. Always keep an active log.

---

## The Automation Principle

Automations sit at the top of the stack because they are the last thing
you should build, not the first. An automation is a workflow you have
run manually enough times to know exactly what it should do, verified
it does it correctly, and decided the manual overhead is worth eliminating.

Automating a workflow you have not yet verified means automating the
mistakes at scale. Do not do this.

The three rules for Tech Seller OS automations:

**Rule 1: Only automate trusted workflows.**
A workflow is trusted when you have run it manually 10+ times and the
output has been consistently accurate and useful. If you have any doubt
about the output quality, it is not ready to automate.

**Rule 2: Produce drafts, not direct actions.**
No automation in Tech Seller OS should send an email, create a calendar
event, update a CRM record, or take any external action without seller
review. Automations produce drafts that the seller reviews and executes.
The single exception: Writing to your own Working Memory files after
seller confirmation is allowed as an automated action.

**Rule 3: Always keep an active log.**
Every automated workflow execution is logged with timestamp, trigger,
what ran, what was produced, and whether the seller reviewed and acted.
If you cannot audit what your automation did, you cannot catch when it
starts doing the wrong thing.

---

## The Automation Maturity Path

Build automations in this sequence. Each stage requires the prior stage
to be running reliably for 2+ weeks before progressing.

### Stage 1 — Ritual Shortcuts (already built)
The shortcut vocabulary in CLAUDE.md. These are not true automations —
they are fast-path invocations of manual workflows. You still type the
shortcut and review the output.

### Stage 2 — Calendar-Triggered Pre-Meeting
The pre-meeting cockpit fires automatically when a customer meeting
appears on the calendar within 90 minutes. You wake up to a pending
brief ready to review.

**Requires:** n8n or similar watching your calendar. When a meeting is
detected, it fires `pre [client]` and writes the brief to a staging file
for your review. You review and confirm before the brief is finalized.

**Trust threshold:** Run manually 20+ times with consistent quality.
Verify the client detection (correct client slug for each meeting) works
reliably before automating.

### Stage 3 — Scheduled Research Refresh
On a weekly schedule, the Researcher checks each active client folder,
identifies sources due for refresh (last_ingested > 30 days), fetches
them, and surfaces a batch suggestion review.

**Requires:** n8n with a weekly trigger and access to the source registry
in each client folder. Suggestions appear as a weekly batch for review —
not auto-written.

### Stage 4 — Industry Feed Monitoring
On a daily or weekly schedule, the Researcher monitors RSS feeds or URLs
in the industry source registry and surfaces new signals for review.

**Requires:** n8n with feed monitoring. All extractions surface as
suggestions — nothing writes to industry context files without review.

### Stage 5 — Post-Meeting Email Draft
After the Post-Meeting Debrief, the Scribe's follow-up draft is
automatically formatted and placed in your email Drafts folder
for review and send.

**Requires:** n8n with email integration (Gmail, Outlook). Draft only —
never auto-send. Trust threshold: 30+ days of accurate draft quality.

---

## The Automation Log

Maintain a log of what is automated and what it is doing. Review it
during the monthly macro audit.

```yaml
# automation-log.yaml (optional — keep in memory/seller/)
automations:
  - name: "Calendar-triggered pre-meeting cockpit"
    status: "active"
    trigger: "Calendar event with client name in title, 90 minutes out"
    what_it_does: "Fires pre [client-slug], writes brief to staging"
    seller_action_required: "Review brief and confirm before meeting"
    activated_date: "[DATE]"
    manual_runs_before_automation: 23
    last_reviewed: "[DATE]"
    issues_observed: []

  - name: "Weekly source refresh"
    status: "active"
    trigger: "Every Friday at 6am"
    what_it_does: "Checks source registry, fetches stale sources, surfaces batch suggestions"
    seller_action_required: "Review weekly suggestion batch on Friday morning"
    activated_date: "[DATE]"
    manual_runs_before_automation: 12
    last_reviewed: "[DATE]"
    issues_observed: []
```

---

## What Should Never Be Automated

Regardless of how reliable the workflow is, these actions require
the seller to be in the loop every time:

- **Sending any external communication** (email, Slack, Teams)
- **CRM record updates** (too much shared system risk)
- **Updating the hypothesis in ENGAGEMENT.md** (requires human judgment)
- **Stakeholder map updates** (political assessments require human judgment)
- **POV corpus additions** (authorship must be deliberate)
- **Maturity score changes** (assessment requires human review of evidence)

The test: if the automation makes a mistake on this action, does it
create a visible problem for the seller or a client? If yes, do not
automate it.

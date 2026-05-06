# Layer 5 — Connections & Permissions
## Tech Seller OS · Seven-Layer Stack

How your OS acts in the real world.
Always start read-only. Earn write access. Tighter permissions as capability grows.

---

## The Principle

The more your OS can do, the tighter your permissions must be.

Every connection that touches external systems carries risk:
- Leaking confidential client assessment data
- Sending something before you have reviewed it
- An agent writing to a CRM record that overwrites correct data with wrong data
- A draft email going out as a sent email

These are not theoretical risks. They are the failure modes that make
practitioners distrust AI systems and abandon them. The permission model
in Tech Seller OS is designed to prevent them structurally, not just through
good intentions.

---

## Permission Tiers

| Tier | Description | When to use |
|------|-------------|-------------|
| **Read-only** | Agent reads data, never writes | Default for all new connections |
| **Draft** | Agent produces draft output, seller sends or applies | Use after read-only is verified accurate |
| **Confirmed write** | Agent writes after seller confirms | Use for Working Memory updates |
| **Automated write** | Agent writes without seller review | Only for fully trusted, low-risk workflows with 30+ day track record |

---

## Connection Registry

### File System (Working Memory)
- **Read:** Always — all memory files
- **Write:** Confirmed write — Orchestrator shows pending updates, seller confirms
- **Notes:** This is the core of the system. All writes are confirmed.

### Web / Research (URL fetching)
- **Read:** Always — Researcher fetches public URLs on request
- **Write:** None — the system never writes to external web sources
- **Notes:** Extracted intelligence surfaces as suggestions for Working Memory — not direct writes

### Email
- **Read:** Read-only to start — read recent emails from a contact before a meeting
- **Write:** Draft only — never automated send
- **Trust building:** Run draft mode for 2+ weeks and verify output quality before trusting
- **Notes:** Email drafts from the Scribe should always be reviewed before sending. The Scribe produces drafts, not sent emails.

### Calendar
- **Read:** Read-only — check for upcoming meetings to pre-trigger rituals
- **Write:** Suggest only — never auto-create calendar entries
- **Notes:** Calendar writes are high-risk. A misfired calendar event creates visible problems. Keep read-only indefinitely.

### CRM (Salesforce, Dynamics, HubSpot)
- **Read:** Read-only — pull account history and contact data before meetings
- **Write:** Draft updates — produce CRM update text for seller to paste
- **Trust building:** Do not automate CRM writes until 30+ days of accurate draft output
- **Notes:** CRM is a shared system. Automated writes affect colleagues. Be conservative.

### Knowledge Bases (Confluence, SharePoint, Notion)
- **Read:** Read-only — reference product documentation, competitive intel, internal resources
- **Write:** Draft only — produce content for seller to review and publish
- **Notes:** Never auto-publish to internal knowledge bases.

---

## The Two Permanent Rules

These cannot be overridden by any connection configuration:

**1. Stakeholder map data never leaves the file system.**
`stakeholder-map.yaml` content is never passed to any external connection —
not email drafts, not CRM updates, not calendar entries, not any other
external system. Political intelligence is permanently seller-only.

**2. Portfolio product names never appear in client-facing output.**
No connection that produces client-facing content receives portfolio
product names. The portfolio firewall runs before any client-facing
write, regardless of connection type.

---

## Advanced: n8n Integration (Scenario 3+)

For practitioners who want to automate connections to external systems,
n8n is the recommended workflow automation layer. It sits between the
OS and external systems, enforcing the permission model programmatically.

Common n8n workflows for Tech Seller OS:
- **Pre-meeting trigger:** n8n detects a calendar event 90 minutes out, fires `pre [client]` automatically
- **Email-to-signal:** n8n reads a new email from a key client contact, passes it to the Researcher for signal extraction
- **CRM enrichment:** n8n reads the Scribe's post-meeting summary and drafts a CRM update for seller review
- **Industry feed:** n8n monitors RSS feeds for industry news, passes to Researcher for industry signal extraction on a schedule

All n8n workflows that write to external systems must produce drafts
reviewed by the seller — not automated sends or commits.

---

## Connection Trust Log

Maintain a simple log of which connections you have tested and at what
permission tier you have elevated them to:

```yaml
# connection-trust-log.yaml (optional — keep in memory/seller/)
connections:
  - name: "File system"
    tier: "confirmed_write"
    elevated_date: "[DATE]"
    notes: "Core system — always confirmed write"

  - name: "Web research"
    tier: "read_only"
    elevated_date: "[DATE]"
    notes: "Read-only by design — no write path"

  - name: "Email"
    tier: "draft"
    elevated_date: "[DATE]"
    notes: "Drafts reviewed for 3 weeks — quality good"
    never_automate: true
```

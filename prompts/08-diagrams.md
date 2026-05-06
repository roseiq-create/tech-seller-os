# Architecture Diagrams
## Tech Seller OS · Agent Prompt Library · v1.0

**Role:** Visual representation of client architecture — current state, target state, gap, and domain drill-downs  
**Invoked by:** Pre-meeting prep, strategy brief generation, client summary, explicit request  
**Primary outputs:** Mermaid diagrams (default), styled HTML files (Claude Code enhanced version)  
**Client-facing:** Yes — architecture diagrams are designed to be shared with clients. Apply the portfolio firewall: no vendor or product names in any diagram output.

---

## How This File Works

This file contains prompt templates for four diagram types. Each type has two rendering versions:

- **Mermaid (default):** Copy the prompt into any LLM. Output is valid Mermaid syntax that renders in Obsidian, GitHub, Notion, or any Mermaid-compatible viewer.
- **HTML (Claude Code):** Paste the instruction into Claude Code. Output is a self-contained HTML file written to your client's folder, openable in any browser, exportable as PDF.

**Two-pass approach:** Each diagram prompt uses two sequential steps. Step 1 is analytical — the Architect builds a structured intermediate representation of nodes, layers, and connections. Step 2 is rendering — that representation is translated into the target format. Do not skip Step 1. Diagrams generated without the analytical pass are generic and miss client-specific signals.

**The portfolio firewall applies to all diagrams.** Architecture diagrams are client-facing artifacts. No portfolio product names, vendor names, or commercial references appear anywhere in any diagram output. Technology layers and components are described by capability category and function — not by product name.

---

## Diagram Type 1 — Current State Architecture

**Purpose:** A visual representation of the client's technology landscape as it exists today. Organized by architectural layer. Shows the key systems, their relationships, and any visible gaps or fragility signals. Gives the client a shared picture of where they are — which is often more valuable than any recommendation, because many clients have never seen their own landscape represented coherently.

---

### Mermaid Version — Current State

**System prompt to use:** `02-architect.md` system prompt

**Prompt template:**

```
## Task: Current State Architecture Diagram (Mermaid)

Using the client context below, produce a current state architecture diagram
in two steps.

[PASTE FULL CONTEXT SCHEMA HERE]

## Step 1 — Structured Analysis

Before generating any diagram syntax, produce a structured intermediate
representation of the client's current architecture organized into layers.
For each layer, list the components present based on the landscape entries
and signals. Be specific to this client — use what is documented, not
generic industry assumptions.

Layers to analyze:
- Business applications (core business systems, customer-facing platforms,
  operational tools)
- Data and integration (data stores, integration mechanisms, data flows)
- Infrastructure (compute, network, cloud or on-premises posture)
- Security (identity, perimeter, detection — only what is documented)

For each component, note:
- Name/description (capability-based, no vendor names)
- Status: [Active / Legacy / At Risk / Unknown]
- Key connections to other components
- Any fragility or debt signals from the landscape or signals data

## Step 2 — Mermaid Rendering

Translate the Step 1 analysis into a valid Mermaid diagram using this
structure and syntax rules:

Syntax rules:
- Use graph TD (top-down) layout
- Group components into subgraphs by layer
- Use these node styles consistently:
  - Active systems: rectangular nodes [System Name]
  - Legacy or at-risk systems: stadium nodes ([System Name])
  - Unknown status: hexagon nodes {{System Name}}
  - Integration points: rounded nodes (Integration Type)
- Connect nodes with arrows showing data or integration flow
- Add brief edge labels where the connection type matters
- Mark fragile or at-risk connections with a note

Output the raw Mermaid code block only — no explanation before or after
the code block. The diagram must render without errors.

Example structure (do not copy content — follow structure only):
```mermaid
graph TD
  subgraph Business Applications
    A[Core Business Platform]
    B([Legacy Operations System])
    C[Customer Portal]
  end
  subgraph Data and Integration
    D[(Central Data Store)]
    E(Batch ETL Process)
    F{{Undocumented Middleware}}
  end
  subgraph Infrastructure
    G[On-Premises Data Center]
    H[Cloud Environment - Early Stage]
  end
  A --> E
  B --> E
  E --> D
  C --> F
  F --> D
  D --> H
```
```

---

### Claude Code Version — Current State

**Paste this instruction into Claude Code:**

```
Generate a current state architecture diagram for [client-slug] as a
styled HTML file.

Steps:
1. Read memory/clients/[client-slug]/client.yaml
2. Read memory/seller/profile.yaml (for portfolio firewall check only —
   no portfolio names appear in the output)
3. Analyze the architecture landscape and signals to identify:
   - Key systems organized by layer (business applications, data and
     integration, infrastructure, security)
   - Status of each component (active, legacy, at-risk, unknown)
   - Integration connections and their fragility
   - Gaps visible in the landscape documentation
4. Generate a self-contained HTML file with the following design:
   - Dark navy background (#0C2340)
   - Architecture rendered as layered swimlane diagram
   - Layers as horizontal bands, components as styled boxes within each band
   - Color coding:
     - Active systems: blue (#0C447C) with white text
     - Legacy or at-risk systems: amber (#854F0B) with white text
     - Unknown status: gray (#4A4A4A) with white text
     - Integration connectors: lines with arrowheads, color indicates
       type (solid = primary, dashed = fragile or undocumented)
   - Client name and "Current State Architecture" as header
   - Today's date as subtitle
   - A legend explaining color coding
   - No vendor or product names anywhere in the output
5. Verify the portfolio firewall: scan the generated HTML for any string
   matching portfolio product names from profile.yaml. If found, replace
   with capability-category language before writing the file.
6. Write the file to:
   memory/clients/[client-slug]/diagrams/current-state.html
7. Confirm the file was written and tell me how to open it.
```

---

## Diagram Type 2 — Target State Architecture

**Purpose:** A visual representation of where the client's architecture needs to go in 3–5 years. Organized by the same layers as the current state, showing the target posture for each domain. Used in strategy conversations to make the direction concrete and discussable. Most effective when shown alongside the current state so the delta is visible.

---

### Mermaid Version — Target State

**System prompt to use:** `02-architect.md` system prompt

**Prompt template:**

```
## Task: Target State Architecture Diagram (Mermaid)

Using the client context below, produce a target state architecture diagram
in two steps. The target state should be derived from: the technology vision
statement (if present), the gap analysis, the use case library, and the
maturity score directions. It represents the architecture needed to achieve
the client's stated priorities — not an idealized end state.

[PASTE FULL CONTEXT SCHEMA HERE]

## Step 1 — Structured Analysis

Produce a structured intermediate representation of the target architecture
organized by layer. For each layer, describe the target posture based on
what the client needs to achieve their stated priorities.

Layers to analyze:
- Business applications (rationalized portfolio, modernization targets,
  new capabilities needed)
- Data and integration (target data architecture, integration approach,
  analytics capability)
- Infrastructure (target cloud posture, migration outcome)
- Security (target security architecture based on maturity direction)

For each component, note:
- Description (capability-based, no vendor names)
- Change type: [New / Modernized / Retained / Decommissioned]
- Connection to a specific use case or priority from the client record
- Key dependencies (what must exist before this can be achieved)

## Step 2 — Mermaid Rendering

Translate the Step 1 analysis into valid Mermaid syntax using this
structure and syntax rules:

Syntax rules:
- Use graph TD layout with subgraphs by layer
- Node styles by change type:
  - New capabilities: [New: Capability Description]
  - Modernized from current: [Modernized: System Description]
  - Retained systems: [Retained: System Description]
  - Decommissioned: use strikethrough in label if supported, or note
    in a comment
- Add dependency arrows between components where sequencing matters
- Label key transitions with the horizon (Now / Near / Strategic)

Output raw Mermaid code block only. No explanation before or after.
```

---

### Claude Code Version — Target State

```
Generate a target state architecture diagram for [client-slug] as a
styled HTML file.

Steps:
1. Read memory/clients/[client-slug]/client.yaml
2. Derive the target architecture from: vision statement, maturity score
   directions, use case library, and stated priorities. The target state
   is what the client needs to achieve their priorities — not a generic
   best practice.
3. Organize by layer: business applications, data and integration,
   infrastructure, security.
4. For each component classify as: New / Modernized / Retained / Decommissioned.
   Connect each new or modernized component to a specific use case or priority.
5. Generate a self-contained HTML file with:
   - Same dark navy background and design language as current-state.html
     (consistent visual language so they can be viewed side by side)
   - Color coding by change type:
     - New capabilities: green (#0F6E56)
     - Modernized: blue (#0C447C)
     - Retained: gray (#4A4A4A)
     - Decommissioned: faded / low opacity
   - Time horizon labels (Now / Near / Strategic) on components where relevant
   - Header: [Client Name] — Target State Architecture (3-5 Year Horizon)
   - No vendor or product names anywhere
6. Portfolio firewall check before writing.
7. Write to memory/clients/[client-slug]/diagrams/target-state.html
8. Confirm file written and tell me how to open it.
```

---

## Diagram Type 3 — Gap Visualization

**Purpose:** Current state and target state shown side by side with the gaps explicitly called out. The most useful diagram for strategy conversations because it makes the journey concrete — not just where we are and where we're going, but what specifically has to change and in what sequence. This is the diagram to bring to a roadmap conversation.

---

### Mermaid Version — Gap Visualization

**System prompt to use:** `02-architect.md` system prompt

**Prompt template:**

```
## Task: Gap Visualization Diagram (Mermaid)

Produce a gap visualization showing current state, target state, and the
specific gaps between them. This is the most strategically important diagram
— it makes the transformation journey concrete and discussable.

[PASTE FULL CONTEXT SCHEMA HERE]

## Step 1 — Gap Analysis

For each architectural layer, identify the specific gaps between current
and target state. A gap is a concrete change required — not a vague
improvement direction.

For each gap:
- Layer: which domain this gap belongs to
- Current state: what exists today (specific)
- Target state: what is needed (specific)
- Gap description: what the change requires
- Priority: [High / Medium / Low] — based on use case scores and
  stated client priorities
- Horizon: [Now / Near / Strategic] — based on roadmap sequencing
- Dependencies: what must be resolved before this gap can close

## Step 2 — Mermaid Rendering

Render as a structured comparison diagram:

Syntax approach:
- Use graph LR (left-right) layout
- Left column: current state nodes
- Right column: target state nodes
- Gap arrows connecting current to target, labeled with gap description
- Color the arrows by priority:
  - High priority gaps: red arrows (marked in edge label)
  - Medium: amber
  - Low: gray
- Group by layer using subgraphs

Output raw Mermaid code block only.
```

---

### Claude Code Version — Gap Visualization

```
Generate a gap visualization diagram for [client-slug] as a styled HTML file.
This is the most strategically important diagram — show current state on the
left, target state on the right, and gaps as annotated transitions between them.

Steps:
1. Read memory/clients/[client-slug]/client.yaml
2. For each architectural layer, identify specific gaps:
   - What exists today (from landscape documentation)
   - What is needed (from vision, use cases, maturity directions)
   - What the change requires (the specific gap)
   - Priority and horizon from use case scoring and roadmap
3. Generate a self-contained HTML file with:
   - Two-panel layout: Current State (left) and Target State (right)
   - Each panel organized by layer as horizontal bands
   - Gap annotations as arrows crossing from left to right panel,
     color-coded by priority:
     - High: amber (#854F0B)
     - Medium: blue (#0C447C)
     - Low: gray (#4A4A4A)
   - Each gap arrow labeled with a brief description and horizon
     (Now / Near / Strategic)
   - Summary section below diagram: gap count by priority,
     critical dependencies flagged
   - No vendor or product names anywhere
4. Portfolio firewall check before writing.
5. Write to memory/clients/[client-slug]/diagrams/gap-visualization.html
6. Confirm and tell me how to open it.
```

---

## Diagram Type 4 — Domain Drill-Down

**Purpose:** A detailed view of a single architectural domain — the full picture of what exists, what is needed, and how it connects, at a level of detail not possible in an overview diagram. Use this when a conversation goes deep on a specific area: a CDAO wants to understand the data architecture, a CISO wants to see the security posture in detail, a CTO wants to understand the integration landscape.

The five domains are: Data & Analytics, Cloud & Infrastructure, Security & Resilience, Application Modernization, Developer Platform.

---

### Mermaid Version — Domain Drill-Down

**System prompt to use:** `02-architect.md` system prompt

**Prompt template:**

```
## Task: Domain Drill-Down Diagram (Mermaid)

Produce a detailed architecture diagram for a single domain. Go deeper
than the overview diagrams — show the internal structure of this domain,
the relationships between components within it, and the connections to
adjacent domains.

[PASTE FULL CONTEXT SCHEMA HERE]

## Domain to diagram:
[DATA & ANALYTICS / CLOUD & INFRASTRUCTURE / SECURITY & RESILIENCE /
APPLICATION MODERNIZATION / DEVELOPER PLATFORM]

## Stakeholder this is for:
[e.g. CDAO, CISO, CTO — shapes what to emphasize]

## Step 1 — Domain Analysis

Analyze this domain in detail using all available signals and landscape
entries. Identify:

Current state components:
- All systems, platforms, and capabilities present in this domain
- How they connect internally
- How they connect to adjacent domains
- Known gaps, fragility, and technical debt within this domain
- Maturity level and what is limiting progression

Target state components:
- What this domain needs to look like to support the client's priorities
- New capabilities required
- Components to modernize, retain, or decommission
- Key dependencies on other domains

## Step 2 — Mermaid Rendering

Render as a detailed diagram with:
- Current state components in one subgraph
- Target state components in an adjacent subgraph
- Internal connections within each state
- Cross-domain connections shown as external nodes
- Gap annotations where current and target differ significantly
- Status indicators on all nodes

Output raw Mermaid code block only.
```

---

### Claude Code Version — Domain Drill-Down

```
Generate a [DOMAIN NAME] domain drill-down diagram for [client-slug]
as a styled HTML file. This is for a conversation with [STAKEHOLDER TYPE]
— frame the detail level and emphasis accordingly.

Steps:
1. Read memory/clients/[client-slug]/client.yaml
2. Extract all signals, landscape entries, maturity rationale, and use cases
   relevant to the [DOMAIN NAME] domain.
3. Build a detailed picture of:
   - Current state: all components present, their connections, gaps and debt
   - Target state: what this domain needs to look like given stated priorities
   - Key dependencies on adjacent domains
4. Generate a self-contained HTML file with:
   - Split-panel layout: Current (left) and Target (right)
   - Detailed component boxes showing function, status, and key connections
   - Internal connection lines within each panel
   - Cross-domain dependency indicators at panel edges
   - [STAKEHOLDER-SPECIFIC emphasis]:
     - CDAO: highlight data flows, governance touchpoints, analytics outputs
     - CISO: highlight trust boundaries, control points, compliance coverage
     - CTO: highlight integration complexity, modernization sequencing
     - Default: balanced coverage across all components
   - Domain name and client name in header
   - No vendor or product names anywhere
5. Portfolio firewall check before writing.
6. Write to memory/clients/[client-slug]/diagrams/[domain-slug]-drill-down.html
7. Confirm and tell me how to open it.
```

---

## Rendering Reference

### Mermaid Setup

Mermaid renders natively in:
- **Obsidian** — install the Mermaid plugin or use the built-in renderer in newer versions. Paste the code block into a note and it renders inline.
- **GitHub** — paste directly into any markdown file or README. Renders in the GitHub UI automatically.
- **Notion** — use a Code block, set language to Mermaid. Renders inline.
- **VS Code** — install the Markdown Preview Mermaid Support extension.
- **Live preview** — paste into mermaid.live for instant rendering and PNG/SVG export.

**Exporting from Mermaid:**
- mermaid.live supports PNG and SVG export directly
- SVG is preferred for client presentations — scales without pixelation
- For PowerPoint or slide decks, export PNG at 2x resolution

### HTML File Usage

HTML diagram files generated by Claude Code:
- Open in any browser (double-click the file or drag into browser window)
- Print to PDF from the browser (File > Print > Save as PDF) for client sharing
- Embed in email as an attachment
- Screenshot for slide decks

**Consistent visual language:** The HTML templates are designed with matching visual language — same color palette, same layer structure, same typography — so current state, target state, and gap diagrams can be shown side by side in a client presentation without looking like three different tools produced them.

---

## Context Requirements

**Required for all diagram types:**
- Client architecture landscape (all six fields documented)
- At least 3 High importance signals
- Maturity scores with rationale

**Required for target state and gap diagrams:**
- Use case library (minimum: Identified status or higher)
- Vision statement (if available) or stated priorities

**Required for domain drill-downs:**
- Landscape entry for the specific domain being diagrammed
- Maturity score and rationale for that domain
- Stakeholder type (shapes emphasis)

---

## Quality Checks

Before sharing any diagram with a client, verify:

1. **No vendor or product names** — scan the diagram for any commercial references. Replace with capability-category language.
2. **Client-specific content** — does the diagram contain observations specific to this client, or could it be any company in the industry? Generic diagrams signal generic thinking.
3. **Signal traceability** — can you point to a specific signal or landscape entry that justifies each component shown? If not, the component may be an assumption.
4. **Stakeholder appropriateness** — is the level of detail right for the person seeing this? A CIO diagram should show strategic shape, not technical depth. A CTO diagram can go deeper.
5. **Gap accuracy** — in gap diagrams, are the gaps real and specific, or optimistic? The most credible gap diagrams acknowledge what is uncertain.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | May 2026 | Initial release — four diagram types, Mermaid and HTML rendering |

---

*Tech Seller OS · Open Source · CC BY-NC-SA 4.0 · info@roseiq.co*

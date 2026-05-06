# Contributing to Tech Seller OS

Thank you for contributing. This framework is open source and improves
through community practice. What works in the field should be in the library.

---

## The Contribution Standard

One rule governs all contributions:

**Contributions must preserve the core principle: every agent augments the practitioner's judgment, it does not replace it.**

This framework is built for technical sellers — solutions engineers,
presales architects, and technical sales executives who bring genuine
technical depth and strategic thinking to their client engagements.
It is not a shortcut tool. If a contribution reduces the human judgment
requirement, makes generic outputs easier to produce, or lowers the bar
for what constitutes a credible technical conversation, it will not be
accepted
regardless of how well-written it is.

---

## What We Welcome

### Prompt Improvements
Sharper agent calibration, better output formatting, improved edge case
handling, or stronger Devil's Advocate behavior. When submitting a prompt
improvement, include:
- What the current prompt does wrong or could do better
- What you changed and why
- An example of the improved output vs. the prior output

### Industry Context Files
Populated industry context files for specific verticals. These are among
the most valuable contributions because they require real industry knowledge.

**Needed industries (in priority order):**
- Healthcare / Life Sciences
- Manufacturing
- Retail and Consumer
- Energy and Utilities
- Public Sector
- Telecommunications

An industry context file is only useful if it is specific — generic
observations about digital transformation do not belong here. If you
work in or sell into an industry and can write from genuine knowledge,
your contribution will be significantly better than anything generated
from general training data.

### Skill Additions
New skill cards for repeatable workflows that belong in the library.
A good skill addition addresses a workflow that:
- Appears in many technical sellers' work, not just one specialty
- Involves a clear trigger, agent sequence, and output
- Could not be handled adequately by the ten existing skills

### Portfolio Dimension Variants
Alternative maturity dimension sets for sellers with different portfolio
focus areas — security-focused sellers, data platform sellers, developer
tooling sellers, etc. These should ship as commented examples in
`profile.yaml` rather than replacing the default set.

### Artifact Templates
New or improved artifact templates. Client-facing artifacts must pass
the portfolio firewall — no product names, no internal context.
Seller-only artifacts must have clear labeling that makes their
confidential nature impossible to miss.

### Bug Fixes and Corrections
Factual errors, broken references, inconsistent terminology across files,
or outdated guidance.

---

## What We Do Not Accept

- Contributions that reduce the operator-judgment requirement
- Generic "AI-generated" content submitted as industry knowledge
- Templates that can be meaningfully completed without genuine client knowledge
- Modifications to the core operating principles in CLAUDE.md that
  weaken the portfolio firewall or stakeholder map protections
- Contributions that add vendor or product name references anywhere
  in client-facing templates

---

## How to Contribute

### For small changes (typos, clarifications, small improvements)
Open a pull request directly with a clear description of what changed and why.

### For new files or significant changes
1. Open an issue first describing what you want to contribute and why
2. Wait for feedback before investing significant effort
3. When ready, submit a pull request with:
   - The new or changed files
   - A description of what it is, who it is for, and what problem it solves
   - An example of it in use (real or illustrative)

### Pull request format
```
## What this contributes
[One paragraph]

## Who it is for
[Which seller context or use case this addresses]

## Why it belongs in the library
[Why this is generalizable, not just personal]

## Example
[A concrete example of the contribution in use]

## Operator principle check
[Confirm: does this require genuine client knowledge or operator judgment
to use well? How?]
```

---

## File Naming Conventions

```
prompts/          XX-agent-name.md (continue numbering from 09)
stack/            layer-N-name/description.md
artifacts/        descriptive-name.md (kebab-case)
memory/           Follow existing structure
```

---

## Versioning

The framework uses semantic versioning:
- **Patch (1.0.x):** Bug fixes, clarifications, small improvements
- **Minor (1.x.0):** New artifacts, new skills, new industry files,
  prompt improvements that do not change agent behavior significantly
- **Major (x.0.0):** Changes to CLAUDE.md architecture, agent behavior
  changes, new layers in the stack

---

## Community Standards

This is a practitioner community. Respect that:

- Contributions should come from experience, not theory
- Disagreements about approach belong in issues, not pull requests
- If you have found something that does not work in practice, say so
  — that is as valuable as something that does work

---

## License

By contributing to Tech Seller OS, you agree that your contributions
will be licensed under CC BY-NC-SA 4.0, the same license as the project.

---

*Tech Seller OS · Open Source · CC BY-NC-SA 4.0 · info@roseiq.co*

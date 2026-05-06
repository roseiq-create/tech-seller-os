# Industry Context
# Tech Seller OS · Industry Layer · [INDUSTRY NAME]
# Industry slug: [industry-slug]
# Last updated: [DATE]
#
# Shared industry intelligence that applies across all clients in
# this sector. Not duplicated per client — referenced from client
# records by industry_slug.
#
# This file ships with example structure showing what belongs here.
# The Researcher populates and updates content from ingested sources.
# Run `ingest [url]` with an industry-relevant source to update.
#
# The seller reviews and confirms all updates before they are written —
# the same suggestion-first protocol as client signal ingestion.

industry: "[Industry Name]"
industry_slug: "[industry-slug]"
last_updated: "[DATE]"

# ─────────────────────────────────────────────────────────
# CURRENT SIGNALS
# ─────────────────────────────────────────────────────────
# Active regulatory, competitive, and macro signals affecting
# technology decisions in this industry right now.
# Dated and sourced. Archived when no longer current.

signals:

  regulatory:
    - signal: "[Regulatory development affecting technology decisions]"
      source: "[Regulatory body or document]"
      source_url: "[URL if available]"
      date: "[DATE]"
      tech_impact: "[How this affects the client's technology architecture
                     or investment priorities]"
      urgency: "[Immediate / Near-term / Horizon]"

  competitive:
    - signal: "[Competitive movement — what peers are doing technically]"
      source: "[Source]"
      date: "[DATE]"
      tech_impact: "[Technical implication for clients in this industry]"

  macro:
    - signal: "[Macro trend affecting technology investment in this industry]"
      source: "[Source]"
      date: "[DATE]"
      tech_impact: "[How this shapes technology priorities]"

# ─────────────────────────────────────────────────────────
# MATURITY BENCHMARKS
# ─────────────────────────────────────────────────────────
# Typical maturity patterns for enterprises in this industry.
# Used by the Architect to contextualize individual client scores
# against industry norms.

maturity_benchmarks:

  cloud_and_infrastructure:
    typical_range: "[e.g. 2-3 for mid-market, 3-4 for large enterprise]"
    lagging_indicator: "[What a below-average score looks like in this industry]"
    leading_indicator: "[What an above-average score looks like]"
    industry_specific_constraints: >
      [Factors specific to this industry that affect cloud adoption —
      regulatory, security, operational, or organizational]

  data_and_analytics:
    typical_range: ""
    lagging_indicator: ""
    leading_indicator: ""
    industry_specific_constraints: ""

  ai_and_automation:
    typical_range: ""
    lagging_indicator: ""
    leading_indicator: ""
    industry_specific_constraints: >
      [Industry-specific AI governance or regulatory requirements
      that establish minimum acceptable practices regardless of
      business priority]

  security_and_resilience:
    typical_range: ""
    lagging_indicator: ""
    leading_indicator: ""
    industry_specific_constraints: >
      [Compliance frameworks, regulatory minimums, or industry
      standards that set the floor for security maturity in this sector]

  developer_experience:
    typical_range: ""
    lagging_indicator: ""
    leading_indicator: ""
    industry_specific_constraints: ""

  application_modernization:
    typical_range: ""
    lagging_indicator: ""
    leading_indicator: ""
    industry_specific_constraints: ""

# ─────────────────────────────────────────────────────────
# COMMON ARCHITECTURES
# ─────────────────────────────────────────────────────────
# Reference architecture patterns common in this industry.
# Used by the Architect when generating target state recommendations.

common_architectures:

  - pattern: "[Architecture pattern name]"
    description: >
      [What this architecture looks like and why it is common
      in this industry]
    typical_use_case: "[When enterprises in this industry adopt this pattern]"
    key_components: "[The technical building blocks — no vendor names]"
    maturity_requirement: "[What maturity level is typically needed to execute this]"

# ─────────────────────────────────────────────────────────
# COMMON USE CASES
# ─────────────────────────────────────────────────────────
# Technology use cases that commonly appear across enterprises
# in this industry. Seed material for the Architect's use case
# generation — adapted to each client's specific context.

common_use_cases:

  - title: "[Use case title]"
    domain: "[domain]"
    description: "[What this use case delivers and why it matters in this industry]"
    typical_trigger: "[What signal or situation typically drives this use case]"
    typical_maturity_requirement: "[Where a client needs to be to execute this]"
    industry_specific_considerations: "[What makes this use case different in this industry]"

# ─────────────────────────────────────────────────────────
# SOURCE REGISTRY
# ─────────────────────────────────────────────────────────
# URLs and documents the Researcher ingests to keep this
# industry file current. Run `ingest [url]` to refresh.

sources:
  - url: "[Industry analyst report URL]"
    type: "[analyst_report / regulatory_doc / industry_association /
            news_source / competitive_intelligence]"
    refresh_frequency: "[quarterly / monthly / as-needed]"
    last_ingested: "[DATE]"
    description: "[What this source provides]"

  - url: "[Regulatory body URL]"
    type: "regulatory_doc"
    refresh_frequency: "as-needed"
    last_ingested: "[DATE]"
    description: "[What regulatory area this covers]"

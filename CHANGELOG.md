# Changelog

All notable changes to the business-idea-discovery skill are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] — 2026-08-02

### Initial release

**What this is:**
- Six-stage idea discovery workflow: intake → divergent scan → shortlist → deep-dive → score → audit
- Dual-mode scanning: pain-first (default) and frontier/research-driven (opt-in)
- Evidence-tier system (T1–T4) applied to every claim
- Free-source playbook for complaints, job signals, research papers, market data
- Weighted scoring rubric including founder-fit
- Kill-criteria + validation experiments per idea
- Ready-to-paste independent auditor package for fresh-context pressure-testing

**Features:**
- Interactive intake (if using Claude Code or an environment with tappable input) or manual elicitation of constraints (capital, skills, geography, time-to-revenue)
- Divergent scan generates 10–15 raw opportunities with pain evidence
- Convergent shortlist with why-now test and anti-generic guardrail
- Per-idea deep-dive with revenue math done in code (assumptions visible, arithmetic checkable)
- Self-audit before delivery (catches mechanical rule violations)
- Sources mapped to accessibility (fetchable, fallback ladder, blocked)
- Research budget discipline (~4–6 fetches per idea, ~5–8 searches for whole scan)

**Known limitations:**
- Free-source accessibility varies; skill discloses when fetches fail and substitutes with fallback sources
- Frontier mode (SBIR/DARPA/arXiv) is US-centric
- Commoditization check for software relies on detecting pre-publication research

---

## Roadmap (future)

### [1.1] — Planned
- [ ] Additional frontier sources for non-US regions (EU Horizon grants, Innovate UK, etc.)
- [ ] Expanded test-case corpus in `evals/` to document skill performance by domain
- [ ] Auditor prompt refinements based on reported confabulation patterns
- [ ] Optional integrations with public company filings (SEC Edgar) for competitive landscape enrichment

### [1.2] — Considered
- [ ] Kill-criteria library: curated templates for different business model types
- [ ] Risk scoring rubric complementary to opportunity scoring
- [ ] Waterfall revenue model generator (multi-year projections from year-1 assumptions)

---

## Version history

### How to report

- **Confabulation caught:** open an issue with `type: confabulation` label
- **Source accessibility changed:** open an issue with `type: source-outdated` label
- **Feature request:** open an issue with `type: enhancement` label
- **Contributing improvements:** submit a PR (see CONTRIBUTING.md)

### How versions increment

- **Patch (1.0.1)**: bug fixes, source updates, documentation fixes
- **Minor (1.1.0)**: new sources, new optional stages, auditor improvements
- **Major (2.0.0)**: structural changes to the six-stage workflow or evidence-tier system

---

Last updated: August 2, 2026

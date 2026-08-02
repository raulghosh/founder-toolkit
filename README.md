# business-idea-discovery

Research-driven business idea discovery and validation. Finds **what you should build**, grounded in evidence of real pain — not what's clever to build, and not what talk-yourself-into-it vibes.

## The problem this solves

Most idea generation is vibes-based: founders brainstorm, patterns match on training data, market sizes get invented, and confidence masquerades as research. This skill enforces evidence discipline at every step.

Every market number carries a source or an "estimate" label. Every claimed competitive gap is tested against why incumbents haven't filled it. Every pain assertion is grounded in actual user complaints, not pattern-matching. And every idea survives a fresh-context independent audit before you bet on it.

The result: fewer hallucinated TAMs, fewer "AI wrapper for X" ideas that look better on a slide than they work in reality, and actual falsifiable hypotheses instead of conviction.

## What it does

Six stages (run all, or any single stage):

1. **Intake** — capture your constraints (capital, skills, time-to-revenue, geography) so it can score what you *should* build, not just what exists
2. **Scan** — divergent: 10–15 raw opportunities sourced from real pain signals (complaints, reviews, job postings, research papers)
3. **Shortlist** — convergent: cut to 3–5 ideas using why-now, anti-generic, and pain-quality tests
4. **Deep-dive** — per-idea market research, competitive gap analysis, revenue mechanics (bottom-up, in code), kill-criteria
5. **Score & rank** — weighted rubric (pain intensity, willingness-to-pay evidence, market size, wedge defensibility, founder-fit, etc.) with adjustable weights
6. **Audit & handoff** — self-audit + ready-to-paste independent auditor package for fresh-context pressure-testing

**Dual-mode scanning:**
- **Pain-first** (default) — hunt real complaints via Reddit threads, 1–3 star reviews, hiring signals, workarounds people already pay for
- **Frontier** (opt-in) — capability-first via arXiv inflections, SBIR awards, DARPA programs, university tech-transfer listings; then *invert* to find the pain

## Installation

### Claude.ai or Claude Code (web)
1. Download the latest `.skill` file from [Releases](https://github.com/yourusername/business-idea-discovery/releases)
2. Open Claude.ai or Claude Code
3. You'll see a **Save skill** button on the skill file card — click it

### Claude Code (local)
1. Download the `.skill` file
2. Place it in `~/.claude/skills/`
3. Restart Claude Code

### Using the skill

Trigger phrases (the skill watches for these):
- "Find me side-business ideas in [domain]"
- "Pressure-test this idea: [paste]"
- "Deep-dive this opportunity"
- "What deep-tech ideas are emerging from [field]"
- "Scan trends in [industry]"
- "Score these ideas against each other"

Or just ask it to run a specific stage: "Just run the shortlist stage on these 10 opportunities."

## Example: pet-care business ideas, $10k capital, Atlanta

**Input:**
```
Find side-business ideas in pet care. I have $10k to start, I'm in Atlanta, 
and I want first revenue within 3 months. I have network in local vet clinics 
and experience with insurance data systems. I work solo.
```

**Output (sketch):**
- **Intake stage** records your constraints (quick, interactive)
- **Scan stage** generates 12 raw opportunities: pet insurance cost appeals, vet clinic operational efficiency SaaS, second-opinion pet diagnostic marketplace, etc. Each with a pain signal and source tier.
- **Shortlist stage** cuts to 3–5 based on why-now test (does the opportunity rely on recent shifts or does it just exist?) and your constraints (does it fit solo + 3-month window?). Shows what got cut and why.
- **Deep-dive stage** for each shortlisted idea: searches for actual complaints from pet owners, veterinarians, insurance companies; names competitors; models year-1 revenue bottom-up; flags commoditization risk.
- **Score & rank** with your intake data applied to founder-fit scoring.
- **Audit** emits a verbatim auditor prompt you can paste into a fresh conversation to pressure-test the evidence.

[Full example output would live in `examples/` directory]

## Evidence tiers (transparency label)

Every claim is labeled:
- **T1 — Primary/verbatim**: actual user complaint (fetched full thread), incumbent's own posting, government data
- **T2 — First-party aggregate**: platform-published research (Indeed Hiring Lab, LinkedIn Economic Graph)
- **T3 — Secondary**: journalist/analyst summaries, search snippets confirming a pattern
- **T4 — Model inference**: educated guesses, labeled "unverified estimate"

A why-now or market size resting entirely on T3/T4 is noted as a weakness, not hidden.

## How it finds evidence

- **Complaints & reviews**: fetches full threads from niche forums, Reddit (when accessible), Trustpilot; falls back to search snippets + secondary coverage with evidence tier downgrade
- **Job/hiring signals**: company career pages (often overlooked but almost never bot-blocked), HN "who is hiring" threads, BLS/Eurostat labor data, Indeed Hiring Lab reports
- **Research & frontier**: arXiv/bioRxiv/SSRN, SBIR/STTR awards, DARPA program pages, NSF award abstracts, university tech-transfer listings, Google Patents
- **Market sizing**: free public data (Census, industry associations, public filings) with bottom-up math you can inspect and modify
- **No login walls**: never requests your credentials or attempts authenticated access

## Research discipline rules

- Searches locate; fetches evidence. Claims built only on snippets are T3 at best.
- If a fetch is blocked, the skill tries the fallback ladder and discloses the substitution. It never silently fills gaps with training-data knowledge.
- Every market number has a source date (prefer <12–18 months old for why-nows, older is fine for durable facts).
- Research budget per idea: ~4–6 fetches. If more is needed, the skill pauses and checks in rather than silently ballooning.

## Contributing

Issues and PRs welcome. The most valuable contributions:

- **Catching confabulation**: ran the skill, found a claim it made that sounded right but was actually hallucinated or based on weak evidence? Open an issue with the output and what you verified — this trains the next iteration to tighten.
- **Source improvements**: found a better way to reach job-trend data, or a frontier source it missed? Submit a PR to `references/sources.md`.
- **Test cases**: ran the skill on your own domain (real estate, healthcare, logistics) and have before/after feedback? Drop it in `evals/` so we can see what works and what needs tuning.
- **Auditor improvements**: suggestions for the independent auditor prompt? Opens new questions it should ask?

See [CONTRIBUTING.md](CONTRIBUTING.md) for workflow.

## Known limitations

- **Free-source accessibility changes.** LinkedIn login is walled; Indeed is bot-protected. The skill uses free fallback sources and discloses when fetches fail. No login credentials required or accepted.
- **Commoditization check (software ideas)** relies on detecting recent research progress. If a capability is pre-publication, the skill may miss it.
- **Frontier mode (SBIR/DARPA)** is US-centric. Non-US equivalents (EU Horizon grants, etc.) could be added.

## License

MIT. Use, modify, distribute freely. If you improve it, we'd love to know.

## Questions?

Open an issue or start a discussion. Feedback on evidence quality (either "this is solid" or "this is confabulated") is especially valuable.

---

**Last updated:** August 2026  
**Current version:** 1.0.0  
**Skill format:** Claude.ai / Claude Code `.skill` (compatible with both web and local installations)

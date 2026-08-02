# Contributing to business-idea-discovery

Thank you for wanting to improve this skill. The core mission is **evidence discipline** — every contribution should tighten that, not loosen it.

## Before you start

Read `SKILL.md` to understand the six stages and the evidence-tier system (T1–T4). Understand that T4 (model inference) is allowed but must be labeled. Confabulation is the enemy.

## Types of contributions

### 1. Report confabulation / false signals

**The most valuable contribution.** If you ran the skill and found that it:
- Cited a source that didn't say what the skill claimed
- Made a market-size claim with no basis
- Asserted a competitive gap that incumbents actually address
- Suggested a pain signal that isn't real

Open an issue with:
- The exact claim the skill made
- What you verified (how you checked it, what the truth is)
- The evidence tier the claim carried
- Your best guess at why the model confabulated (pattern-matched on training data? snippet was misleading? etc.)

This teaches the skill what to be more suspicious of.

### 2. Source improvements

The playbook in `references/sources.md` is a best-effort free-access resource guide. It will become outdated as sites change bot policies.

- **Add a source**: found a better way to reach hiring data, complaints, research papers? Submit a PR to `sources.md` with:
  - The source name and URL
  - Accessibility (fetchable / fallback required / blocked)
  - Evidence tier it typically carries (T1–T3)
  - An example of what it's good for
- **Fix a source**: tried one and it's now blocked, or fetches inconsistently? Open an issue and we'll update the fallback ladder.

### 3. Audit improvements

The **auditor prompt** in `references/auditor-prompt.md` is the second layer of evidence-checking. Suggestions:
- New questions it should ask
- Claim classifications it's missing (e.g., "what about internal contradiction within an idea card?")
- Scoring guidance that's underspecified

Submit a PR or open an issue with the suggested improvement and rationale.

### 4. Test cases & benchmarking

If you've run the skill on a real domain and have feedback:

1. Create a directory under `evals/` named after your domain: `evals/healthcare/`, `evals/logistics/`, etc.
2. Save:
   - `prompt.txt` — the exact input you gave the skill
   - `output.md` — the skill's output (idea cards + audit)
   - `feedback.md` — what worked, what confabulated, what was missing
3. Optionally: `verified.md` — evidence you independently verified (or debunked) from the output
4. Submit a PR.

This builds a corpus of what the skill does well and where it struggles.

### 5. SKILL.md refinements

The six-stage workflow, the rubric, or the output contract can always be tighter. Before submitting:

- **Test it.** If you're changing how a stage works, run an idea through both the old and new version and compare.
- **Explain the why.** Don't just say "change T1 definition from X to Y." Say what problem the change solves and what behavior will shift.
- **Check for drift.** If you tighten one rule, does another one become inconsistent? See the independent auditor feedback above — an agent checking for internal coherence will catch this.

### 6. Documentation

Typos, unclear instructions, missing examples — PRs welcome. The README, SKILL.md, and sources.md are all fair game.

## Workflow

1. **Fork the repo**
2. **Create a branch** for your change: `git checkout -b add-reddit-source` or `report-market-size-confabulation`
3. **Make your change** (edit files in `business-idea-discovery/` or `references/`)
4. **Test if applicable** (if you're changing SKILL.md, run the skill with your changes and verify it still works)
5. **Commit with a clear message**: "Add Glassdoor career page fallback to sources" or "Fix: auditor prompt missing consistency check"
6. **Submit a PR** with a description of what you changed and why

No formal PR template required, but please include:
- What the change fixes or improves
- Whether you've tested it (if applicable)
- Any tradeoffs or risks

## What won't be merged

- **Bloat without evidence discipline.** "Let's add machine learning to predict idea success." → No, that's the opposite of what this is.
- **Genericness creep.** "Make it work for any research task, not just business ideas." → Out of scope; fork it if you want that.
- **Credential handling.** Any suggestion to capture user passwords, use authenticated access without disclosure, or sidestep the evidence-tier system.
- **Training-data substitution.** "The model should just know this from training." → That's the confabulation we're fighting.

## Code of conduct

Keep it civil. This is about rigor, not ego. If you disagree with feedback, explain your reasoning; we're all trying to build something that doesn't hallucinate.

## Questions?

Open an issue labeled `question` or start a discussion. We're here to help.

---

**Thank you for helping tighten evidence discipline.**

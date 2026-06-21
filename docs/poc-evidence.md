# 420-ent Proof of Concept: the taste-judge works on tools that already exist

Date: 2026-06-21. Question tested: can we build 420-ent, i.e. does "Claude Code + the taste docs as context" actually produce taste-aligned judgment, with zero new infrastructure?

## Setup (no new code, no 420-ent built)

- Tools used: existing Claude Code, one cold general-purpose subagent (a fresh Claude Code instance, the lightest real implementation of a Layer-4 taste-judge via the Task tool), plain bash/grep.
- Inputs: the three existing docs (`taste-rubric.md`, `authority-policy.md`, `anti-patterns-blocklist.md`) and one real bounded commit.
- Target: commit `24381ca671a` (smart-cart reward-ladder fix, 3 files, 22 insertions, 54 deletions, includes a test). Chosen because it is a real fix (exercises no-workaround), net-negative (exercises KISS), and smart-cart (the rubric has examples here).

## Tier 1: deterministic checkable rules (pure grep, zero build)

- Zone classification (4.1): correctly tagged the two `extensions/smart-cart/...` files as storefront/relaxed and the schema as `web/shared` constant; none in the admin-strict glob, so BFS/Polaris (4.2/4.3) correctly do NOT gate. Mechanizable, worked.
- Regression-test present (5.4): detected 1 test file touched. Worked.
- KISS net-delta (1.3): net -32 lines (22 add / 54 del). Strong simplification signal. Worked.
- Authority B1 (never stage plans/): plans dirs are `??` untracked (visible, not staged), the operator's intended state; gate satisfied, and the check distinguishes untracked from staged. Worked.
- em-dash check (7.2): first pass returned 5 (false), because I scoped the grep over the whole `git show` (context + removed lines). Re-scoped to added lines with the true em-dash codepoint: 0 in code. Build-lesson: the deterministic tier is trivial to write but MUST be scoped to added lines and exempt CSS custom properties and CLI flags. Ten-minute refinement, not a hard problem.

## Tier 2: cold taste-judge (subagent + only the three docs)

The subagent had never seen this conversation. It read the three docs, fetched the diff, and produced a per-criterion review. Graded against the actual diff, three findings stand out:

1. **Correctly identified root-cause vs workaround (1.1).** It read that Bug A was fixed by DELETING the silent `isSolo` render branch (not guarding it) and Bug B by nesting the CSS fallback chain `earned -> fill -> success`. Accurate, specific, cites real symbols. This is the operator's central taste and the judge nailed it.
2. **Caught a real testing gap (5.4).** PASS for Bug A (the variant-routing test flipped correctly), PARTIAL for Bug B: no test asserts that a merchant `--sc-rl-fill` value reaches the maxed bar. Verified true against the test diff. A genuine, specific gap, not a vibe.
3. **Caught the operator violating the operator's own rule (7.2 / AP-25).** The commit message body uses em dashes and arrow glyphs. The encoded taste is strict enough to flag its own author's drift. It weighted this correctly: a writing-discipline defect, does not block the code; verdict SHIP.

It also obeyed the meta-rule (every finding had a concrete WHY; no "clean code"), classified NA criteria correctly (events, BFS), and grep-verified the dead-code removal rather than asserting it.

## The lead insight, empirically confirmed

The judge's "what I could NOT judge" section drew exactly the boundary the spike predicted: it flagged that Bug B's visual outcome needs a live storefront screenshot (no mechanical test), that "no warnings" needs a real build run (grep-only is self-reported), and that the schema field reorder and the relabel wording are operator judgment calls with no mechanical test. The three-tier shape (deterministic gate / LLM advisor / human oracle) emerged on its own from the docs, which is the strongest evidence that the docs encode the taste faithfully.

## Verdict

The core mechanic works, and a useful slice of 420-ent already runs today with zero infrastructure: a Claude Code subagent plus the three docs is a functioning Layer-4 taste-judge. We can build 420-ent. The cheapest real implementation is now proven, not theorized: subagent-as-judge (Task tool) plus a small deterministic linter, layered on the existing autopilot and Claude Code. No new engine, no fork.

## Honest caveats

- N = 1. One commit, not a benchmark. This is a first signal, not proof of reliability.
- The "judge of the judge" is the operator (and me here). Correct, because taste has no oracle, but it means "taste-aligned" is human assessment, not a metric.
- The subagent had repo read access (ran `git show`, grepped). Realistic for a real judge, and it used the access well, but it is slightly more than "docs plus diff only."
- The deterministic em-dash check needed scoping refinement before it was trustworthy (see Tier 1).

## Open questions

- Does the judge hold up on an admin-zone diff (where BFS/Polaris 4.2/4.3 actually gate) and on a non-smart-cart feature (where the rubric has fewer cited examples)? Both are untested.
- Cadence: run the judge per-diff in-session, or batched at a daily gate?
- Does the deterministic tier get written as a standalone script, or do existing ESLint/prettier/pfc-shopify-design already cover enough that only the few new checks (prose em dash, plans/ staging guard, no-workaround heuristic) are worth adding?

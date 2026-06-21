# P1: The proof loop (PROVE, the whole bet)

One real task, driven and judged from outside, single thread, end to end. This stage decides whether 420-ent is viable. Design: `docs/architecture.md` §3, §7, §8, §14. Roadmap: `plans/roadmap.md`.

## Lock these decisions before any code (operator)

- [ ] P1 target repo: a THROWAWAY repo (recommended, safer for a brittle first run) vs ss-pagefly (richest taste examples but the real product).
- [ ] The single task: one hand-picked real bug or small task with a clear correct outcome (not a vague feature).
- [ ] Where escalations surface for P1: terminal prompt is fine; messaging channel is P6.

## Exit goal

The brain (a `claude` CLI seat with the encoded-you) opens one worker via Codeman on the chosen task, listens, steers it when it drifts, escalates what matters, ends at open-PR-not-merge, and writes one episodic entry. Then a recorded GO/NO-GO.

## Work

### p1a: Brain bootstrap
- The brain is a `claude` CLI seat loaded with the encoded-you as its context: goal + `docs/taste-rubric.md` + `docs/authority-policy.md` + `docs/anti-patterns-blocklist.md`. For P1 this can be the brain seat's own CLAUDE.md or an injected system context.
- A driver (src/brain) feeds the brain the task and reads its decisions. Implement Brain.intake and Brain.understand: the brain uses its own tools (shell, git-read) to scout the target repo and frame the real problem (root-cause first) before briefing the worker.

### p1b: Listen + steer (THE mechanic under test)
- Brain.brief: write a scoped, taste-aware prompt; open a worker via CodemanClient.
- Brain.steer loop: stream the worker's output; run TasteJudge.tier2 (advisor, the cold-seat judge from the POC) on the worker's plan and on diffs; when it drifts (workaround, hallucinated Shopify field, scope creep, em dash, non-Polaris in admin), type a correction back via sendInput.
- Keep tier1 deterministic checks minimal for P1 (em-dash on added lines, plans/ not staged, net-delta); the POC showed these need scoping to added lines.

### p1c: Gate + escalate
- On a worker permission prompt, AuthorityGate.classify: ALLOW to answer automatically; ESCALATE (destructive or ambiguous) to print to the operator and wait; DENY to refuse.
- End at open-PR-not-merge (manual for P1; automation is P3). Never merge, deploy, or force-push.

### p1d: Reflect
- Write one EpisodicEntry to soul/episodic/ typed per architecture §14 (what happened, where it drifted, which category, the operator's reactions). No promotion yet; that is P2.

## Implementation steps

1. Lock the three decisions above.
2. p1a brain bootstrap and Brain.understand on the target repo.
3. p1b the steer loop wired to TasteJudge.tier2 and CodemanClient.
4. p1c the gate and escalation path.
5. p1d write the episodic entry.
6. Run on the chosen task end to end; iterate.

## Success criteria

- [ ] The task goes worker-drafted to operator-reviewed without the operator typing into the worker directly.
- [ ] The brain caught at least one real drift and corrected it from outside.
- [ ] Destructive or ambiguous calls escalated, not auto-done.
- [ ] One episodic entry written, correctly typed.

## Verify gate and GO / NO-GO

Record a decision: is terminal-steering reliable enough, and does catching drift justify the doubled cost and latency? If NO, stop and rethink the control model before P2. If YES, proceed to P2 (the soul).

## Risks

- Terminal-text steering is brittle; Codeman is pre-1.0. This stage exists to surface that honestly.
- A second LLM watching the first can false-steer correct work. Track false-steer incidents in the episodic entry.
- Cost and latency roughly double. Note the token spend for the run.

## Out of scope

No memory promotion (P2), no authority hardening boundary (P3), no routing or visual loop (P4), no scheduling (P5), no parallel threads (P6).

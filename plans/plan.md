# 420-ent Implementation Roadmap

Multi-stage build. Each phase is its own reviewed plan, ships value, is reversible, and ends at an operator gate. Build the proven slice first, earn the rest with evidence. Canonical design: `docs/architecture.md`.

Principle: smallest autonomy that delivers. Do not build the full platform on faith. Phase 1 proves whether terminal-steering and a second-LLM watcher actually work before anything scales.

## Prerequisites (operator, before P1 code)
- [ ] Self-host Codeman (pin or fork a known-good commit).
- [ ] Log the `claude` CLI into the subscription (the brain seat).
- [ ] Confirm the metered API key for the cheap watcher and vision models.

## Phases

| Phase | Goal | Verify gate | Status |
|---|---|---|---|
| P1 | Brain (subscription CLI seat + encoded-you) opens ONE worker via Codeman on ONE real task, listens, steers, escalates, reflects one episodic entry. Single thread. | A real bug goes worker-drafted to operator-reviewed; brain caught at least one drift; one episodic entry written. Decision: is terminal-steering reliable enough to continue? | not started |
| P2 | The soul. Episodic log schema, capture of operator reactions, lesson drafts tied to outcome signals, batch-promotion review. | A lesson is captured from real work and promoted only on operator approval; taste docs grow by one reviewed entry. | not started |
| P3 | Authority hardening. One-time worker safety boundary (no merge/deploy/force-push) + escalation gate, open-PR-not-merge end to end. | Worker provably cannot merge/deploy/force-push; destructive calls escalate; PR opened not merged. | not started |
| P4 | Model routing (cheap watcher + vision key) and the visual loop (Playwright + VLM + design rubric). The hardest. | Visual check runs on a real UI diff and flags or clears it; false-overlap handled on Smart Cart badges. | not started |
| P5 | Always-on. Thin runner cron, day-ledger, end-of-day digest, morning briefing, reminders. Read-only per the security rule. | A scheduled run produces a digest without write authority; morning brief carries open items. | not started |
| P6 | Scale out. Parallel threads (2 to 3), messaging channel, multi-harness (Codex). | Two tasks run in parallel in separate worktrees without collision; approve from the channel. | not started |

## Open config decisions (lock before the relevant phase)
- Safety boundary on workers (block merge/deploy/force-push at provisioning): recommend IN. [P3]
- Subscription re-auth: thin runner detects re-login and pauses, not spins. [P1/P5]
- Promotion cadence for taste lessons: batch nightly vs per session. [P2]
- First task to prove the loop on: recommend one real bug end to end. [P1]
- Bug/task feed source (Jira / doc / Crisp). [P1 front of loop]

## Honest risks (carried from architecture.md)
- Terminal-text steering is brittle; Codeman is pre-1.0. P1 exists to test exactly this.
- A second LLM watching the first raises the floor, does not guarantee correctness; it can false-steer.
- Cost and latency roughly double (brain loop + worker loop); P1 must show steering pays for itself.
- Subscription automation is gray-ToS and rate-limited for one human; verify current terms.

## Open questions
- Whether P1 should target ss-pagefly (richest taste examples) or a throwaway repo first (safer for a brittle first run).
- Whether the monitor UI is purely Codeman's dashboard for P1, with a custom thread view deferred to P6.

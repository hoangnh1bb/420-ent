# 420-ent Build Roadmap

How we build 420-ent, stage by stage. Each stage is a milestone that ships something usable, ends at an operator gate, and contains one or more plans (the actual work units). Canonical design: `docs/architecture.md`. Status index: `plan.md`.

## How to read this

- A STAGE is a milestone (P0..P6). A PLAN is a work unit inside a stage (for example p1a, p1b). Big stages have several plans; small ones have one.
- We write the DETAILED plan for a stage just before we start that stage, not all upfront. Reason: Phase 1 will teach us whether the core mechanic (steering a CLI from outside) even works; later stages get reshaped by that result. Writing all six stages in full now would be spec-bloat (AP-6) and would lock decisions we cannot yet make.
- Every stage: spec-driven (a reviewed plan before code), per-stage verify gate, reversible, ends at an operator gate.
- Two stage types: PROVE (spike to de-risk the unknown, throwaway-friendly) and BUILD/SCALE (productionize what proved out). P1 and the visual part of P4 are PROVE. The rest is BUILD/SCALE.

## Sequence and dependencies

```
P0 Foundation ──> P1 Proof loop ──(GO / NO-GO)──> P2 Soul ──> P3 Authority ──> P4 Routing+Visual ──> P5 Always-on ──> P6 Scale-out
   scaffold +        single-thread,                memory +     hardening +      cheap router +        cron + daily      parallel +
   Codeman smoke     one real task,                learning     safety boundary  visual loop           ops + security    channel + multi-CLI
   test              end to end                    loop
```

The hard gate is after P1. If steering from outside is too brittle or does not pay for its cost, we stop and rethink before building P2 onward. Everything after P1 assumes P1 proved the mechanic.

---

## P0: Foundation
Purpose: stand up the project and prove the control channel works before building any intelligence on it.

Plans:
- p0a TS scaffold: package.json, tsconfig, eslint/prettier, the directory contracts, and TYPED INTERFACE STUBS only (no logic): CodemanClient, MemoryStore with recall(query), Brain, Worker, TasteJudge, AuthorityGate, ModelRouter. Interfaces first so every later stage codes against a stable contract.
- p0b Operator prerequisites (your action items): self-host Codeman (pin/fork), log the claude CLI into the subscription, confirm the metered key for cheap and vision models.
- p0c Codeman smoke test: a ~30-line script that opens a worker session via Codeman REST, sends a trivial command, reads the SSE stream back, and restarts it. Proves the channel end to end with zero intelligence.

Build output: a compiling TS skeleton + a passing channel smoke test.
Verify gate: smoke test opens, drives, and reads a real CLI session through Codeman.
Exit: the channel is real; interfaces are frozen for P1.
Risk: Codeman pre-1.0 API drift. Mitigation: pin a commit, wrap it behind CodemanClient so churn is one file.
Size: ~1 to 2 days (p0a, p0c are agent work; p0b is yours).

## P1: The proof loop (PROVE, the whole bet)
Purpose: one real task, worker driven and judged from outside, end to end, single thread. This stage decides whether 420-ent is viable.

Plans:
- p1a Brain bootstrap: the brain is a claude CLI seat loaded with the encoded-you (taste-rubric + authority-policy + anti-patterns + goal). A small driver feeds it a task and reads its decisions.
- p1b Listen + steer: brain streams the worker's output via Codeman, compares direction against goal and taste, and types corrections back when the worker drifts (workaround, hallucinated Shopify field, scope creep). This is THE mechanic under test.
- p1c Gate + escalate: brain answers trivial permission prompts as you would, escalates destructive or ambiguous to you, ends at open-PR-not-merge (manual for now).
- p1d Reflect: write one episodic log entry (what happened, where it drifted, your reactions).

Build output: brain drives one worker on one bug, you review the PR.
Verify gate: a real bug goes worker-drafted to operator-reviewed; the brain caught at least one drift; one episodic entry exists.
Exit (GO/NO-GO): is terminal-steering reliable enough, and does catching drift justify the doubled cost and latency? If no, stop and rethink the control model.
Risk: terminal-text steering is brittle; a second LLM can false-steer correct work. This stage exists precisely to surface that.
Size: unknown until run; budget 3 to 5 days, plan for iteration.
Open: target ss-pagefly (richest taste) or a throwaway repo first (safer for a brittle first run); task feed source.

## P2: The soul (memory + learning loop)
Purpose: 420-ent starts compounding your taste from real work. This is the self-learning you want.

Plans:
- p2a Memory store + recall(): episodic / semantic / procedural / day-ledger schemas over git and files, behind the recall(query) interface frozen in P0.
- p2b Reaction capture: record your approve / edit / reject / override during a task into the episodic log as outcome signals.
- p2c Lesson drafting + promotion gate: recurring signals become lesson drafts tied to outcome signals; a batch-promotion review where you approve drafts into the taste docs. Two loops: verifiable lessons (test pass, PR approved, bug recurred) can self-promote; taste lessons promote ONLY on your batched approval.

Build output: a lesson captured from real work, promoted on your approval, taste docs grow by one reviewed entry.
Verify gate: nothing promotes to a durable rule without your sign-off; drift is prevented.
Exit: the learning loop runs on real tasks.
Risk: taste has no oracle; over-promotion causes drift. Mitigation: human-only taste gate, A-anchor refresh.
Size: 2 to 3 days.

## P3: Authority hardening
Purpose: make autonomous operation safe.

Plans:
- p3a Worker safety boundary: provision worker sessions that cannot merge, deploy, or force-push (set once at the worker boundary, not per-task hook diving).
- p3b Authority gate logic: map authority-policy.md ALLOW / ESCALATE / DENY onto what the brain lets the worker do and which permission prompts it answers vs escalates.
- p3c PR flow: open-PR-not-merge end to end, conventional commits, branch discipline, never stage plans/.

Build output: end-to-end bug to PR under authority, with hard safety.
Verify gate: worker provably cannot merge/deploy/force-push; destructive calls escalate; PR opened not merged.
Exit: 420-ent can run with reduced babysitting.
Size: 2 days.

## P4: Routing + visual loop (PROVE on the visual part, the hardest)
Purpose: route models for cost, and give 420-ent eyes.

Plans:
- p4a Model router: LiteLLM slot table (reason = subscription CLI, cheap watcher = flash, vision = Gemini/GPT via metered key). Hardcoded, no ML router.
- p4b Visual capture: full-page screenshots on UI/layout diffs via Playwright or chrome-devtools MCP.
- p4c VLM judge: Set-of-Mark + design-token rubric; advisory only, escalates to you; explicit false-overlap handling for Smart Cart's intentional overlapping badges.

Build output: a UI diff gets a visual verdict.
Verify gate: visual check runs on a real UI diff, flags or clears it, handles the badge false-overlap.
Exit: cost-routed and vision-capable, with the visual loop honestly scoped as advisory.
Risk: VLM ~78 to 83 percent accurate, 15 to 20 percent false-overlap. Mitigation: advisory not authority, per-component rubric exceptions.
Size: 3 to 4 days (the visual loop dominates).

## P5: Always-on / daily ops
Purpose: it works while you do not watch, and reports your day.

Plans:
- p5a Thin runner: cron + a small script (no LLM) that starts/resumes/wakes the brain, feeds the task queue, and detects subscription re-auth and pauses rather than spins.
- p5b Day-ledger + digest + briefing: append-only ledger, end-of-day wrap, morning brief, reminders.
- p5c Security enforcement: scheduled threads run read-only or content-scan runtime-loaded skills at load; secret handling; the Goose Pale Fire rule enforced.

Build output: a scheduled run produces a digest with no write authority; morning brief carries open items.
Verify gate: unattended run is read-only and safe; briefing is useful.
Exit: 420-ent is a persistent personal operator.
Risk: unattended + authority = the biggest attack surface. Mitigation: P5c is non-negotiable and ships with P5a.
Size: 1 to 2 days.

## P6: Scale out
Purpose: from one task to a managed fleet.

Plans:
- p6a Parallel threads: multiple workers, one per task, each in its own git worktree; concurrency cap 2 to 3 on 16GB; collision-free.
- p6b Monitor UI: Codeman dashboard plus a thread / status / escalation view.
- p6c Messaging channel: Telegram or Slack for approvals and briefings from your phone.
- p6d Multi-harness: Codex (and later OpenCode) workers beyond Claude Code.

Build output: two tasks run in parallel in separate worktrees without collision; you approve from the channel.
Verify gate: parallel runs do not collide; channel approval works.
Exit: the full platform vision.
Risk: parallel writers collide; 16GB caps real concurrency. Mitigation: worktree per worker, cap at 2 to 3.
Size: 3 to 5 days.

---

## Plan-writing protocol

Before each stage starts, we write that stage's detailed plan file(s) under `plans/`, named per the work unit (for example `plans/p1-proof-loop/plan.md` with p1a..p1d as sections, or separate files for big plans). Each plan file carries: context, requirements, the work items, related code files, implementation steps, a todo checklist, success criteria, the verify gate, and risks. You review and approve the plan before any code. We do not pre-write P2 to P6 in detail now; we write each just-in-time so P1's results can reshape them.

## Deliberately deferred (not in scope until earned)
- ML-based model routing (hardcode the table).
- Vector or DB memory (git and files until recall demonstrably fails; recall() interface keeps the swap cheap).
- A custom monitor UI beyond Codeman's dashboard (until P6).
- Any harness beyond Claude Code (until P6d).

## Open questions
- P1 target: ss-pagefly (richest taste examples) vs a throwaway repo (safer for a brittle first run).
- Bug/task feed source and shape (Jira / doc / Crisp).
- Whether p0a should also stub the visual and router interfaces, or defer those contracts to P4.
- Estimates assume agent-team velocity; the real bottleneck is your review bandwidth and the unproven PROVE stages, not agent throughput.

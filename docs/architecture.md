# 420-ent Architecture (canonical)

This is the single source of truth for what 420-ent is. If anything elsewhere (older notes, the agent-patterns spike, memory entries) contradicts this file, this file wins. Read this first.

IMPORTANT framing correction (2026-06-21): 420-ent is NOT a layer, skill, or hook inside Claude Code. It is NOT autopilot. Earlier drafts that described it as "Layer 4 inside the stack" or "a thin layer on top of autopilot" are WRONG and have been superseded by this file. Do not reintroduce that framing.

## 0. The one-sentence core

420-ent is you (Hoang) encoded as an external operator intelligence that sits OUTSIDE the harness, watches and debates the worker the way you do from the third-person seat, and drives Claude Code and Codex to go the correct way, because even the big models frequently go the wrong way.

## 1. Goal, vision, purpose, outcome

- Goal: not a coder, an operator. It holds your goal, your taste, your knowledge, your rules and principles, frames the real problem from the initial context, and operates the harness as an expert who knows the project and knows you. It works smart and efficient as you would.
- Vision and final outcome: a self-hosted personal agentic platform. You assign any task (build, research, test, analyze, remember, remind). 420-ent opens worker CLIs, supervises them from outside as a real person at the terminal, course-corrects when they drift, escalates only what matters, remembers your day, reminds you, and gets more like you over time without you re-teaching it. You watch and manage it through a simple web UI. Always on, persistent memory, self-improving.
- Purpose: catch the worker going the wrong way and steer it back, the way you do when you sit outside the chat. A bigger model alone does not fix wrong-way drift; a separate seat that holds your standards does.

## 2. Why external, not inside (the third-person seat)

A thing running inside Claude Code cannot step outside and judge Claude Code's work from a third perspective, cannot debate it, cannot catch its hallucinations from the outside, cannot self-learn or self-brainstorm independently. That is the worker grading its own homework. 420-ent is a different intelligence that manages the worker from outside. That external seat is the entire point. Evidence it works: the POC (`poc-evidence.md`) ran a cold subagent that had never seen the conversation; with only the three encoded-you docs it judged a real diff, caught a root-cause-vs-workaround call, found a real test gap, and flagged the operator's own em dashes. That cold, separate context is the outside seat in miniature.

## 3. The interaction model (how it acts)

420-ent acts ONLY as a person at the keyboard. It listens to the worker's terminal output, judges against your goal and taste, types prompts back, and answers the worker's own permission prompts. It does NOT dive into Claude Code, does NOT inject hooks, does NOT drive tools through an internal SDK. Everything it does to a worker is something a human operator could do at the terminal: read the screen, type, approve or deny a prompt, restart a stuck session.

## 4. Where the borrowed concepts fit

- Codeman (self-hosted): the terminal controller. How 420-ent opens, streams, prompts, and restarts the real CLIs (Claude Code, Codex) in tmux, as a real operator. Central, not optional. Verified: REST + SSE + WebSocket orchestrator API, multi-CLI.
- deer-flow: the shape. A lead that spawns parallel scoped threads, one per task, plus a self-hosted localhost dashboard to monitor status. Borrow the shape and the monitor, not the engine (deer-flow's workers are in-process LLM nodes, ours are real CLIs via Codeman).
- OpenClaw: the personal sandbox quality. Its own tools, its own memory soul, self-build and self-fix, always on.
- Hermes: persistent memory, self-improvement via skill-writing, multi-model routing, day-awareness.
- claude-squad: git-worktree per worker, the cheap isolation primitive for parallel work on the same repo.
- paperclip (paperclipai/paperclip, MIT, Node + React): the management and monitor layer reference. A dashboard "company OS" for a team of agents with org chart, goals, budgets, governance. Borrow its strongest patterns for P6: atomic task checkout plus budget enforcement (no double-work, no runaway spend), agents resume task context across heartbeats instead of restarting (better than Codeman's blunt clear-and-respawn), approval gates with revisioned config and rollback. Do NOT adopt wholesale: it is built for teams of many agents and founders-as-users; 420-ent is a single personal coding operator. Borrow the budget governance and the dashboard, not the company-of-20-agents framing. Star count (~38k first month) is UNVERIFIED (SEO-blog source).

Full pattern provenance: `agent-patterns/synthesis.md` and `agent-patterns/pattern-catalog.md`. No single system is 420-ent; it is an assembly, and the encoded-you is the part no system provides.

## 5. The stack

```
                         YOU (Hoang)
                          ^       |
            morning brief |       | assign tasks, answer escalations
            + digest      |       v   (simple localhost dashboard: threads, status, approvals)
   THIN RUNNER  (cron + small script, NO LLM)
     keeps the brain alive, feeds the task queue, fires daily ops
                          |
                          v  starts / resumes / wakes
   BRAIN = 420-ent = a Claude Code CLI seat, logged into your SUBSCRIPTION
     MIND : goal + taste-rubric + authority-policy + blocklist + project knowledge
     SOUL : memory = episodic + semantic + procedural + day-ledger; recall(query); git/files
     OWN TOOLS (its sandbox): shell, files, web, browser, git-read, the Codeman API
     SELF : writes / fixes / enhances its own skills
     ROUTER: reasoning = this CLI (subscription); cheap-watch + vision = Gemini/GPT via metered key
                          |
                          v  acts ONLY like a person at the terminal
                             (read worker output, type prompts, answer permission prompts;
                              all via the Codeman API)
   CODEMAN  (terminal controller, self-hosted): opens / streams / sends-input / restarts CLIs in tmux
                          |
        +-----------------+-----------------+
        v                 v                 v
   Claude Code        Claude Code       Codex CLI     <- workers (the hands)
   task A             task B            task C           each in its own git worktree
        the worker codes; the brain listens and steers from OUTSIDE
```

## 6. Auth and models (locked)

- Brain runs on the Claude subscription. This works because the brain is a `claude` CLI seat, not an SDK or API consumer; the CLI rides whatever it is logged into. The thin runner must detect occasional re-login and pause rather than spin. Known trade-off: automating a subscription is gray-ToS, personal use; accepted by the operator.
- Workers are CLI seats too (Claude Code on subscription, Codex on its own auth), driven by Codeman.
- Metered API key is used only for the cheap watcher model and the vision model, which the subscription cannot cover. Routing table is hardcoded (no ML router): reasoning to the subscription CLI, cheap and high-frequency work to a flash model, vision to Gemini or GPT.

## 7. The loop (per task, mirroring how you work)

```
1. INTAKE     you assign a task -> brain loads goal + encoded-you + recall(memory)
2. UNDERSTAND brain uses its OWN tools to scout the repo and frame the real problem first
3. BRIEF      brain writes a scoped, taste-aware prompt and opens a worker via Codeman
4. LISTEN     brain streams the worker's terminal output
5. STEER      brain compares direction against goal + taste + rules; on drift it TYPES a
              correction, as you would ("that is a workaround, fix the cause")
6. GATE       trivial -> proceed; merge / deploy / force-push / ambiguous -> ESCALATE to you
7. VERIFY     UI or E2E -> brain runs its own browser / VLM check, not the worker's self-report
8. REFLECT    brain logs events + your reactions; drafts lessons; you batch-approve into the soul
9. DAILY      day-ledger -> end-of-day digest -> morning briefing
```

Distributed HITL sits at three points (pre: the brief, in: the diff gate, post: the PR), not only the end. Your reactions at every point feed the soul.

## 8. Authority (how it gates without hook-diving)

420-ent acts as a person, so the gate is: it watches, it answers the worker's native permission prompts, and it escalates destructive or ambiguous calls to you and never issues them itself. Ceiling: may edit, run tests, commit to a branch, push a branch, open a PR; must not merge to development or master, force-push, or deploy. Defense-in-depth: a one-time boundary set when a worker session is provisioned, so the worker simply cannot merge, deploy, or force-push, even if steering misses. That boundary is set once at the worker boundary, not 420-ent reaching into the worker per task. Full rule set: `authority-policy.md`.

## 9. Capabilities

### MUST contain (the minimum that makes it genuinely 420-ent)
1. External operator that drives Claude Code and Codex CLIs as a person through Codeman: listen, prompt, answer permission prompts.
2. Encoded-you as the mind: goal + taste-rubric + authority-policy + anti-patterns + project knowledge.
3. The outside-seat loop: understand the problem first, brief the worker, watch, course-correct on drift, catch hallucinations.
4. Authority as you: escalate destructive or ambiguous, never self-merge or self-deploy, one-time worker safety boundary.
5. Memory soul: episodic (events plus your reactions) + semantic (rules, knowledge) + procedural (skills) + day-ledger, behind recall(query), on git and files.
6. Self-improvement: write, fix, enhance its own skills; two-loop promotion (verifiable lessons auto, taste lessons only on your batched approval).
7. Handles any task type: build, research, test, analyze, remember, remind.
8. A simple monitor UI for threads, status, and pending escalations (reuse Codeman's dashboard plus a thread view).
9. Security policy for an always-on outside operator.
10. Brain on the subscription CLI; model routing for cheap and vision work.

### SHOULD contain (the full platform vision, earned with evidence)
- Parallel multi-thread, one per task (start at 1, grow to 2 or 3 on 16GB).
- Always-on scheduling: heartbeat, end-of-day digest, morning briefing, reminders.
- Self-brainstorm independently.
- The visual loop (Playwright + VLM + Set-of-Mark + design-token rubric). The hardest part.
- A messaging channel (Telegram or Slack) so you approve and read from your phone.
- Multi-harness beyond Claude Code (Codex, OpenCode).

## 10. The two parts nobody has solved (where the real build effort goes)

- The taste loop: taste has no mechanical oracle. You are the oracle. Verifiable lessons (test pass, PR approved, bug recurred) can self-promote; taste lessons promote only on your batched approval, or it drifts (persona drift about 30 percent after 8 to 12 turns, single-source).
- The visual loop: Playwright plus VLM is about 78 to 83 percent accurate with a 15 to 20 percent false-overlap rate, and Smart Cart has intentional overlapping badges that trip it. Needs per-component rubric exceptions.

Everything else is assembly of proven patterns.

## 11. Security (non-negotiable)

The most repeated failure across the surveyed systems: runtime-loaded skill content bypasses the pre-load scanner, and scheduled or unattended mode auto-approves. Verified instance: Goose "Operation Pale Fire" (zero-width Unicode in a recipe drove an infostealer). For 420-ent: any always-on scheduled thread runs scoped, skill content is scanned at load not just the prompt, the worker never processes untrusted external content (merchant store HTML) at write authority, and the authority boundary blocks deploy, merge, and force-push regardless of context.

## 12. Build staging (smallest autonomy first, earn the rest)

The judge slice is proven and cheap; the full always-on multi-thread operator is a bet. Build the certain part first and let evidence justify the rest. Each phase ships value and is reversible.

- Phase 1: the brain (subscription CLI seat with the encoded-you docs) opens ONE worker via Codeman on one real task, listens, steers, escalates, and reflects one episodic entry. Single thread.
- Phase 2: the soul. Episodic log schema, capture of your reactions, lesson drafts tied to outcome signals, batch-promotion review. This is the self-learning you want.
- Phase 3: authority hardening. The one-time worker safety boundary plus the escalation gate, open-PR-not-merge end to end.
- Phase 4: model routing (cheap watcher, vision key) and the visual loop. The hardest.
- Phase 5: always-on. Thin runner cron, day-ledger, digest, morning briefing, reminders, read-only per the security rule.
- Phase 6: scale out. Parallel threads (2 to 3), messaging channel, multi-harness.

Each phase needs a small reviewed plan and ends at an operator gate. Estimate agent-team velocity, days not weeks per phase; the bottleneck is your review bandwidth, not agent throughput.

## 13. Open config decisions (lock before the relevant phase)
- Safety boundary on workers (block merge, deploy, force-push at provisioning): recommend in.
- Subscription re-auth handling: thin runner detects re-login and pauses rather than spins. Confirm acceptable.
- Promotion cadence for taste lessons: batch nightly vs per session.
- First task type to prove the loop on: recommend one real bug end to end before any parallel threads.
- Bug or task feed source (Jira / doc / Crisp): the front of the loop.

## 14. Memory and learning taxonomy (how it learns after a task)

The soul records typed entries after every task, not just generic logs. Categories, each tied to an outcome signal:
- mistake / bug introduced, plus the correction that fixed it.
- hallucination caught: the worker invented a Shopify field, API, selector, or Polaris component; recorded with the ground truth.
- workaround caught: a symptom patch refused in favor of the root cause (the central taste signal).
- good solution / pattern that worked and is reusable.
- tip / trick: a prompt or a steering move that pulled the worker back from drift.
- tool / harness failure: a Codeman hiccup, a CLI flake, a rate-limit, and the recovery used.

Flow: episodic log (raw, append-only, with your reactions) to lesson drafts (recurring entries clustered) to promoted (into the taste docs or into a procedural skill). recall(query) surfaces relevant past entries at task intake, so the next task starts from what was learned. Promotion obeys the two loops: verifiable lessons (the signal is mechanical, like test pass, PR approved, bug recurred) can self-promote to skills; taste lessons (good solution, tip, an aesthetic reaction of yours) promote ONLY on your batched approval. This is what "enhance and keep learning" means concretely, and why nothing drifts: the durable update always passes either a mechanical gate or your gate.

## 15. Scalable and maintainable (agentic design principles)

- Filesystem is the source of truth; the brain is stateless between runs and resumes from files. No hidden in-memory state to lose.
- Composable subsystems behind interfaces (CodemanClient, MemoryStore.recall, TasteJudge, ModelRouter). Any one can be swapped (for example git memory to a vector store) without touching the rest.
- Event-driven, not monolithic: the thin runner wakes the brain on events (task queued, worker idle, schedule fired), rather than one giant always-spinning process.
- Versioned persona: the encoded-you and the skills live in git, so drift is diffable and rollbackable.
- Human-gated learning: nothing durable promotes without a mechanical signal or your approval; this is the anti-drift guarantee.
- Observability: every model call and its cost is logged (Helicone or Langfuse) so you can see what it did and what it spent.
- Grow one capability at a time (the staged roadmap); each subsystem ships and proves before the next is built.

This is what makes it scalable in the agentic sense: you add capabilities by adding a subsystem behind an interface and a stage to the roadmap, not by rewriting a monolith.

## Open questions / low-confidence items
- Subscription automation is gray-ToS and rate-limited for one human; an always-on brain plus workers on one subscription will hit caps. Verify against current Anthropic terms before relying on it; treat as personal use.
- Driving a CLI by reading terminal text and typing back is the least-proven part of the design; it is brittle and Codeman is pre-1.0. Prove it on one task before scaling.
- A second LLM watching the first raises the floor but does not guarantee correctness; it can also false-steer correct work. The value is bounded by the brain's judgment.
- Cost and latency roughly double (brain loop plus worker loop). The steering must prevent enough wrong-way work to pay for itself; unproven until Phase 1 runs on real tasks.

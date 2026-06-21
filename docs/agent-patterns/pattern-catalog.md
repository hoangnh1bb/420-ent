# Agent Harness Pattern Catalog (for 420-ent)

Cross-cutting architecture patterns extracted from 15 open-source agentic systems, organized by the 13-dimension taxonomy.

> CORRECTION (2026-06-21): this catalog was written under an earlier, WRONG framing of 420-ent as "Layer 4 / Layer 3 inside the stack, on top of autopilot." That framing is superseded. 420-ent is an EXTERNAL operator intelligence (the third-person seat) that drives Claude Code and Codex CLIs from outside as a person, via self-hosted Codeman; the brain is a Claude Code CLI seat on the subscription. Canonical definition: `docs/420-ent/architecture.md` (read it first). The 13-dimension extractions below remain valid as a study of how OTHER systems are built; in the "For 420-ent" notes, read "Layer 4 / Taste-Filter" as "the outside-seat taste-judge" and "Layer 3 / memory" as "the memory soul." The references to "autopilot" describe a prior framing, not 420-ent's mechanism.

FRAMING: this is knowledge extraction, not a foundation hunt. Per `docs/ai-founder/07-anti-patterns.md` (tool-chasing, harness-shaving), every pattern is something to borrow into the external-operator architecture, never "adopt this system" (Codeman is the one adopted tool, self-hosted, as the terminal controller). See `synthesis.md` for the ranked borrow-vs-avoid list.

Systems surveyed: Aider, SWE-agent, OpenHands, OpenClaw, Hermes Agent, deer-flow, claude-flow/ruflo, Goose, gptme, Codeman (must-cover 10); Letta/MemGPT, Cline, smolagents, claude-squad, Suna (discovered 5). Per-system briefs in `systems/`.

Confidence note: star counts, benchmark figures, and security-incident specifics are flagged UNVERIFIED where a primary badge or credible source was not read directly. Genre-level architecture claims are higher confidence (cross-referenced repo READMEs and docs).

---

## 1. Context assembly
Harness component 1. Maps to 420-ent persona/taste injection.

**Pattern A: Graph-ranked repo map with token budget.**
What: build a tree-sitter AST of the repo, rank symbols by reference frequency, emit a token-budgeted structural summary so the model gets orientation without the whole tree. Systems: Aider (core feature), SWE-agent (constrained file viewer is the cousin). When it works: large repos where the model must locate before editing. Pitfall: ranking algorithm and budget are heuristics; cold repos with weak cross-references produce thin maps (Aider's exact algorithm UNVERIFIED as PageRank). For 420-ent: Claude Code already does file search; the borrow is the principle that taste/persona context should be ranked and budgeted, not dumped whole.

**Pattern B: Frozen prefix block for stable context.**
What: inject memory/persona files once at session start as an immutable block so the LLM prefix cache stays warm across turns. Systems: Hermes Agent (MEMORY.md + USER.md injected once, prefix-cache friendly), OpenClaw (AGENTS.md/SOUL.md pre-load). When it works: long sessions where re-injecting context every turn wastes cache and tokens. Pitfall: a frozen block does NOT cover content loaded later at runtime (skills, tools); that gap is a security hole (see dim 4). For 420-ent: the taste rubric and authority policy should be a frozen prefix block; anything loaded mid-run needs a separate scan.

**Pattern C: Composable layered assembly.**
What: context = static config files + live shell command output + recent journal + git status, each layer independently swappable. Systems: gptme (toml + `context_cmd` + journal + git), Goose (recipe params + extensions). When it works: when you want to evolve one input source without touching the others. Pitfall: more layers means more places for stale or conflicting context. For 420-ent: maps directly to Layer 3 (assemble persona rules + episodic log + repo state as discrete swappable layers).

---

## 2. Tool/skill registry and extensibility
Harness component 2.

**Pattern A: MCP as the single extension primitive.**
What: every capability is an MCP server; no bespoke plugin format. Systems: Goose (MCP is the sole primitive, 70+ community extensions), Cline (MCP plus native tools), claude-flow (215 MCP tools, likely over-supplied). When it works: when you want a community ecosystem and one integration contract. Pitfall: MCP tool sprawl bloats the tool list and the context; claude-flow's 215 tools is the cautionary tale. For 420-ent: Claude Code already speaks MCP; keep the registry small and curated, resist sprawl.

**Pattern B: Decorator-introspected tools (zero boilerplate).**
What: a `@tool` decorator reads the function docstring and type hints to auto-generate the schema baked into the system prompt. Systems: smolagents (`@tool`), Hermes Agent (agentskills.io SKILL.md), gptme (Python module per tool + toml allowlist). When it works: lowering the cost of adding a tool so contributors actually add them. Pitfall: static schema baked at init means adding a tool mid-run requires re-init (smolagents). For 420-ent: not a core need, but the "skill = a file with frontmatter" convention (Hermes SKILL.md, Claude Code skills) is already the house style; reinforce it.

**Pattern C: Skills as versioned repo files, not in-process objects.**
What: skills live as diffable, rollbackable files in a git repo rather than runtime objects. Systems: Suna (versioned skill files), gptme (git-repo brain), Hermes (SKILL.md staged under pending/). When it works: when you need auditability and rollback of agent capabilities. Pitfall: file-based skills can drift from runtime behavior if not enforced. For 420-ent: aligns with existing `.claude/skills`; the borrow is treating taste rubric edits as versioned diffs (git, with rollback).

---

## 3. Permission / authority / HITL
Harness component 3. Central to 420-ent's authority policy (`docs/420-ent/authority-policy.md`).

**Pattern A: Mode as a tool-permission mask.**
What: a "Plan" mode exposes only read-only tools; "Act" mode unlocks writes; the mode IS the permission set. Systems: Cline (Plan/Act split, Plan is read-only), Roo-Code (orchestrator/sub-agent split). When it works: eliminates the "agent mutated before alignment" failure class with one switch. Pitfall: context must transfer losslessly across the switch or the plan is wasted (Cline preserves it). For 420-ent: this is the cleanest expression of the operator's "read-only workers, gate at dry-run diff" rule. Borrow directly into the loop: default read-only, escalate to write only after a gate.

**Pattern B: Layered allowlist with default-deny.**
What: allow-all then platform list then global list then default-deny with time-limited pairing codes. Systems: OpenClaw (DM pairing), Hermes Agent (same layered model). When it works: messaging-facing agents needing graduated trust. Pitfall: zero runtime state is the strength, but pairing codes are a credential to protect. For 420-ent: maps to the operator's "MAY edit/test/commit-branch/push-branch/open-PR, MUST NOT merge/force-push/deploy"; encode as allow/deny tool patterns plus a judgment gate.

**Pattern C: Approval as a first-class async state node.**
What: the approval gate is a REST-callable state machine node, not a terminal prompt; the operator can approve from phone or browser while the loop waits. Systems: Codeman (`/api/orchestrator/approve`), deer-flow (LangGraph interrupt node after plan), Suna (change-request-gated merge). When it works: unattended or overnight runs where the human is not at the terminal. Pitfall: a stalled gate can deadlock the loop with no timeout (deer-flow has no documented sub-agent timeout). For 420-ent: this is the right shape for distributed HITL (pre/in/post, not end-theater). Borrow the async-gate idea; add a timeout/escalation so a missing human does not hang the run.

**Pattern D: Write-approval staging for self-modification.**
What: agent-authored memory and skill writes are staged to a pending area for human approve/reject/diff, never applied live. Systems: Hermes Agent (`memory.write_approval`, `skills.write_approval`, pending/ dir), Suna (change requests). When it works: any agent that edits its own rules/skills. Pitfall: optional flags default to off in some builds; do not assume staging is on. For 420-ent: this IS the Layer 3 promotion gate (episodic to lesson to human-approved durable rule). Make staging mandatory, not optional.

---

## 4. Tool execution and sandbox / security
Harness component 4.

**Pattern A: Per-task filesystem / container isolation.**
What: each task or session runs in an isolated Docker filesystem or microVM. Systems: deer-flow (per-task Docker /workspace), Suna (microVM per session), OpenHands (Docker runtime with three-tier image tagging for cache hits), Goose (permission tiers). When it works: untrusted input, parallel tasks, repeatable environments. Pitfall: container-per-task overhead is wasteful for lightweight tasks (Suna). For 420-ent: the operator already leans toward git-worktree-per-task; that is the cheap isolation tier (see dim 10). Reserve Docker for genuinely untrusted execution.

**Pattern B: Worktree as the cheap isolation primitive.**
What: git worktree per agent gives each its own filesystem view on its own branch, zero container overhead. Systems: claude-squad (worktree per agent), recommended for 420-ent in prior research. When it works: parallel coding agents on the same repo. Pitfall: merge conflicts at 5+ overlapping agents become the human's problem (claude-squad has no inter-agent coordination). For 420-ent: adopt worktree-per-task for the worker; keep concurrency low.

**Pattern C: Secret redaction and env-var stripping at the exec boundary.**
What: strip vars matching KEY/TOKEN/SECRET/PASSWORD from child-process env; sanitize error messages that echo PATs/keys. Systems: Hermes Agent (documented redaction, but default may be off in some versions, PARTIAL CONFIDENCE), Goose. When it works: agents that read untrusted content and could exfiltrate creds via logs/chat. Pitfall: redaction-by-substring can corrupt outputs (Hermes flipped it off after corruption incidents); over-redaction breaks tools. For 420-ent: the operator runs on a real Shopify repo with creds; treat redaction as needed but test for output corruption.

**ANTI-PATTERN (shared, important): runtime-loaded content bypasses the pre-load scanner.**
What goes wrong: the prompt scanner checks the user-supplied prompt field but NOT skill/recipe content loaded at execution time, so a malicious skill referenced by a cron job runs at system-prompt authority with no human present. Systems: Goose (VERIFIED: "Operation Pale Fire", Block red-team published Jan 2026; zero-width Unicode U+200B/U+200C hidden in recipe YAML made the agent download and run an infostealer; fix now strips zero-width chars; sources: The Register 2026-01-12, Block official Goose blog), OpenClaw (same failure class; a specific critical issue was reported and closed, but the issue NUMBER is UNVERIFIED so it is not cited here), Hermes Agent (same class, documented P0; remediation scope UNVERIFIED). Confidence: the Goose incident is verified from two credible sources; OpenClaw and Hermes are the same architectural class, but their specific issue identifiers and remediation scope are UNVERIFIED. For 420-ent: any always-on scheduled loop must either restrict the worker to read-only tools or run a separate content scan over all runtime-loaded skills/recipes before injection. This is the single most repeated security failure across the survey.

---

## 5. Loop control
Harness component 5. Central to the operator's "scope not enforced at loop level" pain (pfc-autopilot over-scoped).

**Pattern A: max_turns hard cap plus convergence signal.**
What: a turn ceiling plus a completion-detection signal stop the loop. Systems: Goose (`max_turns` in recipes), smolagents (turn cap), Codeman (4-signal idle detection: completion string + AI inference + silence timer + token stability). When it works: bounding cost and preventing runaway loops. Pitfall: a pure turn cap with no convergence check either stops too early or burns to the cap; smolagents accumulates all turns until context exhaustion. For 420-ent: combine a turn cap with Codeman's multi-signal idle detection so the loop stops on "done," not just "out of turns."

**Pattern B: Plan checkpoint before execution.**
What: generate a plan, pause for human edit, then fan out; the loop cannot proceed past an unapproved plan. Systems: deer-flow (LangGraph interrupt node), Cline (Plan mode), Suna (change request). When it works: research and multi-step builds where a wrong direction is expensive. Pitfall: no timeout means a stalled checkpoint deadlocks. For 420-ent: this is the operator's "gate at dry-run diff, not task start" plus "plans complete + phased." Borrow the checkpoint; bound it with a timeout.

**Pattern C: Best-of-N meta-loop.**
What: run N independent attempts and select the best. Systems: SWE-agent (RetryAgentConfig). When it works: when a verifiable success signal exists (tests pass). Pitfall: N-times the cost; needs a real selector. For 420-ent: applicable only where there is a mechanical metric (test pass, VLM visual check); otherwise it just multiplies spend.

---

## 6. Context management
Harness component 6.

**Pattern A: Auto-compaction at a context threshold.**
What: summarize older turns when the window hits a percentage (e.g. 75%), keep the recency window at full fidelity. Systems: Goose (auto-compaction at 75%), Cline (Auto Compact, progressive summarization), Letta (partial eviction via ephemeral summary agent inserted at position 1). When it works: long-running single agents. Pitfall: compaction mechanism (truncation vs summarization) is often undocumented and lossy; OpenHands EventStream grows unbounded with no documented summarization (context cliff risk). For 420-ent: Claude Code auto-compacts already; the borrow is Letta's idea of a cheap dedicated summarizer model rather than spending the main model on compaction.

**Pattern B: Hard-capped bounded memory with error-on-overflow.**
What: memory files have fixed char caps; an overflowing write returns an error so the agent must consolidate, rather than silently truncating. Systems: Hermes Agent (2,200 + 1,375 char caps), claude-flow (bloat caps mentioned). When it works: always-on agents where memory bloat is the slow killer. Pitfall: caps too tight force constant consolidation churn. For 420-ent: adopt for the taste-memory and user-profile files; error-on-overflow beats silent truncation because it surfaces the decision.

**Pattern C: Pre-calculated token budget per component.**
What: compute the token cost of every context component before the LLM call (ContextWindowOverview). Systems: Letta. When it works: when you need deterministic context fitting. Pitfall: extra bookkeeping. For 420-ent: useful diagnostic; lower priority than A and B.

---

## 7. Recovery logic
Harness component 7. Maps to autopilot's recovery ladder.

**Pattern A: Circuit breaker on respawn.**
What: CLOSED to HALF_OPEN to OPEN state machine guards automatic respawns so a crash-looping session does not thrash. Systems: Codeman (circuit breaker plus respawn config). When it works: unattended long runs. Pitfall: respawn does a blunt full /clear + /init, losing in-flight reasoning; only safe when tasks are atomic. For 420-ent: borrow the circuit breaker for the outer watchdog; keep tasks atomic so a respawn is recoverable.

**Pattern B: Rate-limit auto-resume.**
What: parse the provider's reset timestamp, sleep, resume; a hard stop becomes a transparent pause. Systems: Codeman. When it works: overnight runs hitting rate limits. Pitfall: requires parsing provider-specific messages. For 420-ent: directly useful for any unattended daily-ops loop.

**Pattern C: Trajectory as a recovery and training asset.**
What: persist the full execution trace as JSON; use it to diagnose failures and to seed demonstrations. Systems: SWE-agent (trajectory JSON first-class), Hermes self-evolution (GEPA over traces). When it works: post-hoc failure analysis and learning. Pitfall: traces are large; need retention policy. For 420-ent: the episodic log (Layer 3) IS this trajectory; tie lessons to verifiable outcome signals from it.

Note: explicit retry/backoff inside the main loop was thin across most systems (Hermes, several others marked UNVERIFIED). Recovery is more mature at the outer-watchdog layer (Codeman) than the inner-loop layer. For 420-ent, autopilot's recovery ladder is already ahead of most surveyed systems here.

---

## 8. Session and long-term memory
Harness component 8 plus the Layer 3 upgrade target. This is 420-ent's primary differentiator: most coding harnesses have NO persistent memory (Aider, SWE-agent, OpenHands, smolagents all re-discover context each session).

**Pattern A: Three-tier memory taxonomy.**
What: Core (always in-context, agent-editable) / Recall (DB-backed searchable history) / Archival (vector cold storage); agent pages between tiers. Systems: Letta/MemGPT (canonical), claude-flow (project/local/user-global tiers with HNSW index). When it works: agents that must remember across many sessions. Pitfall: every memory op costs inference tokens; no documented GC means archival pollution over months (Letta). For 420-ent: adopt the taxonomy conceptually (persona/rules = core, episodic log = recall, lessons = promotable), but implement over files/git first, not a DB stack, to avoid lock-in.

**Pattern B: Git repository as the brain.**
What: `journal/`, `knowledge/`, `lessons/` committed to git = zero-infrastructure, auditable, rollbackable persistent memory; no DB. Systems: gptme (the reference), Suna (git-branch-as-session-state), claude-squad (git history is the recovery mechanism). When it works: personal/single-operator agents where auditability matters more than retrieval speed. Pitfall: keyword/file retrieval, not semantic; scales worse than vector search. For 420-ent: this is the operator's existing model (MEMORY.md, .claude/rules, plans/reports). The upgrade is structure (episodic to lesson to promoted), not a database.

**Pattern C: Agent-controlled retrieval (not passive RAG).**
What: the agent calls `archival_memory_search()` only when it judges retrieval necessary, instead of stuffing RAG results every turn. Systems: Letta, Hermes (FTS5 search on demand). When it works: when most turns do not need history and per-turn retrieval wastes tokens. Pitfall: the agent may under-retrieve if it misjudges. For 420-ent: prefer on-demand recall over always-on injection; keeps the frozen prefix (dim 1B) lean.

**Pattern D: Three-tier memory scoping (project / local / user-global).**
What: shared project canon vs local workspace scratch vs user-global persona/taste. Systems: claude-flow. When it works: separating durable taste from disposable task state. For 420-ent: map user-global = taste rubric + authority policy; project = repo conventions; local = per-task scratch. Clean scope boundaries.

---

## 9. Self-improvement / learning
Dimension 9. The Layer 3 learning upgrade.

**Pattern A: Skill-writing after task completion.**
What: the agent writes a reusable SKILL.md after completing a complex task. Systems: Hermes Agent (autonomous skill creation, Curator lifecycle), OpenClaw (self-writes skills, LOW CONFIDENCE on a formal gate), Suna (versioned skills). When it works: recurring task shapes that benefit from codification. Pitfall: ungated auto-skill-writing produces noise/drift; needs a promotion gate. For 420-ent: the operator's REFLECT phase already updates taste docs when a pattern recurs; formalize as draft-skill then human-promote.

**Pattern B: Trace-based evolution with benchmark gates (GEPA/Reflexion).**
What: read execution traces, generate an eval dataset, mutate the prompt/skill (GEPA, DSPy), run against sequential benchmark gates, promote only via PR. Systems: Hermes self-evolution (GEPA, ICLR 2026 Oral claim UNVERIFIED as to venue specifics), SWE-agent (trajectory to demonstration). When it works: when verifiable benchmarks exist and you want WHY not just THAT. Key insight: benchmarks are GATES not fitness functions; a skill that improves one bench but regresses another is rejected. Pitfall: needs real benchmarks and per-run cost ($2-10/run for Hermes). For 420-ent: applicable later; the gate discipline (sequential, reject-on-regression, PR-only) is the borrow.

**Pattern C: Curator lifecycle (telemetry to stale to archive, never delete).**
What: track use count, recency, patch count in a JSON sidecar; transition skills active to stale to archived; pin critical skills; never hard-delete. Systems: Hermes Agent. When it works: keeping the skill set lean without losing history. For 420-ent: prefer usage + recency signals over wall-clock age for promotion/demotion of lessons and skills.

**ANTI-PATTERN: time-based or ungated learning.**
Auto-promoting lessons on a timer or without a verifiable outcome signal produces drift. Every surveyed self-improver that works ties promotion to either a benchmark (Hermes) or human approval (Hermes write_approval, Suna change request). For 420-ent: lessons must tie to test pass / human approve-reject / bug recurrence, and promote only after batched operator approval.

---

## 10. Multi-agent orchestration
Dimension 10.

**Pattern A: Role-typed graph nodes (supervisor/worker).**
What: each role is a typed node in a directed graph; swapping one implementation touches one node. Systems: deer-flow (Coordinator/Planner/Researcher/Coder/Reporter on LangGraph), claude-flow (Queen-led hive, 4 topologies, max 15 agents). When it works: deep-research and decomposable pipelines. Pitfall: LangGraph adds framework weight the operator flagged as over-engineered; claude-flow's consensus machinery is high complexity-to-value. For 420-ent: the operator's model is manager-to-worker, ONE level. Borrow the typed-role idea (planner, worker, taste-judge) without the heavy graph runtime.

**Pattern B: Delegation as a typed action / sub-agent-as-tool.**
What: parent emits a typed delegate action and the framework routes to a specialist, or a named sub-agent is passed as a callable tool. Systems: OpenHands (AgentDelegateAction, schema UNVERIFIED), smolagents (`managed_agents=[...]` called like functions), Roo-Code (boomerang tasks). When it works: clean specialist dispatch without tight coupling. Pitfall: nested delegation can sprawl. For 420-ent: the taste-judge and the worker are exactly this; sub-agent-as-tool is the lightest implementation (Claude Code Task tool already supports it).

**Pattern C: Session-manager (human as orchestrator).**
What: not multi-agent coordination but parallel session management via tmux + worktree; the human merges. Systems: claude-squad, Codeman (multi-CLI driver), tmux-orchestrator (seen, not profiled). When it works: running several coding agents in parallel under human oversight. Pitfall: no inter-agent coordination; merges are manual. For 420-ent: Codeman is the relevant one (drives real Claude Code via REST); borrow the driver-separation pattern, keep concurrency low.

---

## 11. Model routing
Dimension 11.

**Pattern A: Fixed task-to-model slots.**
What: hardcode which model handles which task (reasoning vs vision vs cheap utility), no ML router. Systems: Hermes Agent (1 main + 11 auxiliary slots, each overridable), Aider (primary / weak / editor slots), Goose (Provider trait, model swap = provider swap). When it works: predictable cost control; the operator's prior research recommended exactly this (LiteLLM YAML, skip ML routers v1). Pitfall: manual tuning. For 420-ent: adopt the slot model. Cheap-flash slots for taste threshold scoring, daily-summary generation, compaction; main model for reasoning; Gemini/GPT for vision per the Gemini-only feature rule.

**Pattern B: Provider trait abstraction.**
What: `(system, messages, tools) -> stream` interface so agent logic is model-agnostic. Systems: Goose (cleanest), Letta, LiteLLM (the operator's chosen proxy). When it works: swapping models without touching agent code. Pitfall: lowest-common-denominator feature set. For 420-ent: LiteLLM proxy already covers this; no need to rebuild.

**ANTI-PATTERN: ML-based dynamic routers v1.**
claude-flow's Q-Learning router (89% accuracy UNVERIFIED) is unnecessary complexity. For 420-ent: hardcode the routing table; revisit only with real cost/quality data.

---

## 12. Scheduling / daily-ops / messaging
Dimension 12.

**Pattern A: Isolated-session cron daemon (heartbeat).**
What: scheduled jobs run in a fresh light session (HEARTBEAT.md / isolatedSession), separate from the full conversation, on a cheap model. Systems: OpenClaw (HEARTBEAT.md, ~2-5K tokens vs 100K+ full session), Hermes Agent (cron in non-interactive mode, fresh session per job). When it works: periodic idle checks, daily digests, backups. Pitfall: non-interactive mode auto-approves commands (the dim 4 anti-pattern); a heartbeat with full tool access is dangerous. For 420-ent: the daily-ops wrap agent should be a light isolated session, read-only or tightly scoped.

**Pattern B: Messaging channel as the interface.**
What: the agent reports and takes instructions via Telegram/Slack/DM, not a terminal. Systems: OpenClaw, Hermes Agent (messaging-first). When it works: always-on personal agents the operator checks from a phone. Pitfall: every messaging surface is an attack/permission surface (hence layered allowlist, dim 3B). For 420-ent: borrow the morning-briefing / end-of-day-digest pattern over an existing channel; gate inbound commands.

**Pattern C: Async approval from the channel.**
What: approve/reject a gated action from the messaging channel or a REST call while the loop waits. Systems: Codeman (REST approve), Suna. Covered in dim 3C. For 420-ent: combine with the cron daemon so overnight gates are answerable from a phone.

---

## 13. Deep-research capability
Dimension 13.

**Pattern A: Plan to HITL checkpoint to parallel fan-out to citation-check to synthesize.**
What: generate a research plan, pause for human edit, fan out parallel researchers, run a citation/verification pass, synthesize a report. Systems: deer-flow (the reference: Coordinator/Planner/Researcher/Coder-citation/Reporter, Tavily/Brave/DDG/Arxiv/Jina backends), OpenHands (general loop, weaker research story). When it works: multi-source research where a wrong direction is expensive. Pitfall: no sub-agent timeout risks deadlock on a stalled researcher (deer-flow). For 420-ent: this is essentially the workflow THIS research task ran (fan-out researchers, verify, synthesize). The borrow is the explicit citation-check node and the plan checkpoint.

**Pattern B: Source discipline as an explicit node.**
What: a dedicated step verifies claims against primary sources and flags unverified ones. Systems: deer-flow (Coder node does citation check). Reinforced by this task's own brief (primary-source-only, mark UNVERIFIED). When it works: when bad data is a known failure mode (it is, per the operator). Pitfall: verification is slow; needs a confidence-tiering convention. For 420-ent: bake "cite primary or mark UNVERIFIED" into any research skill; the taste rubric should treat unverified-as-fact as a defect.

Note: cross-session research continuity (Hermes FTS5 recall) lets research span days; most coding harnesses have no deep-research capability at all (N/A for Aider, SWE-agent, smolagents, claude-squad).

---

## How the dimensions map to the 8 harness components (quick index)

| Harness component (04-harness.md) | Dimensions above | Strongest source patterns |
|---|---|---|
| 1 Context assembly | 1 | Aider repo-map, Hermes frozen prefix, gptme layered |
| 2 Tool registry | 2 | Goose MCP, smolagents @tool, Suna versioned skills |
| 3 Permission checks | 3 | Cline Plan/Act mask, Hermes write-approval, Codeman async gate |
| 4 Tool execution | 4 | claude-squad worktree, deer-flow Docker, redaction (+ runtime-scan anti-pattern) |
| 5 Loop control | 5 | Codeman 4-signal idle, deer-flow plan checkpoint, Goose max_turns |
| 6 Context management | 6 | Hermes bounded-memory, Letta summarizer, Goose auto-compact |
| 7 Recovery logic | 7 | Codeman circuit breaker + rate-limit resume, SWE-agent trajectory |
| 8 Session memory | 8 | gptme git-brain, Letta three-tier, claude-flow scoping |
| (+) Learning | 9 | Hermes Curator + GEPA gate, REFLECT-to-promote |
| (+) Orchestration | 10 | deer-flow typed roles, sub-agent-as-tool, Codeman driver |
| (+) Routing | 11 | Hermes/Aider slots, Goose provider trait |
| (+) Scheduling | 12 | OpenClaw heartbeat, messaging channel, async approval |
| (+) Deep research | 13 | deer-flow plan to verify to synthesize |

---

## Open questions / low-confidence items

- Star counts for OpenClaw (~380k cited, not badge-verified), Hermes Agent (~198k vs 151k discrepancy), and others are UNVERIFIED at exact read time; treat as approximate.
- OpenHands AgentDelegateAction schema, EventStream summarization, and Agent Canvas Automation Server open-source status: not confirmed from source.
- Codeman Orchestrator replanning (LLM-driven vs rule-based) and max stable parallel agent count: UNVERIFIED (not read from TypeScript source).
- Hermes secret-redaction default (on vs off) is version-dependent; PARTIAL CONFIDENCE.
- Aider repo-map ranking algorithm (PageRank vs other): UNVERIFIED.
- claude-flow benchmark figures (89% routing, 84.8% SWE-bench), SONA-as-real-weight-update, single-process "Raft consensus": all UNVERIFIED, no linked benchmarks.
- Security incidents: Goose "Operation Pale Fire" is VERIFIED (The Register 2026-01-12 + Block blog). OpenClaw and Hermes are the same injection class but their specific issue numbers and remediation scope are UNVERIFIED; do not cite an OpenClaw issue number as fact.
- mini-swe-agent (successor to SWE-agent) not surveyed; may carry materially better patterns.

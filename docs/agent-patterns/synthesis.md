# Synthesis: Borrow-worthy Patterns for 420-ent

Top patterns extracted from 15 open-source agentic systems, ranked by value to 420-ent. Full detail in `pattern-catalog.md`; per-system briefs in `systems/`.

> CORRECTION (2026-06-21): this file was written under an earlier, WRONG framing of 420-ent as "Layer 4 / Layer 3 inside the stack, on top of autopilot." That framing is superseded. 420-ent is an EXTERNAL operator intelligence (the third-person seat) that drives Claude Code and Codex CLIs from outside as a person, via self-hosted Codeman; the brain is a Claude Code CLI seat on the subscription. The canonical definition is `docs/420-ent/architecture.md`; read it first. Where the body below says "Layer 4 / Taste-Filter," read "420-ent's taste-judge (the outside seat)"; where it says "Layer 3 / memory," read "420-ent's memory soul." The PATTERNS and their provenance below are still valid; only the 420-ent mapping framing was corrected.

## The framing that governs every recommendation below

420-ent is NOT a new agent and NOT a foundation to adopt. Every system surveyed (OpenClaw, Hermes, gptme, OpenHands, SWE-agent, deer-flow, Goose, Codeman, claude-flow, Suna, Letta, Cline, smolagents, claude-squad, Aider) is a PATTERN SOURCE, not a candidate base, EXCEPT Codeman, which is adopted (self-hosted) as the terminal controller. Forking any of the rest as a foundation means adopting a second engine to fight, the operator's documented "tool-chasing / harness-shaving" anti-pattern (`07-anti-patterns.md`). Assemble proven patterns around the encoded-you (the three taste docs); the encoded-you is the part no system provides.

---

## Lead insight: taste has no mechanical oracle, so most learning patterns do NOT transfer to the Taste-Filter

This is the most important finding and it cuts against the neat mapping in the rest of this document. Every self-improvement pattern that actually works in the surveyed systems works BECAUSE a verifiable signal exists:

- Hermes GEPA / self-evolution promotes a skill only after it passes sequential BENCHMARKS (tests, eval datasets).
- SWE-agent best-of-N selects the winning attempt on TESTS-PASS.
- Skill-writing curation (Hermes Curator) ranks on USAGE telemetry.

Taste has none of these. There is no unit test for "this design is good," no benchmark for "this is the operator's judgment," no usage counter that proves a taste call was right. You cannot GEPA your way to taste, cannot best-of-N it, cannot promote a taste-lesson on a green build. Consequence:

- The ONLY learning pattern that survives the jump to taste is **human-approval staging** (Hermes write_approval, Suna change-request), because there the human IS the oracle. So the Taste-Filter's promotion gate is necessarily and permanently human-in-loop; it cannot be automated the way a skill-learning gate can.
- The other "top borrows" below (benchmark gates, best-of-N, telemetry curation) apply to 420-ent's SKILL/memory learning (Layer 3), NOT to taste learning (Layer 4). Do not conflate the two loops. Layer 3 can become semi-autonomous over time; Layer 4 cannot.
- Partial escape hatch: where taste reduces to a checkable rule (Polaris/BFS validity, "no workaround = root-cause present," Shopify field exists), the taste-judge CAN gate mechanically. That subset is verifiable. The irreducible aesthetic/judgment core is not. Design the taste-judge as: mechanical gates for the checkable rules + human-staged promotion for everything else.

## Friction: where the operator's current plan is likely to strain

- **Git-files memory will hit a retrieval wall.** Letta/MemGPT exists precisely because flat memory fails at scale; keyword/file recall degrades as the episodic log grows. The recommendation "stay on files until retrieval demonstrably fails" is correct, but design the recall INTERFACE now (a `recall(query) -> entries` boundary) so a later Mem0/vector swap is a backend change, not a rewrite. Avoid coupling callers to file paths.
- **The survey was confirmatory.** Most "borrows" below matched operator priors already in the 420-ent memory before this research ran. Treat the value here as citations + the verified security pattern + the taste-vs-verifiable distinction above, not as independent rediscovery of the plan.
- **Memory-specific infra was under-surveyed.** For a memory-upgrade target, Mem0 / Zep / Cognee class systems are more on-point than coding harnesses; only Letta was profiled. Worth a focused follow-up before committing the Layer 3 storage design.

---

## Top patterns to learn from (ranked)

### 1. Write-approval staging as the learning promotion gate (Layer 3)
Source: Hermes Agent (`memory.write_approval` / `skills.write_approval`, pending/ dir), Suna (change-request-gated merge). Agent-authored memory/skill edits are staged for human approve/reject/diff, never applied live. This is exactly the operator's required promotion gate: episodic log to lesson draft to HUMAN-approved durable rule. Map to 420-ent: make staging mandatory (Hermes makes it optional and defaults off, the pitfall to avoid). Tie every promotable lesson to a verifiable outcome signal (test pass, human approve-reject of a diff, bug recurrence) before it is eligible. This is the highest-value borrow because Layer 3 learning is the operator's stated weak point and this pattern is the proven way to do it without drift.

### 2. Mode as a tool-permission mask (loop + authority)
Source: Cline (Plan/Act split, Plan is read-only), Roo-Code. The mode IS the permission set: read-only by default, writes unlocked only after alignment. Maps cleanly to the operator's authority policy (MAY edit/test/commit-branch/push-branch/open-PR, MUST NOT merge/force-push/deploy) and the "gate at dry-run diff, not task start" rule. For 420-ent the loop should run the worker read-only, then escalate to a write gate. Eliminates the "agent mutated before I aligned" failure class with one switch. Claude Code already has plan mode and tool-permission patterns, so this is configuration, not new machinery.

### 3. Bounded memory with error-on-overflow + three-tier scoping (Layer 3)
Source: Hermes Agent (hard char caps, error not silent truncation), Letta (Core/Recall/Archival, agent-controlled retrieval), claude-flow (project/local/user-global scoping). The taste rubric + user profile should be small, hard-capped files; an overflowing write should error and force consolidation, not silently truncate. Scope memory three ways: user-global (taste rubric, authority policy), project (repo conventions), local (per-task scratch). Retrieve on demand, not every turn. Implement over git/files first (gptme model, already the house style), NOT a DB stack, to avoid Letta-style framework lock-in.

### 4. Cheap-slot model routing for taste evaluation (Taste-Filter + cost)
Source: Hermes Agent (1 main + 11 auxiliary slots), Aider (primary/weak/editor), Goose (provider trait). Taste-filter scoring, daily-summary generation, loop approval scoring, and context compaction are high-frequency cheap tasks; route them to a flash model, reserve the main model for reasoning, and use Gemini/GPT for vision per the Gemini-only rule. Hardcode the slot table (LiteLLM YAML), skip ML routers (claude-flow's Q-Learning router is unnecessary complexity). Directly lowers the cost of running a taste-judge on every diff.

### 5. Async approval gate as a first-class node + isolated-session cron daemon (loop + daily-ops)
Source: Codeman (REST `/api/orchestrator/approve`, circuit breaker, rate-limit auto-resume), deer-flow (LangGraph interrupt after plan), OpenClaw/Hermes (HEARTBEAT isolated-session cron on a cheap model). Distributed HITL (pre/in/post, not end-theater) needs gates the operator can answer asynchronously from a phone, plus a light scheduled wrap/briefing session that does not drag the full conversation context. Borrow: async-answerable gate with a TIMEOUT/escalation (deer-flow lacks one, the pitfall), circuit breaker on the outer watchdog, rate-limit auto-resume for overnight runs.

### Honorable mentions (borrow when the specific need arises)
- deer-flow plan-to-checkpoint-to-fan-out-to-citation-check-to-synthesize: the deep-research workflow (this very task used it). Borrow the explicit citation-check node + plan checkpoint into any research skill.
- SWE-agent ACI discipline (tool output is a UX decision for the model) + trajectory-as-asset: shapes how 420-ent's tools should format output, and the episodic log IS the trajectory.
- claude-squad worktree-per-task: cheap isolation primitive for the worker; keep concurrency low.
- Codeman harness-driver separation: if 420-ent ever drives non-Claude harnesses, this is the reference; for Claude Code, prefer the Agent SDK / Task tool.

---

## Borrow vs avoid

| Borrow (the idea) | From | Into 420-ent |
|---|---|---|
| Write-approval staging + outcome-tied promotion | Hermes, Suna | Layer 3 learning gate |
| Mode-as-permission-mask, read-only default | Cline, Roo-Code | Loop + authority policy |
| Bounded error-on-overflow memory | Hermes | Taste/user memory files |
| Three-tier memory scoping + on-demand retrieval | Letta, claude-flow | Layer 3 memory structure |
| Git-repo-as-brain (files, diffable, rollbackable) | gptme, Suna | Layer 3 storage (already house style) |
| Cheap-slot model routing, hardcoded table | Hermes, Aider, LiteLLM | Taste scoring + utility tasks |
| Async approval gate with timeout | Codeman, deer-flow | Distributed HITL |
| Isolated-session cron daemon on cheap model | OpenClaw, Hermes | Daily-ops wrap/briefing |
| Circuit breaker + rate-limit auto-resume | Codeman | Recovery / overnight runs |
| Plan checkpoint before execution | deer-flow, Cline | Loop control |
| Plan-to-verify-to-synthesize + citation node | deer-flow | Research skill |

| Avoid (do NOT adopt) | Why |
|---|---|
| Forking any surveyed system as a base | Second engine to fight; the loop/tools/permissions already exist in Claude Code (tool-chasing anti-pattern) |
| LangGraph / heavy graph runtime | Operator flagged over-engineering; manager-to-worker one level does not need it |
| claude-flow full stack (215 MCP tools, WASM kernel, EWC++, consensus) | Complexity-to-value far too high; benchmark claims UNVERIFIED |
| ML-based dynamic model router v1 | Hardcode the table; revisit only with real data |
| Letta DB-backed memory stack | Framework lock-in; git/files first |
| Non-interactive cron with full tool access | The shared injection surface (Goose Pale Fire VERIFIED; OpenClaw and Hermes same class, issue numbers UNVERIFIED); scheduled loops must be read-only or content-scanned |
| MCP tool sprawl | Bloats context; keep the registry small and curated |
| Auto-skill-writing without a gate | Drift/noise; promotion must be human-approved and outcome-tied |

---

## Security carry-over (non-negotiable for a Shopify repo with creds)

The single most repeated failure across the survey: **runtime-loaded skill/recipe content bypasses the pre-load prompt scanner**, and **non-interactive (cron) mode auto-approves commands**. Combined, a malicious skill referenced by a scheduled job runs at full authority with no human present. Verified instance: Goose "Operation Pale Fire" (Block red-team, Jan 2026; zero-width Unicode in recipe YAML drove an infostealer; sources: The Register 2026-01-12, Block official blog). Same architectural class in OpenClaw and Hermes (documented P0 class), but their specific issue numbers and remediation scope are UNVERIFIED. For 420-ent: any always-on scheduled loop is read-only or runs a content scan over all runtime-loaded skills before injection. Treat secret redaction as needed but test for output corruption (Hermes had to flip it off after corruption).

---

## Where 420-ent already leads the field

- Most coding harnesses (Aider, SWE-agent, OpenHands, smolagents) have NO persistent memory; they re-discover context every session. 420-ent's memory soul (even the crude flat-file version) already beats them here. The upgrade is structure, not catching up.
- The operator's distributed-HITL and root-cause-gate discipline is ahead of the auto-approve-everything default that burned OpenClaw/Hermes/Goose.

Conclusion: the gaps to close are narrow and specific (the outside-seat taste-judge, structured promotable memory soul, cheap-slot taste scoring, async daily-ops gate). Close them by assembling the patterns above into the external-operator architecture (`architecture.md`): brain as a Claude Code CLI seat on the subscription, driving worker CLIs through Codeman from outside. Codeman is adopted; the rest are pattern sources, not foundations.

---

## Open questions / low-confidence items

- Whether 420-ent's taste-judge should run as a Claude Code subagent (Task tool) or a separate cheap-slot model call: both are viable; cost vs context-sharing trade-off unresolved.
- Promotion-gate cadence: batch-approve lessons daily vs per-session; the operator's REFLECT phase timing is the input, not yet fixed.
- Memory migration trigger: when (if ever) git/files outgrow keyword retrieval and need vector search (Mem0/Letta-style). No trigger defined; recommend staying on files until retrieval demonstrably fails.
- Star/benchmark/security-incident specifics carried from `systems/` remain UNVERIFIED where flagged; none of the recommendations above depend on those numbers.
- mini-swe-agent (SWE-agent successor) not surveyed; may refine the ACI/loop patterns.
- Whether any single channel (Telegram/Slack) is the right daily-ops interface vs the existing terminal + plans/reports flow: deferred, no timeline.

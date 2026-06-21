# Research Report: 420-ent — A Persona-Encoded Meta-Operator Over Coding Harnesses

> Conducted: 2026-06-13 (Asia/Saigon)
> Method: 5 parallel researcher agents across distinct axes, WebSearch + WebFetch, forum and practitioner-blog focused (HN, Reddit, Latent Space, Zed, Sourcegraph, Ronacher, Huntley, Fowler, Willison). Gemini CLI unavailable (daily free quota exhausted).
> Sub-reports: `research-260613-harness-abstraction.md`, `research-260613-model-routing.md`, `research-260613-visual-bug-vlm.md`, `research-260613-persona-second-brain.md`, `research-260613-meta-agent-autonomy.md`.

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [What 420-ent Actually Is](#what-420-ent-actually-is)
3. [Axis Findings (condensed)](#axis-findings-condensed)
4. [The 420-ent Reference Architecture](#the-420-ent-reference-architecture)
5. [Component Specs](#component-specs)
6. [The Bug Loop (visual + logic)](#the-bug-loop-visual--logic)
7. [Honest Verdict: Ceiling and Risks](#honest-verdict-ceiling-and-risks)
8. [Phased Build](#phased-build)
9. [SDK Cost and Auth Reality](#sdk-cost-and-auth-reality)
10. [Persona and Learning System](#persona-and-learning-system)
11. [Daily Operations: Wrap-up and Reminders](#daily-operations-wrap-up-and-reminders)
12. [OpenClaw: Build vs Borrow, and Build Principles](#openclaw-build-vs-borrow-and-build-principles)
13. [Unresolved Questions](#unresolved-questions)
14. [References](#references)

> Addendum 2026-06-19: sections 9 to 12 added after design discussion on cost, the learning loop, and daily operations.

---

## Executive Summary

420-ent is buildable in 2026, but not as the single autonomous "do-everything brain" the framing implies. The frontier research is consistent on three uncomfortable truths:

1. **There is no production universal harness-abstraction layer.** The "master of all harnesses" idea has projects (HarnessForge, Open Agent Harness) but they are pre-release with near-zero adoption. The protocols people cite (ACP, MCP, A2A) are layers at different levels, not a swap-any-coding-agent API. Practitioner consensus: pick ONE harness, standardize, add others only when you have data proving ROI. Harness choice drives ~70% of agent performance and there is up to 32x cost variance between harnesses for the same task.

2. **The brain is mostly text discipline, not infrastructure.** Encoding "your taste" is context engineering, not a model. Persona fidelity measurably decays after 8 to 12 turns, then recovers with a lightweight ~80-token "A-anchor" refresh. Hand-curated markdown rules outperform automatic memory systems (mem0/Letta) for fidelity to one person. Realistic ceiling: faithful for roughly hundreds of turns per refresh cycle, with quarterly human curation. It will NOT autonomously learn your nuance, and it WILL confidently bluff under novel scenarios.

3. **Autonomy works only with decomposition-first and gates at the right place.** Autopilot over-scoped because nothing enforced scope at the loop level and tools were not agent-legible. The fix is: decompose into bounded subtasks, dispatch read-only workers that cannot commit, gate at the dry-run diff (not at task start), and limit gates to meaningful/destructive/ambiguous decisions (over-gating produced 93% rubber-stamp auto-approval, which is useless).

The honest recommendation: build 420-ent as a **thin persona-encoded supervisor on the Claude Agent SDK**, with a **config-driven model router** (hardcoded task to model, LiteLLM YAML), a **harness adapter interface** that ships with one backend (Claude Code) and room for more, and a **VLM visual-bug loop** (Playwright + GPT-4o/Gemini as judge against a design-token rubric). Skip the heavy orchestration frameworks. The leverage is in the contract and the loop, not the framework.

---

## What 420-ent Actually Is

Five separable subsystems, not one monolith:

| Subsystem | Role | "Like me" contribution |
| --- | --- | --- |
| **Persona core** | Holds taste, rules, research principles, judgment | This is the "second brain" |
| **Harness adapter** | Drives a coding agent (Claude Code, later Codex/OpenCode) as worker | "Master of the harness" |
| **Model router** | Sends each subtask to the right model (Claude reason, GPT/Gemini vision) | "Switch model per task" |
| **Bug loop** | reproduce, locate, root-cause, fix, verify | "Real fix, never workaround" |
| **Autonomy controller** | Decompose, dispatch, gate selectively | "In control like me, no silly gates" |

"Agent talks to agent" resolves to: persona-core supervisor emits a scoped task to a harness-driven worker, reads the worker's structured output, decides next step. Manager to worker, one level.

---

## Axis Findings (condensed)

### Axis 1: Harness abstraction
- **Protocols are layers, not interchangeable.** ACP (Agent Client Protocol, Zed) standardizes editor to agent and is the most mature (50+ agents, production since Aug 2025). MCP standardizes agent to tool. A2A (Google/Linux Foundation) standardizes agent to agent but has near-zero coding-agent adoption.
- **Headless reality:** Claude Code SDK (`claude -p`) and OpenCode (HTTP server) have clean machine APIs. Codex (`codex exec --json`) and Gemini CLI (headless flag) work. Aider is TUI-based and hacky to script.
- **No production universal controller exists.** HarnessForge (~2 stars, v0.2.1) and Open Agent Harness are proofs-of-concept. Do not bet the architecture on them.
- **Verdict:** Claude Code as primary backend. Build a thin internal adapter interface (~200 LOC) so a second backend can slot in later. Do not force abstraction up front; it carries real coordination overhead (one source cited ~285% overhead for multi-agent coordination vs single).

### Axis 2: Model routing
- **Skip ML routing for v1.** Hardcode task to model in declarative config (LiteLLM YAML). Fancy routers (RouteLLM, NotDiamond, vLLM Semantic Router) only break even at high volume (>5K req/day with task variance).
- **Observability:** Helicone (cost, low friction) plus optional self-hosted Langfuse (tracing). Avoid black-box routers (NotDiamond) and tiny-ecosystem ones (Martian).
- **Verdict:** LiteLLM YAML, task to model table, swappable later without refactoring dispatch.

### Axis 3: Visual bugs (the hard one)
- **Hybrid is mandatory:** pixel-diff (Playwright snapshot) as cheap filter, then VLM-as-judge (GPT-4o / Gemini) for semantic triage. Pure pixel-diff drowns in false positives; pure VLM hallucinates false overlaps 15 to 20% and misses sub-10px shifts.
- **4-phase loop:** detect (snapshot to VLM), locate (Set-of-Mark prompting overlays numbered boxes so the VLM names the broken element), fix (coding agent), verify (VLM against a design-token rubric JSON).
- **Taste = a rubric, not vibes:** encode spacing scale, color tokens, contrast rules, allowed-overlap exceptions as JSON injected into detect/verify prompts. This makes judgments deterministic and PageFly-specific.
- **Cost:** ~$0.06 to $0.10 per screenshot pair. ~$6 to $10/month at 100 regressions.
- **Verdict:** production-ready for semantic/layout regressions; NOT for pixel-perfect or WCAG alone. Keep pixel-diff for subpixel precision and a contrast checker for WCAG.

### Axis 4: Persona / second brain
- **Context engineering** is the load-bearing discipline. Persona drifts ~30% after 8 to 12 turns; an ~80-token A-anchor refresh recovers fidelity (claim from "ContextEcho", mark UNVERIFIED, but the drift-then-refresh pattern is widely corroborated).
- **Hand-curated markdown rules beat auto-memory** (mem0/Letta) for one-person fidelity. PKM (Obsidian + MCP) is a memory PARTNER (sensemaking), not an oracle that auto-learns your rules.
- **Hallucination ceiling:** agents bluff at the workflow level (invented steps, assumed-successful tool calls), not just text. Use cite-or-abstain gates for high-stakes; let low-stakes run free.
- **Verdict:** persona = curated rules (law) + Obsidian vault (partner) + A-anchor refresh + drift probes. Realistic faithful horizon: hundreds of turns, quarterly curation. No autonomous nuance learning.

### Axis 5: Autonomy / HITL / scope
- **Decomposition-first + pause-before-execute.** Supervisor decomposes to a task manifest (bounded subtasks, acceptance criteria), workers are read-only and cannot commit, integration/verify happens in the supervisor.
- **Gate at the dry-run diff, not at task start.** Four gates beat ten: decomposition approval, dry-run diff approval, destructive-op approval (confidence-based), escalation handoff. Over-gating yields rubber-stamping.
- **Scope control:** one discrete bounded subtask per worker; diff-size budget; ">3 modules touched = re-decompose". Ronacher's finding: agent-legible tools (clean linter/test/log output, documented Makefile) matter MORE than model quality (~10x effect).
- **Humans must stay** for business/product calls, architecture validation, destructive/irreversible ops, and ambiguous specs. Mostly-autonomous: clear-repro bug fixes, single-module scoped refactors, tests, docs, dep bumps.

---

## The 420-ent Reference Architecture

```
+===========================================================================+
|                         420-ent  (the persona core)                       |
|  PERSONA PACK            : curated rules (law) + Obsidian vault (partner)  |
|  CONTEXT ENGINE          : A-anchor refresh @ turns 8/20/40/80 + drift probe|
|  runs on Claude (reasoning); abstains/cites on high-stakes                 |
+----------------------------+----------------------------------------------+
                             | 1. ingest bug from FEED (Jira/doc/Crisp)
                             v
+---------------------------------------------------------------------------+
|                       AUTONOMY CONTROLLER                                  |
|  decompose -> task MANIFEST (bounded subtasks, acceptance criteria)        |
|  GATE policy: auto-proceed trivial | ask only on meaningful/ambiguous/destructive |
+----------------------------+----------------------------------------------+
                             | 2. per subtask
                             v
+----------------------------+----------------------------------------------+
|   MODEL ROUTER (LiteLLM YAML, task->model)                                 |
|   reason/impl -> Claude | vision -> GPT-4o/Gemini | cheap classify -> Haiku/Flash |
+----------------------------+----------------------------------------------+
                             | 3. dispatch scoped task
                             v
+---------------------------------------------------------------------------+
|   HARNESS ADAPTER (interface)                                              |
|     primary: Claude Code (Agent SDK / claude -p)  [read-only worker]       |
|     future : Codex (codex exec --json), OpenCode (HTTP), Gemini CLI        |
|   worker can: read, grep, run tests, screenshot. CANNOT commit/push.       |
|   worker MUST report: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT   |
+----------------------------+----------------------------------------------+
                             | 4. structured result (diff + root-cause + evidence)
                             v
+---------------------------------------------------------------------------+
|   VERIFY (supervisor)                                                      |
|   - root-cause stated? (anti-workaround gate)                              |
|   - diff within scope + size budget?                                       |
|   - reproduction now passes? regressions green?                            |
|   - visual: VLM judges fixed screenshot vs design rubric                   |
|   PASS -> stage for dry-run diff approval   FAIL -> send back w/ reason     |
+---------------------------------------------------------------------------+
                             | 5. dry-run diff -> human (only meaningful)
                             v
                        commit / PR
```

Observability (Helicone + Langfuse) wraps every model call. Browser automation (Playwright MCP, chrome-devtools MCP) backs reproduction and visual verify.

---

## Component Specs

### Persona core
- **Rules-as-gates:** lift your existing "Surgical Changes / Simplicity First / never workaround" into machine-checkable conditions (max diff size, files-in-ticket-only, root-cause-required).
- **Obsidian vault** connected via MCP as read-only memory partner; agent does not auto-write rules. You curate.
- **A-anchor refresh:** inject an ~80-token identity reminder at fixed turn intervals in long sessions; run a drift probe ("what would I do if...") and compare to known stance.
- Runs on Claude for reasoning. High-stakes outputs require cite-or-abstain.

### Harness adapter (the "master of harnesses")
- Internal interface: `dispatch(task, model) -> {status, diff, rootCause, evidence}`.
- v1 backend: Claude Code via Agent SDK. Worker spawned with single manifest task, isolated context, read-only (no commit).
- Future backends behind the same interface: Codex (`codex exec --json`), OpenCode (HTTP server), Gemini CLI. Do not build all up front.
- Do NOT TUI-scrape. Use headless/SDK/server modes only.

### Model router
- LiteLLM YAML, declarative task to model. Example: vision -> gpt-4o, reasoning -> claude, cheap -> haiku/flash.
- Fallback chains + retries. Helicone for per-model cost/latency.

### Autonomy controller
- Decomposition manifest with dependency graph; only truly independent subtasks run in parallel.
- Gate policy is config-driven (your req 4): trivial auto-proceeds, destructive/ambiguous/architecture-touching escalates.
- Hard wall-clock per subtask (escalate on overrun); workers stage partial progress on token exhaustion.

---

## The Bug Loop (visual + logic)

```
1. Reproduce   logic: write/observe failing test | visual: Playwright snapshot vs baseline
               verify: it actually fails / diff actually exists
2. Locate      logic: grep/AST/logs | visual: Set-of-Mark prompt -> VLM names element+bbox
               verify: a SPECIFIC cause/element is named
3. ROOT-CAUSE  worker must STATE the causal chain before editing  <-- anti-workaround gate
               verify: not symptom suppression
4. Fix         smallest diff addressing the cause (model routed: Claude for code)
               verify: failing test passes / element corrected
5. Re-verify   rerun repro + regressions | VLM judges fixed screenshot vs design rubric
               verify: green, no new failures, rubric score within threshold
6. Stage       dry-run diff -> human approval (only if meaningful)
```

The root-cause gate (step 3) is the mechanism that enforces "real solution, never workaround." If the worker cannot state the cause, it is not allowed to patch.

---

## Honest Verdict: Ceiling and Risks

**What is realistic in 2026:**
- A persona-faithful supervisor that drives ONE harness well, routes vision to GPT/Gemini, and closes clear-repro bug loops with light HITL. Yes.
- Mostly-autonomous on: clear bugs, single-module refactors, tests, docs, dep bumps.

**What is NOT realistic (do not promise yourself this):**
- A universal harness controller that swaps Claude Code / Codex / OpenCode transparently. The layer does not exist; you would be building and maintaining it yourself.
- An agent that autonomously learns your nuance from corrections. Memory systems store facts, not judgment. You curate.
- Reliable visual bug detection at pixel precision or WCAG compliance from VLM alone. 15 to 20% hallucination on overlaps; needs pixel-diff + contrast checker backstop.
- Long unattended autonomy without drift/compounding errors. Plan for refresh and gates.

**Top risks:**
1. Over-engineering the harness abstraction before you have a second harness worth supporting. (Build the interface, ship one backend.)
2. Persona drift mistaken for "the agent disagreeing with me." Add drift probes.
3. VLM false-positives creating fix churn. Require Set-of-Mark + rubric exceptions.
4. Gate fatigue. Gate diffs, not tasks; trivial auto-proceeds.
5. Maintenance load. A custom SDK loop is low-maintenance; a framework is not. Stay thin.

---

## Phased Build

| Phase | Goal | Build | Verify |
| --- | --- | --- | --- |
| **P0** | Persona core + 1 bug | Rules-as-gates + Agent SDK supervisor; one Claude Code worker; root-cause + scope gates | Picks one real bug, scoped diff, states root cause; over-scope attempt gets rejected |
| **P1** | Model routing | LiteLLM YAML task->model; Helicone | Vision subtask hits GPT/Gemini, code hits Claude, via config only |
| **P2** | Visual loop | Playwright snapshot + VLM-as-judge + design-token rubric + Set-of-Mark | Detects 8/10 seeded visual regressions, locates element, verifies fix |
| **P3** | Selective HITL | Config-driven gate policy; dry-run diff approval | Trivial auto-proceeds; destructive/ambiguous escalates |
| **P4 (only if data demands)** | 2nd harness / durable state | Adapter backend #2 (Codex/OpenCode); LangGraph checkpointing if multi-day resume needed | Same bug solved via alternate backend; session resumes from saved state |

Compare each phase against native Claude Code Agent Teams before adding code; Teams may already cover the manager-to-worker need.

---

## SDK Cost and Auth Reality

Verified against official docs, June 2026. "Free" means the code, not the compute.

- **The library is free and open source** (`pip install claude-agent-sdk` / `npm i @anthropic-ai/claude-agent-sdk`, GitHub, Anthropic commercial ToS).
- **It does NOT run on a Claude Pro/Max subscription.** As of Feb 2026 Anthropic disallows claude.ai OAuth/subscription auth for the Agent SDK. **Automated SDK use requires a pay-per-token Anthropic API key** (or Bedrock/Vertex/Azure pass-through, still metered). An existing Max plan does NOT cover 420-ent if built on the SDK.
- **Cost model:** standard API token rates (Sonnet ~ $3/M in, $15/M out). Worked example: ~10 modest Sonnet sessions/day ≈ ~$90/month, scaling roughly linearly. An all-day loop on a large codebase can reach several hundred a month.
- **No ToS ban on unattended loops.** Rate limits and spend tiers are the only ceiling; tiers auto-advance with spend.
- **The June 15 2026 credit-pool billing change was paused;** no separate SDK credit pool is live as of June 18 2026. Treat the billing surface as still in flux.

### The cost fork (decide deliberately)

| Path | Auth / cost | Reliability | ToS |
| --- | --- | --- | --- |
| **SDK** (engine as library) | API key, metered per token (~$90+/mo) | High: structured permission callback | Clearly allowed for automation |
| **tmux / Codeman** (puppeteer real `claude` CLI) | runs the actual CLI on a Max subscription (flat fee) | Brittle: screen-scraping approvals | Gray area (automating subscription usage) |

The economic pull of the Codeman/tmux path is real: it rides a flat Max subscription instead of metered API. The price is brittleness and a ToS gray zone. Recommendation: **start on the SDK (reliable approvals, clearly allowed), watch the bill, and only move heavy-volume work to subscription-backed CLI puppeteering if token cost becomes the actual bottleneck.** Do not pick the brittle path first to save money you may not be spending.

---

## Persona and Learning System

420-ent must hold the operator's taste, rules, routines, and the way they think when using a coding agent, and it must improve after each task (mistakes, lessons, hallucinations caught, tips, good solutions). Research basis: Reflexion (verbal reinforcement, lessons into an episodic buffer), episodic + semantic + procedural memory, Mem-alpha, MemRL (2026). Roughly 60% of this already exists in the repo and should be evolved, not replaced.

### Layered memory (filesystem-first, git-tracked)

```
PERSONA  (who you are; changes rarely; hand-written)
   identity.md  : taste, principles, focus, "never workaround"
   rules/*.md   : gates + conventions        <- ALREADY exists: .claude/rules/
        |  loaded every session + A-anchor refresh ~every 10 turns
        v
   ===== 420-ent works a task via the harness =====
        |  after EVERY task: REFLECT
        v
   EPISODIC log (append-only) : ask, actions, OUTCOME
        |                        (tests pass? human approved? bug reopened?)
        v  distill, tied to a REAL signal (not vibes)
   LESSON drafts -> PROMOTION GATE (human approves/edits, batched)  <- fidelity guard
        |
        v  approved ->
   SEMANTIC (lessons.md)   <- ALREADY exists: memory/MEMORY.md (human-curated)
   PROCEDURAL (self-written skills)  <- ALREADY exists: .claude/skills/
        +---------- retrieved into future similar tasks ----------+
```

Maps onto existing repo infrastructure: `.claude/rules/` = persona rules; `.claude/skills/` = procedural memory; `memory/MEMORY.md` = human-curated semantic memory; `plans/reports/` = episodic. 420-ent formalizes the loop between them and adds the reflect-and-promote step.

### The non-negotiable learning rule

Learning MUST tie to **verifiable outcome signals** (test pass/fail, human approve/reject of the diff, bug recurrence, review comments), and a lesson is only **promoted into durable rules after human approval** (a fast batched review, e.g. end of day). The agent drafts lessons continuously and autonomously; the operator decides which become permanent. Pure autonomous promotion is the documented drift-and-noise failure mode. This batched approval is precisely what keeps the agent "like the operator" over time instead of decaying to generic. Realistic fidelity horizon: hundreds of turns per refresh cycle, with periodic curation. It will NOT autonomously learn nuance; it WILL bluff under novel scenarios, so high-stakes outputs keep the cite-or-abstain gate.

---

## Daily Operations: Wrap-up and Reminders

A separate subsystem; mostly scheduling over a ledger. Evolves the existing `pfc-wrap-up` + `session-state` + SESSION-LOG/HANDOFF machinery rather than replacing it.

- **Day ledger** (append-only file): every session/task writes one entry: what, status (done / wip / failed / blocked), follow-ups, reminders. Source of truth for the day.
- **End-of-day wrap agent** (scheduled cron): reads ledger + git activity + open PRs + failed runs, emits the digest: done / not done / failed / remind-tomorrow / be-aware / check-next-day. Delivered on a channel (Slack/Telegram/file).
- **Morning briefing** (scheduled): carries forward open items, surfaces what to check today.
- **Mechanism:** cron/scheduling for the agents; the ledger is plain files. No new machinery beyond automation of the existing wrap-up skill.

---

## OpenClaw: Build vs Borrow, and Build Principles

**OpenClaw** (formerly Clawdbot/Moltbot, by Peter Steinberger, ~68k stars): always-on personal agent that writes its own skills, keeps long-term memory, talks via messaging apps, has shell/browser/email/cron. Closest existing thing to the 420-ent vision; proves the genre works.

**Do NOT adopt it wholesale.** It is general-purpose (not coding-specialized) and has an enormous attack surface (shell + email + browser on a loop; IBM X-Force flagged the security risk). Handing it a production Shopify codebase and credentials is a bad trade. ("paperclip" referenced by the operator is unidentified; evaluate separately if a link is provided.)

**Borrow its four good patterns, build coding-specialized:** (a) self-skill-writing, (b) long-term memory, (c) messaging-channel interface for the daily briefing, (d) always-on cron. Build on the SDK + existing rules/skills/memory infra. Same strengths, without the security nightmare, specialized for the operator's actual work.

### Scalable + maintainable (agentic principles)

- **Filesystem is the source of truth; the brain is stateless.** Any session rebuilds state from files. Matches existing memory design.
- **Composable subsystems behind interfaces:** harness adapter, model router, memory store, wrap-up. Swap any one (SDK to tmux, Sonnet to Gemini) without touching the others.
- **Event-driven, not monolithic:** a bug triggers the fix loop; cron triggers wrap-up. No always-running blob.
- **Versioned persona (git):** diff and roll back drift; audit what the agent "learned."
- **Human-gated learning:** the one rule that cannot be dropped, or it stops being the operator.
- **Observability (Helicone/Langfuse):** watch cost and behavior; catch the bill before it surprises.
- **Grow one capability at a time.** OpenClaw's "everything at once" is the attack-surface and over-scope trap already hit with autopilot.

---

## Unresolved Questions

1. **Bug feed source and shape?** Jira / doc / Crisp / ClickHouse? Decides ingestion (poll vs read).
2. **Supervisor model:** Claude (recommended for reasoning) or Gemini (your stated default for features)? Affects SDK choice.
3. **Visual repro at scale:** PageFly has thousands of variant pages and CSS-in-JS theming. Snapshot baseline strategy (which pages, what viewport, how to avoid baseline bloat)?
4. **Smart Cart overlaps:** intentional layered badges will trip VLM false-overlap detection. Per-component rubric exceptions needed; how many components?
5. **GPT-4o vs Gemini for PageFly UIs:** spatial vs semantic strengths differ; needs an empirical bake-off on your asset set.
6. **A-anchor / ContextEcho specifics** are UNVERIFIED single-source; validate the exact refresh cadence empirically before relying on numbers.
7. **Autonomy authority:** what is 420-ent allowed to do without you (open PR? merge to dev? deploy)? This is governance, not capability.

---

## References

### Harness abstraction & protocols
- [Agent Client Protocol (ACP)](https://agentclientprotocol.com/get-started/introduction) · [Zed ACP](https://zed.dev/acp) · [ACP Registry](https://zed.dev/blog/acp-registry)
- [Claude Code headless / SDK](https://code.claude.com/docs/en/headless) · [Codex non-interactive](https://developers.openai.com/codex/noninteractive) · [OpenCode server](https://opencode.ai/docs/server/) · [Aider scripting](https://aider.chat/docs/scripting.html)
- [MCP](https://modelcontextprotocol.io) · [A2A](https://a2a-protocol.org/latest/) · [Harness engineering — Martin Fowler](https://martinfowler.com/articles/harness-engineering.html) · [HarnessForge](https://github.com/jcaiagent7143-ui/harnessforge)

### Model routing
- [LiteLLM](https://github.com/BerriAI/litellm) · [OpenRouter](https://openrouter.ai) · [RouteLLM (LMSYS)](https://github.com/lm-sys/RouteLLM) · [Langfuse](https://langfuse.com) · [Helicone](https://helicone.ai)

### Visual bug VLM
- [Exploring VLMs for Visual Bugs](https://arxiv.org/pdf/2501.09236) · [OmniParser](https://github.com/microsoft/OmniParser) · [Ferret-UI](https://arxiv.org/pdf/2404.05719) · [browser-use](https://github.com/browser-use/browser-use) · [Percy / visual regression](https://percy.io/blog/visual-regression-testing-tools)

### Persona / second brain
- [mem0](https://github.com/mem0ai/mem0) · [Letta / MemGPT](https://docs.letta.com/concepts/memgpt/) · [Agent memory frameworks 2026 (Atlan)](https://atlan.com/know/best-ai-agent-memory-frameworks-2026/) · Simon Willison (ground retrieval, refuse-by-default)

### Autonomy / HITL / scope
- [Ralph Wiggum loop — Geoffrey Huntley](https://devinterrupted.substack.com/p/inventing-the-ralph-wiggum-loop-creator) · [Agentic Coding Recommendations — Armin Ronacher](https://lucumr.pocoo.org/2025/6/12/agentic-coding/) · [LangGraph interrupts (HITL)](https://www.langchain.com/blog/making-it-easier-to-build-human-in-the-loop-agents-with-interrupt) · [Agentic Coding in 2026 — Sourcegraph](https://sourcegraph.com/blog/agentic-coding) · [OWASP Top 10 Agentic 2026](https://goteleport.com/blog/owasp-top-10-agentic-applications/) · [Why Multi-Agent Systems Fail](https://futureagi.substack.com/p/why-do-multi-agent-llm-systems-fail)

### Cost, learning, operator agents (2026-06-19 addendum)
- [Agent SDK with your Claude plan (auth/billing)](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) · [API rate limits](https://platform.claude.com/docs/en/api/rate-limits) · [claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) · [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)
- [Reflexion: verbal reinforcement learning](https://arxiv.org/html/2303.11366) · [Experiential reflective learning for self-improving agents](https://arxiv.org/html/2603.24639) · [Self-evolving agents via experience-driven lifelong learning](https://arxiv.org/pdf/2508.19005) · [Agent Memory survey / paper list](https://github.com/Shichun-Liu/Agent-Memory-Paper-List)
- [OpenClaw (GitHub)](https://github.com/openclaw/openclaw) · [What OpenClaw reveals about agentic AI security risks (IBM X-Force)](https://www.ibm.com/think/x-force/what-openclaw-reveals-about-agentic-ai-security-risks)

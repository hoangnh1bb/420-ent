# Research Report: 420-ent Tech Stack and Foundation Decision (Fork vs Build)

> Conducted: 2026-06-19 (Asia/Saigon)
> Method: 4 parallel researcher agents (personal-agent foundations, Claude-Code orchestrators + subscription reuse, brain/memory frameworks, dev-agent engines), WebSearch + WebFetch, forum-focused. Gemini CLI not used (unreliable free quota).
> Companion: `research-260613-420-ent-master-architecture.md` (the why + subsystem design). This report answers: what do we FORK / REUSE, what is the full stack, and how does it run day to day.

## Table of Contents
1. [Executive Decision](#executive-decision)
2. [Data-Quality Caveat (read first)](#data-quality-caveat-read-first)
3. [What We Actually Do With the Claude Agent SDK](#what-we-actually-do-with-the-claude-agent-sdk)
4. [Fork / Reuse / Avoid Verdicts](#fork--reuse--avoid-verdicts)
5. [Subscription Reuse Verdict](#subscription-reuse-verdict)
6. [Proposed Full Tech Stack](#proposed-full-tech-stack)
7. [Architecture (how it looks)](#architecture-how-it-looks)
8. [How It Works Day to Day](#how-it-works-day-to-day)
9. [Phased Build on This Foundation](#phased-build-on-this-foundation)
10. [Unresolved Questions](#unresolved-questions)
11. [References](#references)

---

## Executive Decision

**Do not fork a big agent codebase, and do not build from scratch. Build a thin brain on the Claude Agent SDK, and harvest PATTERNS (not codebases) from gptme and OpenClaw.**

The reasoning that resolves the whole "fork vs scratch" anxiety: the hard part you fear building from scratch (the coding agent loop, tool execution, context management, permissions) **already exists and is free: it is the Claude Agent SDK, which is literally Claude Code as a library.** Forking SWE-agent, OpenHands, ccswarm, or gptme means adopting a SECOND agent engine that you then fight against and rip apart for weeks. The SDK already gives the engine. What does not exist off the shelf is the part that is uniquely yours: the persona, the authority gates, the learning loop, the daily ops. That part is small (hundreds of lines) and must be custom anyway, because it encodes you.

So:
- **Engine (the coding worker):** Claude Agent SDK. Reuse, do not fork.
- **Brain (supervisor + persona + authority):** thin custom Python on the SDK permission hooks. Build.
- **Memory / learning:** filesystem + git first (your existing `MEMORY.md` / `.claude/skills` pattern), Mem0 later if retrieval at scale demands it. Reuse + thin build.
- **Multi-model (vision):** LiteLLM. Reuse.
- **Visual bug loop:** Playwright + VLM. Reuse.
- **Daily ops:** cron + a ledger file. Build (tiny).
- **Patterns to study, not fork:** gptme (git-memory + skills + persistent personal-agent shell), OpenClaw (always-on + messaging interface + self-skill-writing).

This is less effort than forking (you skip ripping apart someone's runtime) and far less risk than scratch (the engine is done).

---

## CORRECTION 2026-06-20: Codeman is in, and the stack is TypeScript

Two reversals after verifying Codeman's actual architecture and re-weighing language choice. These override the relevant rows below.

**1. Codeman is a legitimate foundation, not a sidelined dashboard.** From its repo (confidence: high on mechanism, medium-high on exact endpoint names, verify against source before coding):
- Runs the REAL Claude Code CLI in **tmux** and is **always self-hosted** (local dashboard, no cloud).
- Exposes a **REST API** (send prompt, SSE event stream, WebSocket terminal for output), an **Orchestrator API**, and respawn config. So an external brain CAN drive it programmatically. Exact route names (e.g. `/api/sessions/:id/input`, `/api/orchestrator/*`) must be confirmed by reading the actual source.
- **Multi-CLI** (Claude Code, OpenCode, Codex) = the "master of harnesses" requirement.
- TypeScript.

**AUTH CORRECTION (2026-06-20, fixes a prior overstatement):** Codeman does NOT handle auth and does NOT inherently use a subscription. Its own docs say it only manages CLI sessions; the user configures each CLI's credentials. So subscription-vs-API-key is a config choice of the underlying `claude` CLI, independent of Codeman and independent of self-hosting/self-building:
- CLI configured with an **Anthropic API key** -> metered, ToS-clean. (Then Codeman's value is visibility + multi-harness, NOT cost; same token cost as the SDK.)
- CLI logged into a **Max account** -> subscription, flat cost, but ToS gray zone.
- Forking/self-building Codeman does NOT make subscription-automation ToS-clean. The ToS restriction is about the auth method, not who wrote the tool.

Revised mechanism: **420-ent brain -> Codeman REST API -> real Claude Code session in tmux.** Authority is enforced by **Claude Code's own `settings.json` PreToolUse hooks** inside the CLI session (deterministic deny of merge/deploy/protected-push + structured event logs the brain reads), so authority does not depend on scraping the TUI. (Confidence medium-high: hooks definitely run in the CLI; confirm the exact deny/log contract against current docs.) The SDK is the clean-but-metered fallback.

Caveats: Codeman is pre-1.0 (v0.9.x), churny, `curl|bash` install (pin/fork a version). Low lock-in (core is `tmux send-keys`/`capture-pane`, replicable in ~hundreds of lines if it breaks).

**2. Language: TypeScript, not Python.** Codeman (TS), Claude Code (TS), the PageFly monorepo (TS), the existing hooks (Node `.cjs`), the Claude Agent SDK TS, and Playwright (TS-native) all align. Python-only memory/ML libs (Mem0, LiteLLM) are HTTP-accessible from TS (LiteLLM proxy) or deferrable (start with git/files). Matching the existing stack wins on KISS + DRY. Stack tables below should be read as TypeScript.

---

## Data-Quality Caveat (read first)

**CORRECTED 2026-06-20** after direct verification:
- **Hermes Agent is REAL and highly relevant** (I wrongly flagged it as a likely hallucination). `hermes-agent.org`, by **Nous Research**, MIT, released Feb 25 2026, ~175K stars in <4 months. Self-hosted, model-agnostic (400+ models, Ollama/vLLM/llama.cpp, any OpenAI-compatible endpoint), **persistent memory**, **self-improvement (writes a reusable skill after each complex task)**, messaging interface, runs code + manages files. This is almost exactly the 420-ent "second brain" shell, so it is a TOP reuse candidate, not a dismissed one.
- **OpenClaw figures were roughly right** (I over-corrected). Real: `github.com/openclaw/openclaw`, by Peter Steinberger (now at OpenAI), ~370K stars, formerly Warelay -> Moltbot -> OpenClaw. The surviving real concern is **security/attack surface** (documented secret-leak incidents), critical because 420-ent touches a production Shopify repo + creds. The "470 CVEs / Gen-Verse-OpenClaw-RL" specifics remain unverified, but the project and scale are real.
- ccswarm/ruflo line/tool counts: still unverified.

What IS reliable: subscription automation is a ToS gray zone; Mem0 is the decoupled memory choice; the foundation question is genuinely a fork-in-the-road (see below), NOT a settled "thin build only."

### FORK-IN-THE-ROAD (added 2026-06-20)

Two legitimate foundations; earlier report was biased toward Path A:
- **Path A: thin build on Claude Agent SDK / Codeman.** Max control, coding-specialized day one, but you build memory + learning + skill-writing + messaging yourself (~60% exists in repo patterns).
- **Path B: fork Hermes Agent as the shell, plug Codeman/Claude Code in as the coding worker.** Reuse persistent memory + self-improvement/skill-writing + messaging + multi-model routing + always-on FOR FREE (the highest-effort subsystems). ADD: coding specialization, authority gates, bug->fix->verify loop, Codeman/Claude-Code integration, and SECURITY HARDENING (mandatory before touching Shopify).

Recommendation: **evaluate Path B / Hermes seriously before defaulting to Path A**, because Hermes already solves the parts the operator cares most about. Do NOT fork blind: first review Hermes' code-execution/sandbox model, memory + skill internals, ease of bolting on hard authority gates and a Claude-Code-via-Codeman worker, and real attack surface (~1 day). Then decide.

---

## What We Actually Do With the Claude Agent SDK

Concretely, the SDK is **the coding worker that 420-ent drives**, and 420-ent is the "you" that drives it. Mechanics (verified earlier):

- 420-ent (Python) opens an SDK session and holds it multi-turn (`resume`/`continue`), context retained, exactly like your chat with Claude Code.
- For every tool the worker wants to run, the SDK fires the **`PreToolUse` / `canUseTool` hook**. This hook is where 420-ent's **persona and authority live as code**: allow / deny / modify, plus scope and root-cause gates.
- 420-ent sends follow-ups ("reproduce first, then tell me the root cause before editing"), reads streamed results, and decides next step.
- On completion, 420-ent runs verification (tests, Playwright + VLM), reflects, and writes an episodic log entry.

The SDK is the hands and the coding skill. 420-ent is the judgment. You are not rebuilding Claude Code; you are putting your brain in the driver seat of it.

---

## Fork / Reuse / Avoid Verdicts

| Candidate | Role it would fill | Verdict | Why |
| --- | --- | --- | --- |
| **Claude Agent SDK** | Coding worker engine | **REUSE (core)** | It is Claude Code as a library. Native tools, permission hooks, session persist. Do not reinvent. |
| **gptme** (MIT, ~3-5K stars) | Personal-agent shell: git memory + skills + persistence | **BORROW PATTERNS** (fork only if you want the shell prebuilt) | Closest existing "second brain shell." Its memory/skills design ~ your existing `.claude/`. Forking adds a second loop; harvest the design instead. |
| **OpenClaw** | Always-on personal agent | **AVOID as base; borrow patterns** | General-purpose, large attack surface, security-flagged. Borrow: self-skill-writing, long-term memory, messaging interface, always-on cron. Never hand it Shopify creds. |
| **SWE-agent** (MIT) | Bug to fix to verify engine | **AVOID as base (redundant)** | Test-driven and clean, but it is a separate engine. The SDK already gives the loop; forking SWE-agent = second engine to maintain. |
| **OpenHands** (MIT) | Dev-agent platform + Docker sandbox | **AVOID as base; revisit for sandbox** | Production-grade but over-engineered for a solo bug loop. Only relevant if you need hardened sandboxing of untrusted code. |
| **ccswarm** (Rust, MIT) | Session control + worktree isolation | **AVOID as base** | Rust breaks an otherwise-Python stack. Worktree isolation is reusable as an idea, not a dependency. |
| **LangGraph** | Supervisor orchestration | **DEFER** | Over-engineered for solo. Adopt only if you need durable multi-day resumable state with time-travel. |
| **Aider** | Coding engine | **AVOID** | Human-in-the-loop by design; headless test-verify unreliable. Wrong shape. |
| **Mem0** (Apache-2) | Long-term memory store | **REUSE (later)** | Decoupled, framework-agnostic. Add when filesystem memory stops scaling. Build the human promotion gate yourself. |
| **LiteLLM** | Multi-model routing | **REUSE** | Declarative task to model (vision to GPT/Gemini, code to Claude). |
| **Playwright** | Visual repro + screenshots | **REUSE** | Real programmatic browser. Not desktop computer-use. |

---

## Subscription Reuse Verdict

The honest, risk-first answer:

- **The Agent SDK cannot use your Max subscription.** Automated SDK use requires a metered API key (Anthropic Feb 2026 policy).
- **The only subscription-exempt path is the official `claude` CLI itself.** Running it headless (`claude -p` or driving the real CLI via tmux/pty) uses your Max plan. Automating it (cron/CI/puppeteering) is a **ToS gray zone**: not clearly allowed, enforcement exists, low detection risk for quiet personal single-account use, real ban risk for productized or high-volume use.
- **Do not productize 420-ent on subscription auth.** If it is your personal lab tool, subscription-CLI is defensible and cheap. If it becomes a product or runs heavy 24/7, pay API rates.

Cost crossover (rough, unverified specifics): subscription (flat ~$100-200/mo) wins only above a few million input tokens/month with daily loops; below that, metered API is simpler and the bill is small. For a personal all-day loop on a real codebase, expect API in the low hundreds/mo, or ride the subscription via the CLI and accept the gray zone.

**Recommendation:** v1 on metered API key (clean, reliable hooks, clearly allowed). If token cost becomes the actual bottleneck, move heavy-volume coding to the subscription-backed real `claude` CLI driven via tmux, accepting the ToS gray zone for personal use only. Keep the brain decoupled from the auth path so you can switch.

---

## Proposed Full Tech Stack

Single language: **Python** (keeps SDK, gptme patterns, Mem0, LiteLLM, Playwright coherent).

| Concern | Choice | Reuse/Build |
| --- | --- | --- |
| Coding worker engine | **Claude Agent SDK (Python)** | Reuse |
| Supervisor / brain loop | **Thin custom Python** (~hundreds of lines) | Build |
| Authority + persona gates | **SDK `PreToolUse`/`canUseTool` hook** + rule files | Build on reuse |
| Persona (taste, rules) | Markdown rule files (your `.claude/rules/` pattern) | Reuse |
| Episodic memory | **Git-tracked files / JSONL** (ledger + transcripts) | Build (tiny) |
| Semantic memory (lessons) | Markdown (your `MEMORY.md` pattern) -> **Mem0** at scale | Reuse + defer |
| Procedural memory (skills) | Self-written skill files (your `.claude/skills/` pattern; gptme-style) | Reuse pattern |
| Learning loop | Reflexion pattern (reflect -> draft lesson -> human promote) | Build (~100 lines) |
| Multi-model routing | **LiteLLM** YAML (vision -> GPT-4o/Gemini, code -> Claude) | Reuse |
| Visual bug loop | **Playwright** + VLM (GPT-4o/Gemini) + Set-of-Mark + design rubric JSON | Reuse |
| Browser/repro | **Playwright MCP** / chrome-devtools MCP | Reuse |
| Daily ops | **cron** + append-only ledger file + wrap/brief agents | Build (tiny) |
| Notifications / interface | Messaging channel (Telegram/Slack) for briefing | Build (borrow OpenClaw pattern) |
| Observability | **Helicone** (cost) + optional **Langfuse** (traces) | Reuse |
| Subscription path (optional) | real `claude` CLI via tmux/pty (libtmux/pexpect) | Reuse (gray ToS) |
| Other harnesses (later) | Codex `exec`, OpenCode HTTP, via the same adapter / tmux | Defer |

---

## Architecture (how it looks)

```
                          YOU (operator)
              channel: Telegram/Slack  ^   ^ batched lesson approvals + PR reviews
                                       |   |
   +-----------------------------------+---+-------------------------------------+
   |                         420-ent BRAIN  (thin Python)                        |
   |  persona/ rules + identity   |  reflect+promote (learning)  |  gate policy  |
   |  A-anchor refresh            |  retrieve relevant lessons   |  scope/auth   |
   +---------+--------------------+-----------------+------------+---------------+
             |                                      |
   bug feed (Jira/doc/Crisp)              MODEL ROUTER (LiteLLM)
             |                            code->Claude  vision->GPT/Gemini
             v                                      |
   +---------------------------+        +-----------------------------+
   |  Claude Agent SDK SESSION |<-------|  worker prompts + approvals |
   |  (the coding worker)      |        +-----------------------------+
   |  tools: read/edit/bash/   |
   |  test/screenshot          |   PreToolUse hook = AUTHORITY:
   |  CANNOT merge/deploy       |   allow read/edit-in-scope/test/commit/gh pr create
   +-----------+---------------+   deny merge/push-protected/force/deploy/rm/plans/
               |                   escalate ambiguous or over-budget
               v
   +-------------------------------------------------+
   |  VERIFY:  tests + repro                          |
   |  visual:  Playwright screenshot -> VLM vs rubric |
   +-----------+-------------------------------------+
               |  pass -> open PR (NOT merge) -> you review
               v
   MEMORY (filesystem, git):  episodic log  +  lessons (human-promoted)  +  skills
               ^
   DAILY OPS (cron):  end-of-day digest  +  morning briefing  <- reads ledger + git + PRs
```

Everything stateful lives on the filesystem (git), so the brain is stateless and any run rebuilds from files. Each block is swappable behind an interface (engine, router, memory, channel).

---

## How It Works Day to Day

1. **Morning briefing** (cron): 420-ent reads yesterday's ledger + open PRs + failed runs, messages you what to check today and what it plans to pick up.
2. **Pick a bug**: pulls one item from the bug feed, applies your scope contract (one bounded task).
3. **Drive Claude Code** (SDK session): "reproduce bug X." The worker reads code, runs tests, screenshots. Every tool call hits the authority hook; trivial reads auto-approve, a `git merge` is auto-denied, an ambiguous call pings you.
4. **Root-cause gate**: 420-ent refuses to let the worker patch until it states the cause. No workaround.
5. **Fix + verify**: smallest diff; rerun tests; for visual bugs, Playwright + VLM judge against your design rubric.
6. **Open PR, not merge**: 420-ent commits to a feature branch and opens a PR. You review and merge. That is the authority line you set.
7. **Reflect + log**: writes an episodic entry (what worked, what failed, hallucination caught) tied to the outcome signal (tests passed? you approved the PR?).
8. **End-of-day wrap** (cron): digest of done / not done / failed / remind-tomorrow / check-next-day, plus a short queue of **lesson drafts** for you to approve. Approved lessons become durable rules that feed tomorrow. That batched approval is what keeps it "you."

This is "the agent working like normal": it sits in its own session, understands the task and the project context (via your rules + retrieved lessons), uses Claude Code as an expert tool, stays in its lane (authority hook), and gets a little better each day under your curation.

---

## Phased Build on This Foundation

| Phase | Deliverable | Foundation used | Effort (agent-team) |
| --- | --- | --- | --- |
| **P0** | Thin brain drives one SDK session on one real bug; authority hook enforces "open PR not merge"; writes first episodic log | Claude Agent SDK + ~300 lines | ~1-2 days |
| **P1** | Reflexion loop + lesson-promotion gate (end-of-day approval); persona rules loaded + A-anchor | files/git + ~150 lines | ~2-3 days |
| **P2** | Multi-model routing (vision to GPT/Gemini) | LiteLLM | ~1-2 days |
| **P3** | Visual bug loop (Playwright + VLM + rubric + Set-of-Mark) | Playwright + VLM | ~3-5 days |
| **P4** | Daily ops (ledger + cron digest + morning briefing + channel) | cron + files + Telegram/Slack | ~2-3 days |
| **P5 (opt)** | Subscription-backed CLI path for heavy volume; second harness | tmux/pty; Codex/OpenCode adapter | gated on need |

Each phase ships standalone value. Stop whenever it is "enough." Estimates are agent-team sized, not human-week (per operator preference).

---

## Unresolved Questions

1. **Fork gptme for the shell, or stay thin on the SDK?** Recommendation: stay thin first; only fork gptme if you want its git-memory + skills shell prebuilt and accept maintaining a second loop. Decide after P1.
2. **Auth path for v1:** metered API key (recommended, clean) vs subscription-CLI (cheap, gray ToS). Pick based on expected volume.
3. **Bug feed source/shape** still unspecified (Jira / doc / Crisp). Blocks P0 ingestion.
4. **Supervisor model:** Claude (reasoning) vs Gemini (your stated default). Affects whether the brain itself is SDK-driven or LiteLLM-driven.
5. **Verify the suspicious figures** (OpenClaw repo/CVEs, Hermes identity) before citing them anywhere.
6. **Sandbox:** does 420-ent run against your real working tree, or an isolated git worktree per task (safer, recommended)?
7. **Memory migration trigger:** when do files stop scaling and Mem0 earns its place? Define a concrete signal (e.g. lesson count, retrieval miss rate).

---

## References

### Foundations / personal agents
- [gptme](https://github.com/gptme/gptme) (MIT) · [OpenClaw](https://github.com/openclaw/openclaw) + [IBM X-Force security note](https://www.ibm.com/think/x-force/what-openclaw-reveals-about-agentic-ai-security-risks) · [Khoj](https://github.com/khoj-ai/khoj) (AGPL, note copyleft)

### Orchestrators / subscription
- [ccswarm](https://github.com/nwiizo/ccswarm) · [ruflo/claude-flow](https://github.com/ruvnet/ruflo) · [Codeman](https://github.com/Ark0N/Codeman) · [Anthropic third-party access clarification (Feb 2026)](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access/) · [Run Claude Code headless](https://medium.com/@nimeshka/how-to-run-the-claude-code-cli-completely-headless-without-paying-for-api-keys-e04a72559f0f)

### Brain / memory
- [Claude Agent SDK sessions](https://platform.claude.com/docs/en/agent-sdk/sessions) · [permissions](https://code.claude.com/docs/en/agent-sdk/permissions) · [Mem0](https://github.com/mem0ai/mem0) · [Letta](https://github.com/letta-ai/letta) · [LiteLLM](https://github.com/BerriAI/litellm) · [Reflexion](https://arxiv.org/html/2303.11366)

### Dev-agent engines
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) · [OpenHands](https://github.com/OpenHands/openhands) · [Aider](https://github.com/Aider-AI/aider) · [Goose](https://github.com/block/goose)

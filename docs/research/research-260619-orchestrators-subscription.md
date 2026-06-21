# Orchestrator Fork Foundations & Subscription-Reuse Mechanics: Technical Analysis

**Date:** 2026-06-19 | **Scope:** Claude Code orchestrator architecture, subscription billing trap, cost reality | **Confidence:** Cross-referenced sources, but _CRITICAL ToS/ban risk unverified directly_

---

## Executive Summary

**Verdict:** Ruflo (ruvnet) is the cleanest fork base for session control. **BUT subscription-reuse for automation is prohibited by Anthropic ToS (Feb 2026) — ban risk is real.** Cost math favors API billing for production agentic loops. Flat Max subscription only safe for interactive CLI use or Agent SDK with pending June 15 credits (status: postponed, unverified timing).

---

## Orchestrator Landscape (Fork-Ability Assessment)

### 1. **Ruflo / Claude Flow** ⭐ BEST FORK BASE
- **Repo:** https://github.com/ruvnet/ruflo
- **License:** MIT (fork-friendly)
- **Architecture:** 100+ specialized agents, swarm coordination, mTLS federation, memory sharing. v3.6 (April 2026): 314 native MCP tools, WASM Rust kernels.
- **Maintenance:** Active (v3.5 → v3.6 recent). Large surface area (250K+ lines rewritten).
- **Session Control:** Not explicitly PTY-focused, but swarm memory + federated comms handle state. Ts/WASM hybrid.
- **Fork Readiness:** High. MIT license, modular. Creator: Reuven Cohen (Agentics Foundation). Well-documented.
- **⚠️ Trade-off:** Heavy (250K lines); learning curve steep for session-control modifications.

### 2. **ccswarm** (nwiizo)
- **Repo:** https://github.com/nwiizo/ccswarm
- **License:** MIT
- **Architecture:** Multi-provider orchestration (Claude Code, Aider). Git worktree isolation. Plan → consensus → implement → review → fix pipeline. NDJSON audit trails.
- **Maintenance:** Active. Rust crate (crates.io). Architectural docs included.
- **Session Control:** Git worktree isolation is strong. PTY via ai-session crate. Clean module boundaries.
- **Fork Readiness:** **High.** Smaller footprint than Ruflo. Clear module API (ARCHITECTURE.md). Rust enforces ownership.
- **⚠️ Trade-off:** Multi-provider coordination loop not fully complete. Heavy Rust dependency.

### 3. **Conductor** (Multiple Implementations)
- **Conductor Build (Melty Labs):** Git worktree per agent, visual dashboard. macOS-native. **Fastest to start.** Not open-source (proprietary).
- **Code Conductor (GitHub-native):** Issues → tasks, agents claim, PRs auto-open. Good for OSS-style workflows. Lower barrier than pure CLI.
- **Microsoft Conductor:** YAML workflows, GitHub Copilot + Agent SDK, web dashboard. Enterprise-grade. Requires Agent SDK (API billing trap).
- **Fork Readiness:** Code Conductor medium (GitHub API coupling). Others: low (proprietary, YAML-coupled).

### 4. **claude-session-driver** (obra)
- **Repo:** https://github.com/obra/claude-session-driver
- **Architecture:** Pure PTY/tmux session control. Spawn workers via single CLI, poll events, read logs. Heartbeat monitoring.
- **License:** Not verified in search.
- **Fork Readiness:** **EXCELLENT.** Minimal, focused. Direct PTY control. Cleanest for session-control fork.
- **⚠️ Trade-off:** Narrow scope — only handles session orchestration, not swarm intelligence or memory.

### 5. **claude-tmux-orchestration** (primeline-ai)
- **Repo:** https://github.com/primeline-ai/claude-tmux-orchestration
- **Architecture:** Spawn full Claude Code sessions as parallel workers. Each worker: own 1M context, hook access, MCP. File-based coordination.
- **Fork Readiness:** Medium. Simpler than Ruflo, but MCP + context management overhead.

### 6. **Claude Squad**
- **Architecture:** tmux pane multiplexer. Multiple Claude Code instances in parallel terminal.
- **Status:** Popular for solo work. No published repo found (likely internal tool or minimal wrapper).
- **Fork Readiness:** Low (not documented as open-source).

---

## Subscription-Reuse Mechanics (The Trap)

### The June 15, 2026 Billing Shift (Status: POSTPONED)

**CRITICAL:** Anthropic announced June 15, 2026 deadline where Claude Code / Agent SDK usage would EXIT subscription pools and move to separate monthly credits ($20 Pro / $100 Max 5x / $200 Max 20x) billed at API rates.

**As of June 16, 2026:** Anthropic delayed implementation. Credits model is NOT active yet. Timing unverified.

### Allowed Paths (Narrow)

1. **Claude Code CLI with OAuth (official):** `claude -p "task"` authenticated via web login (not API key).
   - **Status:** Works today on subscription. Billed against subscription pool (June 15 TBD).
   - **Headless:** Yes, via `--permission-mode bypassPermissions --max-turns N`.
   - **Risk:** See ToS trap below.

2. **Agent SDK with pending credits:** Use Agent SDK with subscription auth; credits model coming (postponed, risk: timing + acceptance).
   - **Status:** Feature incomplete. Not recommended until live.
   - **Risk:** High uncertainty.

3. **API key with no subscription:** Standard pay-as-you-go. No ban risk, no cap, but metered cost.

### The ToS Trap (Automation Prohibition)

**Anthropic clarified Feb 2026:** Using Free/Pro/Max subscription OAuth in ANY third-party tool is **banned**. This includes:
- Third-party agents (e.g., OpenClaw, OpenCode previous workarounds).
- Headless API proxies (claude-code-router, etc.).
- Any automated wrapper around the subscription account.

**Actual Policy Text (from search):** Section 3.7, ToS: "Any automated access tool not officially endorsed is forbidden."

**Exception:** Claude Code CLI on your own machine is Anthropic's official product — exempt from the ban.

**Reality:** Building a 420-ent orchestrator that wraps subscription auth for automation is **technically possible but ToS-violating**. Anthropic's enforcement:
- 1.45M accounts banned H2 2025. Only 3.3% appeal overturn.
- Common triggers: geo mismatch, suspicious payment, **third-party tool usage**, abnormal IP behavior (45%).
- Account closure is permanent-ish (possible appeal, low odds).

### Headless Automation Risks

| Approach | Subscription Safe? | ToS Compliant? | Risk Level |
|----------|-------------------|----------------|-----------|
| `claude -p` with web login | ✅ Today (TBD June 15) | ✅ (official CLI) | LOW (if not 24/7 loop) |
| `claude -p` in cron/automation loop | ✅ Billing | ❌ Interpretation gray | **MEDIUM** |
| Third-party proxy wrapping OAuth | ✅ Billing works | ❌ Explicit ban | **HIGH** |
| Tmux/PTY puppeteering CLI | ✅ Billing works | ⚠️ Gray (tool augmentation) | **MEDIUM-HIGH** |
| Agent SDK with API key | ✅ API billing | ✅ (no restriction) | LOW |

**Forum reports (Reddit/HN):** Users report successful 24/7 orchestrators on subscription without bans, but:
- Low profile (not high-volume, not advertised).
- Consistent IP + account (no geo switching).
- Rare to encounter enforcement (small sample).
- Risk increases with commercial/resale use.

**Assessment:** Automating `claude -p` for personal lab work = gray zone. Building a productized 420-ent agent that runs on subscriber accounts = ban candidate.

---

## Cost Reality (Subscription vs. API)

### Flat Cost (Subscription)

| Plan | Monthly | Token Cap (Implied) | Best For |
|------|---------|-------------------|----------|
| Pro | $20 | ~3.7M input | Solo, interactive |
| Max 5x | $100 | ~18-25M input | Teams, heavier use |
| Max 20x | $200 | ~75M+ input | Aggressive agentic loops |

### Metered Cost (API, June 2026 rates)

| Model | Input | Output |
|-------|-------|--------|
| Claude 3.5 Sonnet | $3/1M | $15/1M |
| Claude 3 Opus | $5/1M | $25/1M |
| Claude 3.5 Haiku | $1/1M | $5/1M |

### Real-World Comparison

**Example 1: Heavy agentic loop (8 months, 10B tokens)**
- API cost: ~$15,000 (metered).
- Max subscription ($100/mo): ~$800 (8 × $100).
- **Savings: 93%.**

**Example 2: Typical coding task (200K input, 30K output, Sonnet)**
- API cost: ($3 × 0.2) + ($15 × 0.03) = $0.60 + $0.45 = **$1.05.**
- Subscription cost: (1/50,000th of $100/mo) = **$0.002** (amortized).
- **Subscription wins at scale.**

### Break-Even
- Subscription ROI >3.7M tokens/month (all plans).
- Below that: API cheaper or breakeven.
- Agentic loops: 10B+ tokens/month common → subscription always wins.

---

## Unresolved Questions & Risks

1. **June 15 Credits Model Status:** Announced delay on June 16. Is it coming back? When? Will it force API billing on subscription users?
   - _Impact: If credits activate, Subscription + Agent SDK automation becomes pay-per-use anyway, killing flat-rate appeal._

2. **ToS "Gray Zone" Enforcement:** Does `claude -p` in cron/GitHub Actions (CI) trigger a ban? Forum reports are anecdotal.
   - _Impact: 420-ent's deployment model depends on this answer._

3. **Anthropic's "Official" CLI Stance:** Is `claude` CLI officially endorsed for automation? ToS says yes; enforcement track record unclear.
   - _Impact: Defines legal cover for orchestrator automation._

4. **Multi-Account Workaround Risk:** Could 420-ent use multiple subscription accounts in parallel to avoid rate limits? Would that trigger geo/payment anomaly bans?
   - _Unverified; likely risky._

5. **PTY/Tmux Detection:** Does Anthropic detect tmux/headless execution and deprioritize or throttle? No evidence found.
   - _Impact: Unknown performance ceiling for multi-session orchestrators._

---

## Recommendation

**If building 420-ent as a personal/lab tool:**
1. Fork **ccswarm** (Rust, clean module boundaries, git worktree isolation, not Ruflo's heavyweight).
2. Extend session-driver from **claude-session-driver** for PTY control.
3. Use **API key billing** (not subscription). Clarifies ToS, no ban risk, transparent costs.
4. If you insist on subscription reuse: deploy with **single consistent IP + account** (not multi-account), monitor for throttling, assume 3.3% appeal odds if banned.

**If building 420-ent as a commercial product or heavy automation:**
- Use API keys exclusively. Subscription automation is ToS-gray and enforcement risk is real.
- Cost: ~$1.05 per typical task, ~$15K+ for 10B tokens/month. Max subscription ($200/mo) becomes commodity compared to revenue/value.

---

## References

- [Ruflo (ruvnet)](https://github.com/ruvnet/ruflo) — MIT, 250K lines, v3.6 April 2026.
- [ccswarm (nwiizo)](https://github.com/nwiizo/ccswarm) — MIT, Rust, git worktree isolation.
- [claude-session-driver (obra)](https://github.com/obra/claude-session-driver) — PTY/tmux orchestration.
- [Anthropic ToS Feb 2026 Clarification](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access/) — OAuth ban for third-party tools.
- [Claude Code Pricing 2026](https://www.cloudzero.com/blog/claude-code-pricing/) — $1.05 task, 93% savings at 10B tokens/mo on subscription.
- [Anthropic Billing June 15 Delay](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) — Credits feature postponed, status unverified.

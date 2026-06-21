# Research: Agent Orchestration & Memory Frameworks for 420-ent
**Date:** 2026-06-19 | **Author:** Researcher | **Status:** DONE

---

## Executive Summary

For a solo-dev 420-ent meta-agent architecture, **hand-rolling the supervisor loop is better than LangGraph**, paired with **Letta (Mem0 for episodic only) for production-grade memory**. Reflexion is implementable as a thin pattern on top of Letta's archival store. Integration with Claude Agent SDK is cleanest via CLI-native orchestration (gptme pattern) rather than framework middleware.

---

## Part 1: Orchestration Loop Verdict

### Option 1: LangGraph (Full Framework)
**Upstream:** LangChain | **License:** MIT | **GitHub:** langchain-ai/langgraph | **Activity:** Mainline (daily commits)

**Strengths:**
- Graph-based state machine with checkpointing across interruptions
- Full observability via LangSmith
- Solves: complex branching, backtracking, long-lived workflows

**Fatal Flaws for 420-ent:**
- 2-3 week ramp for solo dev (documented in Lindy benchmarks)
- Requires upfront architectural thinking; not "prototypable"
- Maintenance cost grows with graph complexity; callbacks, state schemas, cycle handling
- Tightly couples supervisor loop to LangChain dependency tree
- API breaking changes on 6-8 week cycles (deprecation notices in 2026)

**Verdict:** REJECT. Overkill for a single coding worker + approval gate supervisor.

---

### Option 2: Pydantic AI (Type-Safe, Lightweight)
**Upstream:** Pydantic | **License:** MIT | **GitHub:** pydantic/pydantic-ai | **Activity:** Active (bi-weekly releases)

**Strengths:**
- FastAPI-style DX; Python type hints for structure
- Structured output validation (compliance-friendly)
- No learning curve if you know Pydantic

**Critical Gap:**
- No multi-agent orchestration primitives (no supervisor, no context isolation, no approval gates)
- Designed for single-agent workflows, not meta-agents
- State management left to you

**Verdict:** REJECT for meta-agent. Better as a **worker runtime** if you hand-roll the loop.

---

### Option 3: gptme (Lightweight CLI Native)
**Upstream:** Standalone OSS | **License:** Apache 2.0 | **GitHub:** gptme/gptme | **Activity:** Active (weekly commits)

**Strengths:**
- Thin orchestration primitive (Skills, Lessons, Hooks)
- Multi-agent coordination via shared filesystem (no framework coupling)
- Persistent autonomous operation (agents run 24/7 with git memory)
- gptme pattern already used in production for agentic loops

**Fit:**
- Skills = reusable instruction bundles (no Python needed)
- Lessons = team knowledge injection (auto-fires on keywords)
- Hooks = lifecycle events (approval gates, memory promotion)
- Multi-agent via named agents + shared git history

**Verdict:** CONSIDER for supervisor primitives. Lightweight enough to fork if needed.

---

### Option 4: Hand-Rolled Loop (Bash + Anthropic SDK)
**Complexity:** ~300 lines Python | **Dependencies:** anthropic SDK only | **Maintenance:** 0 framework upgrade tax

**Core Idea:**
```
while True:
  user_input = stdin or filesystem
  agent_output = claude_agent_sdk(user_input)
  approve = human_gate(agent_output)
  if approve:
    apply_changeset(agent_output)
    memory.update(success_lesson)
  else:
    memory.update(failure_lesson)
```

**Strengths:**
- Trivial to debug; zero framework magic
- Full control over approval gate, memory promotion, context isolation
- No upgrade risk; Anthropic SDK is stable
- Claude Agent SDK is designed for this pattern (no middleware needed)

**Weaknesses:**
- You own: checkpointing, resumption after crash, observability
- Parallelism needs explicit thread/async management
- Requires discipline to isolate subagent context

**Verdict:** BEST OPTION. Start here. Only migrate to framework if you need (a) 5+ agents or (b) daily uptime SLA.

---

## Part 2: Memory Store Verdict

### Context: Episodic vs. Semantic
- **Episodic:** "What happened in trial N?" (full conversation history, outcomes, reflections)
- **Semantic:** "What did I learn?" (compressed rules, patterns, anti-patterns)
- **420-ent needs both:** trial history for Reflexion loop + durable learned rules

---

### Option 1: Letta (MemGPT Runtime)
**License:** Apache 2.0 | **GitHub:** letta-ai/letta | **Activity:** Active (monthly releases)

**Architecture:**
- Core memory (RAM-like, always in-context)
- Archival memory (vector store, queryable)
- Agents self-manage memory via tool calls

**Strengths:**
- Integrated agent runtime; agents actively manage their own episodic memory
- Self-editing memory (agents can delete learned bad rules)
- Reflection loop already baked in (agent reflects on past outcomes)

**Fatal Flaw for 420-ent:**
- **Vendor lock-in:** If you rewrite agent orchestration, you must rewrite entire Letta runtime too
- Cannot decouple Letta the memory store from Letta the orchestrator
- Architectural coupling makes it unsuitable if you hand-roll the loop

**Verdict:** REJECT for hand-rolled loop. Only viable if you adopt Letta as orchestrator too.

---

### Option 2: Mem0 (Memory API)
**License:** Apache 2.0 (self-hosted) / Freemium (managed) | **GitHub:** mem0ai/mem0 | **Activity:** Mainline (daily commits)

**Architecture:**
- Clean API boundary; sits between agent and vector DB
- Graph-based memory (2026 feature)
- LLM-driven fact extraction from conversations

**Strengths:**
- **Zero architectural coupling:** memory is a service layer, not a runtime
- Clean API; swap-in replacement if you migrate later
- No dependency on Mem0's orchestrator
- Works with any agent framework (hand-rolled, Claude SDK, etc.)
- Self-hosted fully open-source (no feature gating)

**Gaps:**
- No built-in promotion gate (human approval before memory commits)
- Requires you to build the lesson-extraction-then-promotion-gate layer
- Episodic + semantic must be layered on top

**Verdict:** ADOPT. Start here. It's the memory API for a hand-rolled orchestrator.

---

### Option 3: Zep (Temporal Knowledge Graph)
**License:** Apache 2.0 (open-source) + Managed | **GitHub:** getzep/zep | **Activity:** Moderate (bi-weekly releases)

**Strengths:**
- Temporal graph tracks how facts evolve over trials
- Structured business data integration
- Graph query language (not just vector similarity)

**Weaknesses:**
- Heavier deployment (needs graph DB)
- Overkill unless you have 50+ hour conversation traces
- No promotion gate built-in

**Verdict:** SKIP for 420-ent. Mem0 simpler; Zep's temporal tracking is not a blocker yet.

---

## Part 3: Reflexion (Learn-From-Outcomes Loop)

### Verdict: Hand-Built Pattern on Mem0

Reflexion is **not a framework to reuse**; it's a prompt pattern + episodic memory loop:

1. **Actor phase:** Agent writes code
2. **Evaluator phase:** Run code, observe outcome (pass/fail)
3. **Reflector phase:** LLM analyzes failure, generates insight
4. **Memory phase:** Store insight in Mem0 archival store

**Implementation:**
- Store reflections in Mem0 as semantic facts (rule-like, not raw history)
- **Promotion gate:** Human reviews top-K lessons before they're "locked in"
- **HumanEval results:** Reflexion GPT-4 → 91% vs 80% baseline (Shinn et al., 2023)

**Cost:** ~100 lines prompt engineering, 0 new frameworks.

**Verdict:** BUILD on Mem0. Don't reuse a Reflexion library (none exists as standalone yet).

---

## Part 4: Claude Agent SDK Integration

### Verdict: CLI-Native Pattern (gptme-like)

Claude Agent SDK has **no direct orchestration framework** (unlike OpenAI Agents SDK which wraps everything).

**Clearest path:**
1. Hand-rolled supervisor (Python) with Anthropic SDK
2. Spawn Claude Agent SDK sessions via `bash` (not library calls)
3. Each session gets context-isolated prompt + file scope (built into Agent SDK)
4. Supervisor waits for session-end, reads output files, approves
5. Mem0 queries feed into supervisor prompts (episodic context)

**Why this works:**
- Agent SDK is designed for CLI-native orchestration (no library overhead)
- Context isolation is automatic (each session = fresh workspace)
- No framework coupling; agent SDK is swappable later

**Verdict:** ADOPT CLI-native pattern. Don't try to import Agent SDK into a framework; call it via Bash.

---

## Synthesis: Recommended Architecture for 420-ent

```
┌─────────────────────────────────────────────┐
│  420-ent Supervisor (Hand-Rolled Loop)      │
│  - Python + Anthropic SDK (only)            │
│  - Approval gate at line 50                 │
│  - Spawns agents via bash `claude code ...` │
└──────────────┬──────────────────────────────┘
               │
        ┌──────┴───────┐
        │              │
        v              v
┌──────────────┐  ┌──────────────────────┐
│Claude Agent  │  │  Mem0 Instance       │
│ SDK Session  │  │  (Episodic + Semantic│
│   (Worker)   │  │   Memories)          │
└──────────────┘  └──────────────────────┘
        │              │
        └──────┬───────┘
               │
        ┌──────v──────────┐
        │  Git Episodic   │
        │  Memory (logs)  │
        └─────────────────┘
```

### Components

| Component | Choice | Why |
|-----------|--------|-----|
| **Loop** | Hand-rolled (300 lines) | Minimal complexity, no framework tax, full control |
| **Memory API** | Mem0 (self-hosted) | Clean API boundary, no vendor lock-in, free-tier viable |
| **Episodic store** | Git-based (conversation logs) | Free, durable, audit-friendly, human-readable |
| **Semantic store** | Mem0 archival + promotion gate | Learned rules only after human approval |
| **Reflection pattern** | Reflexion (hand-built on Mem0) | 100 lines; no library needed |
| **Agent runtime** | Claude Agent SDK (CLI) | Context isolation built-in; no framework coupling |
| **Orchestration primitives** | Fork gptme patterns (Skills, Lessons, Hooks) if needed | Filesystem-native, git-compatible |

---

## Unresolved Questions

1. **Mem0 vector DB choice:** Should 420-ent use Mem0's managed service (paid, stateless) or self-hosted (free, but requires Postgres + VectorDB)? For solo dev, managed is lower friction. For operator control, self-hosted. **Status:** Decision deferred to deployment phase.

2. **Promotion gate UX:** How many learned rules to surface to human per day? How to detect novel lessons vs. redundant reformulations? **Status:** Unresolved; may need empirical tuning after first 100 trials.

3. **Crash resumption:** Hand-rolled loop needs checkpoint file (last agent output + approval state). Should this live in git, Mem0, or local filesystem? **Status:** Local filesystem simplest; move to git if audit trail required.

---

## Sources

- [Top 11 AI Agent Frameworks (2026)](https://www.lindy.ai/blog/best-ai-agent-frameworks) — framework comparison matrix
- [LangGraph vs Lightweight Alternatives](https://agent.nexus/blog/langgraph-alternatives) — Nexus agent framework analysis
- [AI Agent Memory Systems in 2026](https://mem0.ai/blog/state-of-ai-agent-memory-2026) — Mem0 memory landscape
- [Mem0 vs Letta Comparison](https://vectorize.io/articles/mem0-vs-letta) — head-to-head memory store analysis
- [Letta (MemGPT) GitHub](https://github.com/letta-ai/letta) — active development, Apache 2.0
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://medium.com/@vikram40441/implementing-reflexion-language-agents-with-verbal-reinforcement-learning-e4cb300278b6) — core Reflexion pattern
- [gptme Documentation](https://gptme.org/docs/index.html) — lightweight CLI orchestration example
- [Atomic Agents vs LangGraph](https://blog.promptlayer.com/langgraph-vs-atomic-agents-graph-orchestration-vs-modular-control/) — minimal orchestration framework analysis
- [Claude Agent SDK Integration Patterns](https://composio.dev/content/claude-agents-sdk-vs-openai-agents-sdk-vs-google-adk/) — Claude Agent SDK composition strategy
- [Hand-Rolled Orchestration vs Frameworks](https://www.developersdigest.tech/blog/managed-agents-vs-langgraph-vs-diy-2026) — DIY orchestration cost-benefit analysis


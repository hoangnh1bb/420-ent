# DeerFlow (ByteDance): pattern brief

- Repo: https://github.com/bytedance/deer-flow | License: MIT | Language: Python 75%, TS 16% | Stars: ~71.8k (verified 2026-06-20)
- Maturity: Active production use; v2.0 ground-up rewrite (v1 on `1.x` branch). LangGraph-anchored, stable API surface.
- Surfaced where: Must-cover seed. GitHub trending (post-v2 release, May 2025). MarkTechPost/HN coverage.
- Source links: https://github.com/bytedance/deer-flow | https://www.marktechpost.com/2025/05/09/bytedance-open-sources-deerflow-a-modular-multi-agent-framework-for-deep-research-automation/

## What it is

LangGraph-based "super agent harness" for long-horizon research tasks (minutes to hours). Takes a natural-language query, generates a research plan, lets a human review/edit it, then fans out to specialized sub-agents for search, code, and report synthesis. Output is structured (report, slides, podcast script).

## Architecture summary

Five named roles wired as LangGraph nodes in a directed state machine:

```
User query
  -> Coordinator (routes/dispatches)
  -> Planner (decompose into sub-questions, produce research plan)
  -> [HITL checkpoint: user reviews/edits plan in natural language]
  -> Researcher (web search + crawl: Tavily/Brave/DuckDuckGo/Jina)
  -> Coder (optional Python REPL, analysis, citation checking)
  -> Reporter (synthesizes, emits Notion report / PPTX / podcast)
```

Each sub-agent runs in an isolated Docker sandbox with per-thread filesystem (`/uploads`, `/workspace`, `/outputs`). Lead agent fans out Researcher instances in parallel across sub-questions, then converges.

## 13-dimension extraction

1. **Context assembly**: Coordinator injects only the relevant sub-task context into each spawned agent; no shared global state between sub-agents.
2. **Tool/skill registry**: Pluggable via MCP or Python functions. Built-in: web search (Tavily/Brave/DDG/Arxiv), web crawl (Jina), Python REPL, file ops. OpenAI-compatible API for LLM selection.
3. **Permission/authority/HITL**: Explicit HITL checkpoint after plan generation. Users review, tweak via natural language, approve before execution. LangGraph checkpoints allow pause/resume at any node.
4. **Tool execution/sandbox**: AioSandboxProvider (Docker isolation) or LocalSandboxProvider (per-thread host dirs, bash disabled by default). Token usage attributed per sub-agent step.
5. **Loop control**: Supervisor convergence loop; sub-agents report structured results; lead synthesizes. No explicit iteration cap documented; relies on task decomposition bounding scope.
6. **Context management**: Three-tier: per-agent isolation, progressive summarization (completed tasks summarized to filesystem), duplicate-fact filtering on memory writes.
7. **Recovery logic**: LangGraph checkpoints enable resume after interruption. Forced-stop handled by stripping dangling tool calls. LocalSandboxProvider defaults bash off as hard safety fence.
8. **Memory**: Persistent cross-session memory (local-only, user-controlled). Duplicate-fact deduplication on apply. Session-based accumulation; no vector index mentioned (UNVERIFIED).
9. **Self-improvement/learning**: N/A; no documented self-modification or trajectory learning.
10. **Multi-agent orchestration**: Supervisor/worker via LangGraph directed graph. Lead spawns sub-agents on demand, each with scoped context and termination conditions. Fan-out parallel execution, fan-in synthesis. Max concurrent sub-agents: UNVERIFIED.
11. **Model routing**: Provider-agnostic via OpenAI-compatible API (OpenAI, Claude via OAuth, OpenRouter, local vLLM). Responses API routing flag (`use_responses_api`). No automatic model-routing-by-task documented.
12. **Scheduling/daily-ops**: IM channel integrations (Telegram, Slack, Feishu, WeChat, WeCom, DingTalk) for async multi-endpoint interaction. No scheduled-trigger system documented.
13. **Deep-research**: Core design. Plan -> parallel search -> optional code analysis -> synthesis. HITL plan review pre-execution. Multiple output formats. Search: Tavily/Brave/DDG/Arxiv/Jina. Citation-checking via Coder agent (Python). Honest weakness: no cross-source verification protocol documented; citation quality depends on Coder agent instructions.

## Reusable pattern(s)

**HITL plan checkpoint as first-class node** (most transferable):
LangGraph emits the plan as a pauseable node. User can edit via natural language before any search fires. This is not a UI prompt; it is a graph-level interrupt. The entire downstream fan-out waits on user signal. Pattern: `plan_node -> interrupt -> user_edit -> resume -> fan_out`. Avoids wasted API calls on wrong research direction.

**Role-typed node graph over monolithic agent**:
Each of the 5 roles is a distinct LangGraph node with typed inputs/outputs. Swapping a Researcher implementation (e.g., adding Perplexity) requires changing one node, not the orchestrator. 420-ent equivalent: type each role interface, inject dependencies at node boundaries.

**Isolated per-task filesystem**:
`/uploads`, `/workspace`, `/outputs` scoped per task. Agents write to workspace; final deliverables promoted to outputs. Clean separation prevents cross-contamination and makes task artifacts trivially auditable.

## Anti-pattern / pitfall

**No documented convergence guard**: If a Researcher sub-agent stalls, the orchestrator behavior is unspecified. No circuit-breaker or timeout-per-sub-agent documented. In long-horizon tasks this becomes a deadlock risk. 420-ent must add explicit sub-agent timeout + fallback at the fan-out join.

**Local-only memory by default**: Persistent memory is local-only with no sync mechanism. Multi-instance deployment or cloud hosting breaks memory continuity. Not a v1 problem, but a scaling ceiling.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: The plan->HITL->fan-out->converge pattern maps directly to 420-ent's "intent capture before execution" requirement. Implement as a graph interrupt, not a conversational back-and-forth.
- **Memory**: Duplicate-fact deduplication on apply is a low-cost quality lever; adopt verbatim.
- **Taste-Filter**: The Reporter node is a candidate for 420-ent's taste layer. Enforce style/persona constraints at the synthesis node, not inside each Researcher agent.

## Open questions / low-confidence items

- Max concurrent sub-agents in fan-out: UNVERIFIED
- Whether memory uses vector similarity or exact-match dedup: UNVERIFIED
- v2 node graph structure (edges, conditional routing): not publicly documented in detail
- Coder agent citation-checking protocol: mentioned but not specified

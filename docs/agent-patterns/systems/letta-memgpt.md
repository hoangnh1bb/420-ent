# Letta (formerly MemGPT): pattern brief

- Repo: https://github.com/letta-ai/letta (formerly https://github.com/cpacker/MemGPT) | License: Apache-2.0 | Language: Python 99.5% | Stars: ~23.4k (verified 2026-06-20)
- Maturity: Research-to-production; v0.16.8 (May 2026); 7,464 commits; active; API surface evolving; production deployments documented but framework lock-in is real
- Surfaced where: Discovered system; prominent in GitHub trending (AI memory category), Reddit r/LocalLLaMA, HN discussions on agent memory; cited in academic papers (MemMA 2603.18718, AMA-Bench 2602.22769)
- Source links: https://github.com/letta-ai/letta, https://vectorize.io/articles/mem0-vs-letta, https://lin-guanguo.github.io/llm-memory-research/letta.research/

## What it is

Stateful agent framework built around OS-inspired virtual memory. Agents "run inside Letta"; the framework owns the agent loop, tool execution, state persistence, and all three memory tiers. The original MemGPT research paper (2023) demonstrated that LLM context could be managed like OS virtual memory; Letta is the productized runtime of that idea.

## Architecture summary

Agent loop managed by Letta runtime. Three memory tiers: Core (in-context blocks, always present), Recall (database-backed searchable history, outside context), Archival (vector DB, cold storage). Context window budget tracked via `ContextWindowOverview`; pre-calculates token usage per component (system instructions, core blocks, tool defs, external memory summaries, active messages) before each LLM call. Overflow triggers partial eviction: older messages moved to Recall, summarized by an ephemeral summary agent, summary inserted at index 1 after system message. Agent controls all memory via explicit tool calls (`core_memory_replace()`, `archival_memory_insert()`, `send_message()`). Sleeptime agents run background memory compaction separately from primary thread. Model-agnostic; leaderboard recommends Claude Opus 4.5 and GPT-5.2 as of 2026.

## 13-dimension extraction

1. **Context assembly**: `ContextWindowOverview` tracks per-component token budget; system prompt + core memory blocks always present; recall/archival summaries injected as needed; agent decides what to pull via tool calls, not pre-fetched RAG
2. **Tool/skill registry**: Memory tools built-in (`core_memory_replace`, `archival_memory_insert`, `archival_memory_search`, `send_message`); "Letta Code" skills for custom tool addition; subagent spawning available; extensible but framework-coupled
3. **Permission/authority/HITL**: No explicit HITL gate in core framework; `send_message()` is the agent's output channel; human-in-the-loop is caller responsibility, not framework primitive
4. **Tool execution & sandbox**: Framework manages tool dispatch; execution inside Python process; no container sandbox documented; vector DB (Chroma/Qdrant) for archival is external dependency
5. **Loop control**: Letta runtime owns the agent loop entirely; agent calls `send_message()` to terminate a turn; inner monologue + tool calls before `send_message()` constitute reasoning steps; `Restart` equivalent not documented
6. **Context management**: Token budgeting pre-call; partial eviction via `partial_evict_summarization()` using ephemeral summary agent; agent notified "70 previous messages hidden..." to maintain awareness; sleeptime agents compact asynchronously
7. **Recovery logic**: Sleeptime agents reorganize/compact memory in background; no circuit breaker pattern; recovery from failures not explicitly documented; framework persistence handles crash recovery of agent state
8. **Memory**: Core (in-context, agent-editable blocks; persona, human facts); Recall (DB, searchable conversation history); Archival (vector DB, long-term knowledge, semantic search); agent decides if/when/what to store via explicit tool calls; all memory ops cost inference tokens
9. **Self-improvement/learning**: Agent actively curates its own memory; writes to core/archival when something seems important; no external teacher signal; learning quality bounded by LLM reasoning quality; v1 architecture adds split-thread (thinking vs. speaking) for better reasoning models
10. **Multi-agent orchestration**: "Letta Code" supports subagents; multi-agent coordination possible but not the primary design target; framework-level state isolation per agent; no built-in message bus between agents
11. **Model routing**: Fully model-agnostic; OpenAI-compatible API; leaderboard-driven recommendations; no automated per-task routing built-in; caller specifies model at agent creation
12. **Scheduling/daily-ops**: Sleeptime agents run asynchronously for background memory management; no built-in cron/scheduling; memory compaction is event-driven (context overflow) not time-driven
13. **Deep-research capability**: Archival memory + vector search enables knowledge accumulation over time; RAG over agent's own history; no dedicated web-browsing tool in core framework; research quality depends on what gets written to archival

## Reusable pattern(s)

**Three-tier memory with agent-controlled retrieval**: Core (always-in-context) / Recall (searchable DB) / Archival (vector cold storage). The critical distinction from passive RAG: the agent decides when to query each tier via tool calls. It reads archival only when it judges retrieval necessary, not on every turn. For 420-ent: adopt this tier model; Core = active session facts + persona; Recall = session history; Archival = accumulated domain knowledge.

**Token budget pre-calculation per component**: Before every LLM call, compute how many tokens each context component consumes. Enables precise eviction decisions instead of blind truncation. Directly adoptable as a utility function in any agent runtime.

**Partial eviction with ephemeral summarizer**: Rather than dropping old messages silently, spin up a micro-agent to summarize the evicted window, insert summary at position 1. Agent remains aware of pruned context. This is the right pattern for long-running sessions.

**Sleeptime agents for background compaction**: Separate "thinking" from "housekeeping." A background agent reorganizes memory without interrupting the primary interaction thread. For 420-ent: background compaction of the git-repo memory store (summarize old journal entries, compress redundant lessons) without blocking cook sessions.

**Split-thread architecture (v1)**: Separate "thinking" thread from "speaking" thread. Reasoning models can think deeply without polluting the conversational output stream. Relevant if 420-ent uses extended reasoning models (e.g., Gemini thinking mode).

## Anti-pattern / pitfall

Framework lock-in is severe: agents "run inside Letta," meaning the framework owns the loop, state, and memory. Extracting patterns is easy; adopting Letta wholesale commits you to its runtime, DB dependencies (Chroma/Qdrant), and API surface. Also: every memory operation costs inference tokens; the agent reasons about what to store on every turn. At high frequency this is expensive. Finally, agent-driven storage quality is bounded by LLM judgment; a confused agent writes garbage to archival, polluting its own long-term memory with no GC mechanism documented.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Memory**: Three-tier model is the direct reference architecture for 420-ent memory design; adopt the tier taxonomy and agent-controlled retrieval pattern; implement over gptme's git-repo backend rather than Letta's DB stack
- **Loop**: Sleeptime agents pattern maps to 420-ent's background journaling/compaction loop; decouple from main cook session
- **Taste-Filter**: Split-thread (thinking vs. speaking) is relevant if 420-ent needs to expose curated output while doing heavier reasoning internally; prevents raw chain-of-thought leaking to user

## Open questions / low-confidence items

- UNVERIFIED: Specific vector DB performance at scale (Chroma vs. Qdrant); no benchmark data found for archival search latency under large corpora
- Low-confidence: "Letta Code" skills/subagent specifics; referenced in docs but implementation details sparse in publicly available sources
- Low-confidence: Ephemeral summary agent implementation; whether it uses same model as primary agent or a cheaper model; cost implications unknown
- Open: No documented GC or quality-filtering mechanism for archival memory; polluted archival accumulation over months is an unsolved problem in public docs
- Open: Sleeptime agent trigger conditions not fully specified; unclear if compaction runs on overflow only or on schedule

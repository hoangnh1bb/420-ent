# Ruflo (ruvnet/claude-flow): pattern brief

- Repo: https://github.com/ruvnet/ruflo (canonical name Ruflo; npm package still `claude-flow`; original repo `ruvnet/claude-flow` redirects here) | License: MIT | Language: TypeScript 84% | Stars: ~60.5k ruflo repo (verified 2026-06-20); legacy claude-flow npm shows separate history
- Maturity: Aggressive versioning (v3.5 current), 6000+ commits, 100+ agents. High churn; breaking changes between minor versions observed in issues. Production adoption claimed by enterprise teams but independent verification limited.
- Surfaced where: Must-cover seed. GitHub trending (May 2025 launch). Augment Code blog. MCP World directory.
- Source links: https://github.com/ruvnet/ruflo | https://deepwiki.com/ruvnet/claude-flow | https://www.augmentcode.com/learn/ruflo-claude-code-multi-agent-orchestration

## What it is

Meta-harness that wraps Claude Code (and other LLMs) in a swarm orchestration layer. Rather than being a standalone agent runtime, it extends Claude Code via MCP server registration and hook interception. A "Queen" coordinator routes tasks to 100+ specialized worker agents. Claims enterprise use for large multi-agent autonomous workflows.

## Architecture summary

```
User
  -> Claude Code (or Cursor/Windsurf/VS Code)
     -> MCP stdio transport (bin/cli.js + bin/mcp-server.js)
        -> Orchestration Layer (27 hooks in .claude/helpers/hook-handler.cjs)
           -> Swarm Coordinator (Queen + Raft consensus, max 15 agents)
              -> 100+ Specialized Agents (coder, tester, reviewer, security, architect...)
                 -> Memory & Learning (AgentDB/HNSW + SONA + ReasoningBank)
                    -> LLM Providers (Claude, GPT, Gemini, Cohere, Ollama)
```

215 MCP tools across 11 groups. Three-tier memory: project (`.claude/memory/project/`), local (`./claude/memory/local/`), user-global (`~/.claude-flow/memory/`).

## 13-dimension extraction

1. **Context assembly**: Settings-driven via `.claude/settings.json` + `agents/*.yaml`. Each agent type gets a scoped capability definition. Context injected at tool-call interception time via hooks, not pre-loaded.
2. **Tool/skill registry**: 215 MCP tools in 11 groups (swarm, agents, memory, neural training, hooks, embeddings, daemon, RuVector AST, security, perf, misc). FastMCP 3.x with JSON schema validation. Custom agents via YAML definitions.
3. **Permission/authority/HITL**: Three-tier: Allow / Confirm (user prompt) / Deny. WASM policy kernel ("ContinueGate"). Guidance control plane compiles from CLAUDE.md. PII detection blocks 14 data types before cross-boundary comms. No explicit HITL plan-review checkpoint documented (unlike DeerFlow).
4. **Tool execution/sandbox**: No containerized sandbox; runs in Claude Code's execution environment. AIDefence prompt-injection defense (<10ms). mTLS + ed25519 for federation identity. Process-level isolation not documented.
5. **Loop control**: Hook-based interrupts (UserPromptSubmit can veto tool chains). Swarm topologies define max iterations per consensus cycle. Context Autopilot monitors depth. Worker timeouts. Token budgeting prevents runaway context.
6. **Context management**: Three-tier memory + "Transcript Parsing and Chunking" for infinite-context approximation. SDK Compaction Mechanics for old data. Context Autopilot tracks conversation depth. No context window size specified.
7. **Recovery logic**: Q-Learning router reroutes on agent failure. WASM ContinueGate can abort chains. No documented checkpoint/resume mechanism for partially-completed swarms.
8. **Memory**: AgentDB with HNSW vector index (150x-12500x faster than linear). Three tiers (project/local/user). SONA updates weights during idle. ReasoningBank stores successful reasoning traces. 25 memory MCP tools (store, search, cleanup).
9. **Self-improvement/learning**: SONA (Self-Optimizing Neural Architecture) with EWC++ preventing catastrophic forgetting. ReasoningBank captures successful trajectories via HNSW. Q-Learning task router learns from outcomes. Claims "95%+ retention across learning cycles." Independent benchmark: UNVERIFIED.
10. **Multi-agent orchestration**: Queen-led hive with Raft consensus (Queen has 3x vote weight). Four topologies: hierarchical, mesh, ring, star. Max 15 agents per swarm. Q-Learning router (`@ruvector/router`, 0.029ms latency claim) matches tasks to agent types. 89% routing accuracy claim: reflects agent-task pairing success, not work output correctness.
11. **Model routing**: Multi-provider (Claude, GPT, Gemini, Cohere, Ollama). No automatic model-selection-by-task documented; provider set at agent YAML definition level.
12. **Scheduling/daily-ops**: Daemon management (18 tools: start/stop/trigger). Background workers (12 documented). Hook system triggers background tasks at lifecycle events. No cron/calendar scheduling documented.
13. **Deep-research**: Not a primary design goal. No plan->search->synthesize pipeline. Researcher agent type exists but is one of 100+ general-purpose agent types, not a specialized research graph. Deep-research capability: LOW vs DeerFlow.

## Reusable pattern(s)

**Hook-as-coordination-fabric** (most transferable):
17 lifecycle hooks intercept Claude Code's tool-use events without forking Claude itself. PreToolUse / PostToolUse / UserPromptSubmit / SessionStart are the documented ones. Background workers attach to hooks for audit, test-gap detection, quality tasks. Pattern: hook-handler.cjs as event bus. 420-ent equivalent: `.claude/` hooks as lightweight coordination layer before reaching any agent.

**Three-tier memory scoping**:
Project (shared team knowledge), local (per-dev workspace), user-global (cross-project patterns). Clear ownership boundary prevents memory pollution across projects. Concrete paths: `.claude/memory/project/`, `./claude/memory/local/`, `~/.claude-flow/memory/`.

**YAML agent capability definitions**:
`agents/*.yaml` files define each specialized agent's tools, context scope, and prompt persona. Enables versioned agent library without code changes. 420-ent can adopt this for named roles (taste-filter, planner, executor).

**Q-Learning task router**:
Trained routing model that learns agent-task match quality from outcomes. Not rule-based. 420-ent relevance: worth considering for dynamic skill dispatch as agent catalog grows, but adds training overhead.

## Anti-pattern / pitfall

**Complexity-to-value ratio is high**: 215 tools, 100+ agents, 11 MCP groups, SONA, EWC++, WASM policy kernel; for most tasks, a fraction of this is needed. The system optimizes for "enterprise" optics. Core DX is wrapping Claude Code, which already handles most orchestration. YAGNI violation risk: adopting Ruflo wholesale means inheriting maintenance overhead for features never used.

**Claims require verification**: "89% SWE-bench solve rate," "84.8% solve rate," "95%+ retention," "150x faster retrieval"; none link to published benchmarks. Treat as marketing until reproduced. Star count is real; performance claims are UNVERIFIED.

**No containerized sandbox**: Executes in Claude Code's ambient environment. AIDefence is prompt-injection defense, not process isolation. High-privilege operations (file write, shell exec) have no hard sandbox boundary.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: Hook interception at PreToolUse is the right place to inject 420-ent's taste-filter; it runs before any tool fires, low latency, veto-capable.
- **Memory**: Three-tier scoping is the pattern to steal. Project memory = shared canon. User-global memory = persistent persona/taste. Local = session scratch. Implement this structure even without the full Ruflo stack.
- **Taste-Filter**: WASM ContinueGate pattern (compile policy from CLAUDE.md, evaluate at hook time) is a clean architecture for taste enforcement. WASM adds complexity; a pure JS hook achieves the same for 420-ent's scale.

## Open questions / low-confidence items

- SONA/EWC++ implementation: is it actual weight update or prompt-engineering approximation? Source code not read. UNVERIFIED.
- "Raft consensus" in single-process context: likely logical voting, not distributed Raft. UNVERIFIED.
- 89% routing accuracy baseline: what is the task distribution? Not disclosed.
- Breaking-change frequency between minor versions: not systematically tracked; issue tracker shows version-churn complaints (LOW confidence exact frequency).
- ruvnet/claude-flow vs ruvnet/ruflo star counts differ across sources: canonical repo is ruflo; claude-flow npm may have independent history.

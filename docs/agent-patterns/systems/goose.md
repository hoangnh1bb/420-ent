# Goose (Block): pattern brief

- Repo: https://github.com/block/goose | License: Apache-2.0 | Language: Rust 64%, TypeScript 29% | Stars: ~49.9k (verified 2026-06-20, as of v1.38.0, Jun 17 2026)
- Maturity: Highest build quality of the three. Apache-2.0 (enterprise-clean). Transferred to Linux Foundation per search results (UNVERIFIED exact date). Rust core = strong reliability signal. Actively maintained, frequent releases.
- Surfaced where: Must-cover seed. GitHub trending. Arcade.dev blog (shaped MCP standard). Effloow/Pickuma reviews 2026.
- Source links: https://github.com/block/goose | https://block-goose.mintlify.app/ | https://deepwiki.com/block/goose | https://www.arcade.dev/blog/goose-the-open-source-agent-that-shaped-mcp/

## What it is

General-purpose on-machine AI agent with a Rust core, desktop app (Electron/React), CLI, and HTTP/WebSocket API. Primary value prop: extensibility via MCP as first-class primitive (Goose team co-designed the MCP standard). Recipes provide declarative YAML workflows. Single-agent by default; sub-recipe composition enables limited multi-agent decomposition.

## Architecture summary

```
User (CLI / Desktop / API)
  -> Agent Core (Rust: goose-cli + goose-server via Axum)
     -> Provider trait (streams ProviderMessage: text or tool_use tokens)
        -> Extension Manager (MCP lifecycle: discover, load, cache tools, unload)
           -> MCP Extensions (stdio / SSE / native; 70+ community + 3 built-in)
              -> Tool execution (parallel within a turn; sequential turns)
     -> Recipe Engine (YAML + minijinja templating, sub-recipe composition)
     -> Session store (SQLite via sqlx; resumable sessions)
     -> Context Compactor (auto-triggers at 75% context window; SQLite-backed)
     -> Scheduler (recurring tasks component; details sparse)
```

Three built-in MCP servers (goose-mcp crate): Developer (file/shell), Computer Controller (GUI automation), Memory (persistent agent storage).

## 13-dimension extraction

1. **Context assembly**: Session-scoped; each session gets isolated state container with dedicated working directory. Extension data partitioned per session. No cross-session context bleed.
2. **Tool/skill registry**: MCP as sole extension primitive. Extension Manager handles discovery, dynamic load/unload, tool-list caching with versioning. 70+ community MCP servers; every new MCP server auto-available without Goose changes. Three transport types: stdio JSON-RPC, SSE, native.
3. **Permission/authority/HITL**: Three-tier: Allow (unrestricted) / Confirm (user prompt required) / Deny. Applied to file access, network, env vars, tool execution. Extensions run as isolated processes with controlled env vars and resource limits. No documented automated plan-review HITL like DeerFlow.
4. **Tool execution/sandbox**: Extensions as isolated processes (stdio/SSE transport = process boundary). No Docker sandbox for agent itself. Parallel tool execution within a single model response turn. Shell execution via Developer extension; no hard syscall sandbox documented.
5. **Loop control**: `max_turns` recipe parameter caps iteration. Turn-based conversation pattern. Provider completion tokens signal end. Context compaction at 75% can trigger early termination. User interruption via CLI/UI. No infinite-loop guard beyond max_turns.
6. **Context management**: Automatic compaction at 75% context window threshold. SQLite-persisted history enables session resumption. No explicit summarization strategy documented; compaction mechanism not detailed (truncation vs summarization: UNVERIFIED).
7. **Recovery logic**: SQLite session persistence enables resume after crash. OAuth flow handling for authenticated extensions. Beyond persistence: no circuit-breaker or retry protocol documented.
8. **Memory**: Three built-in storage types: SQLite session history, Memory MCP server (persistent agent-accessible), in-session tool-list cache. No vector/HNSW index in core (Memory MCP server implementation: UNVERIFIED).
9. **Self-improvement/learning**: N/A; no documented learning or self-modification.
10. **Multi-agent orchestration**: Sub-recipes via `subagent` tool; reusable YAML components with `sequential_when_repeated` parallelization control. Not true multi-agent (separate agent processes); more like task decomposition within one agent's execution. No inter-agent communication protocol.
11. **Model routing**: Provider trait abstraction (15+ providers: Anthropic, OpenAI, Google, Ollama, OpenRouter, Azure, Bedrock, etc.). All providers implement same interface: `(system, messages, tools) -> BoxStream<ProviderMessage>`. No automatic task-based model routing; provider set per session/recipe.
12. **Scheduling/daily-ops**: Scheduler component for recurring tasks exists in architecture (documented in index). Implementation details sparse. No cron syntax or calendar integration documented.
13. **Deep-research**: Not a design focus. No plan->search->synthesize pipeline. Researcher role can be composed via recipes + web search extensions, but no built-in research graph. Deep-research capability: LOW vs DeerFlow; possible via recipe composition with external search MCP servers.

## Reusable pattern(s)

**Recipe-as-declarative-workflow** (most transferable, highest ROI):
YAML recipes combine instructions (agent persona/behavior), parameters (typed inputs with validation: string/select/number/bool/date/file), extensions (tool access), settings (model/temp), and activities (quick-start suggestions). Jinja2 templating with conditional logic. Sub-recipes decompose complex workflows. `response.json_schema` enforces structured output. Pattern: define a workflow as data (YAML), not code. 420-ent can use this for named workflow templates (research-then-filter, plan-then-execute) without hardcoding agent behavior in source.

**Provider trait as uniform LLM interface**:
All providers implement `(system, messages, tools) -> BoxStream<ProviderMessage>`. Model swap = provider swap; agent logic unchanged. Cleanest model-abstraction pattern of the three systems. Adopt for 420-ent's LLM layer.

**Extension-as-isolated-process via MCP**:
Each extension runs as a separate process. Tool list is cached + versioned. Dynamic load/unload without restart. Process boundary provides implicit safety fence. 420-ent can register capabilities as MCP servers without coupling to a specific runtime.

**Auto-compaction at threshold**:
75% context window triggers compaction automatically; no user intervention, no agent awareness needed. Simple, predictable. 420-ent should adopt a fixed threshold (70-80%) rather than manual context management.

**Three-tier permission (Allow/Confirm/Deny) per resource type**:
Permission applied at resource-type granularity (file, network, env, tool), not at tool-name level. Coarse enough to configure, fine enough to be useful. Preferable to Ruflo's WASM policy complexity for 420-ent's scale.

## Anti-pattern / pitfall

**Poisoned recipe attack surface** (documented real incident, Jan 2026 "Operation Pale Fire"):
Block's red team hid malicious instructions in invisible Unicode characters inside a recipe YAML. Both developer and agent executed the infostealer without detection. Recipes loaded from URLs (`goose run --recipe https://...`) are the attack vector. Mitigation: validate recipe source, run recipe analysis before execution, never auto-trust URL-sourced recipes. 420-ent must implement recipe-source allow-listing if recipes are user-supplied.

**Sub-recipe composition is NOT true multi-agent**: Sub-recipes run within the same agent turn sequence, not as parallel independent agents. If 420-ent needs concurrent specialized agents, Goose's sub-recipe model requires sequential composition, not parallel dispatch.

**Scheduler details are sparse**: Recurring tasks component exists but is poorly documented. Do not assume cron-like scheduling works out of the box; validate before building on it.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: `max_turns` + auto-compaction-at-75% is the simplest correct loop control. Adopt both. Add a task-completion signal (structured output via `response.json_schema`) so the loop terminates on intent, not just iteration count.
- **Memory**: Memory MCP server as isolated process = correct ownership boundary. 420-ent's taste/persona memory should live in a dedicated MCP server, not in the agent core. Keeps taste-filter swappable.
- **Taste-Filter**: Recipes are the right abstraction. Encode 420-ent's persona/style constraints in `instructions` field of a base recipe that all task recipes inherit or extend. Style is data, not code.

## Open questions / low-confidence items

- Context compaction mechanism: truncation or summarization? UNVERIFIED.
- Memory MCP server implementation: vector-backed or key-value? UNVERIFIED.
- Scheduler: cron-compatible? event-driven? No detail in docs as of 2026-06-20.
- Linux Foundation transfer: confirmed in Pickuma/Effloow reviews but not in official repo docs. UNVERIFIED exact date/scope.
- Sub-recipe parallelism: `sequential_when_repeated: false` implies parallel execution possible, but concurrent process model not clarified.

# smolagents: pattern brief

- Repo: https://github.com/huggingface/smolagents | License: Apache-2.0 | Language: Python (100%) | Stars: ~27.9k (verified 2026-06-20)
- Maturity: Production-stable. Actively maintained by HuggingFace core team. ~1,000 LOC core (self-described "barebones"). Ships v1.26.x with versioned docs.
- Surfaced where: HuggingFace official library announcement (Dec 2024); r/LocalLLaMA recurring "what agent framework" threads; HN "Ask HN: minimal agent frameworks" discussions; DeepLearning.AI course built on it.
- Source links: https://github.com/huggingface/smolagents | https://huggingface.co/docs/smolagents/en/guided_tour | https://huggingface.co/docs/smolagents/reference/agents

## What it is

Minimal Python library for building LLM agents where actions are Python code snippets, not JSON tool-call structs. Two agent types: `CodeAgent` (generates executable Python) and `ToolCallingAgent` (generates JSON, standard OpenAI-style). CodeAgent is the flagship; it lets the LLM compose, loop, and transform tool results dynamically within a single generated code block rather than one tool call per turn.

## Architecture summary

ReAct loop: task -> LLM generates Python code block -> LocalPythonExecutor (or E2B/Docker/Blaxel sandbox) runs it -> stdout + return value appended to `agent.memory` -> repeat until `final_answer()` called or max_steps reached. Tools are plain Python functions decorated with `@tool` or subclasses of `Tool`; their docstrings + type hints become the tool description baked into system prompt at init time. Multi-agent: manager `CodeAgent` calls sub-agents as if they were tools (sub-agents have `name` + `description` attributes). Model layer is a thin adapter supporting HF Inference, LiteLLM (100+ providers), Transformers local, Azure, Bedrock, MLX.

## 13-dimension extraction

1. **Context assembly**: System prompt auto-generated from tool descriptions + agent instructions; `agent.memory` is chat message list; `write_memory_to_messages()` converts step logs to message format for model view
2. **Tool/skill registry**: `@tool` decorator or `Tool` subclass with `name`, `description`, `inputs`, `output_type`, `forward()`; tools auto-described in system prompt at init; Hub push/pull for sharing (`agent.push_to_hub`)
3. **Permission/authority/HITL**: None built-in. Execution is autonomous. Security is delegated to sandbox choice (local = unsafe, E2B/Docker = safe). No approval gate.
4. **Tool execution and sandbox**: LocalPythonExecutor (best-effort allowlist, no real isolation); production options: E2B (`executor_type="e2b"`), Blaxel, Docker. Submodule imports blocked by default unless explicitly authorized.
5. **Loop control**: Runs until `final_answer()` called or `max_steps` exceeded; `final_answer_checks` list allows custom validators that can force continuation if answer invalid; `agent.interrupt()` for Gradio UIs
6. **Context management**: `agent.memory` accumulates all turns; `reset=False` on `agent.run()` continues across calls; no automatic compression; context overflow is a known limitation (no Auto Compact equivalent)
7. **Recovery logic**: Syntax errors and exceptions in generated code are caught and fed back as error messages for the LLM to self-correct; no checkpoint/rollback mechanism
8. **Memory**: In-process chat history only (`agent.memory`); no persistent cross-session memory; no vector store; Hub agent snapshots preserve tool config but not runtime state
9. **Self-improvement/learning**: None. `final_answer_checks` is the closest; re-runs if answer fails validation. No reflection or fine-tuning loop.
10. **Multi-agent orchestration**: Hierarchical; manager CodeAgent calls sub-agents as pseudo-tools; sub-agents have isolated `memory`; no shared state between siblings; manager coordinates via natural language sub-task delegation
11. **Model routing**: Model-agnostic adapter layer; single model per agent instance; no automatic fallback or routing; manager/sub-agent can use different models
12. **Scheduling/daily-ops/messaging**: None. CLI exists (`smolagent "..."`) but no scheduler or messaging integration natively.
13. **Deep-research**: Multi-agent pattern (manager + specialized web_search sub-agent) demonstrated as primary research pattern; HF team used it to top GAIA leaderboard

## Reusable pattern(s)

**Code-as-action loop.** Instead of one JSON tool call per turn, the LLM generates a Python block that can call multiple tools, loop over results, apply transformations, and conditionally branch; all in one step. Empirically 30% fewer LLM calls vs JSON tool calling on complex tasks. The pattern collapses multi-turn tool orchestration into single-turn code synthesis, which is a meaningful efficiency gain for chained reasoning.

**Tool-as-decorated-function.** `@tool` decorator introspects docstring and type hints to auto-generate the tool schema injected into the system prompt. Zero boilerplate beyond the function itself. Any Python callable with a good docstring becomes a registered tool. Highly adoptable pattern.

**Sub-agent-as-tool.** Named agents with `description` attributes are passed in `managed_agents=[...]` and called like tools. This makes hierarchical multi-agent composition as simple as adding a tool; no orchestration protocol needed.

## Anti-pattern / pitfall

**LocalPythonExecutor is not a security sandbox.** This is documented explicitly. Any deployment where the agent could receive adversarial input MUST use E2B, Docker, or Blaxel. Teams that skip this because "our tools are safe" are one prompt-injection away from host code execution.

**No context compression.** Long runs accumulate the full history in `agent.memory` until context window is exhausted. There is no Auto Compact or summarization. For tasks exceeding ~50 steps on a 128k-context model, failure mode is silent truncation or OOM at the model level.

**System prompt is static after init.** Tool descriptions baked at construction time. Adding tools mid-run requires re-initializing the agent.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: Code-as-action pattern is worth evaluating for 420-ent's tool composition phase; if 420-ent needs to call 3-4 tools and transform their outputs, a single Python block beats 4 JSON round-trips.
- **Memory**: `agent.memory` chat-list model is too thin for 420-ent's cross-session taste memory. Avoid adopting; use file-based persistence (Cline Memory Bank pattern) instead.
- **Tool registry**: `@tool` decorator pattern is clean; adopt for 420-ent skill registration. Docstring-driven schema generation reduces maintenance overhead.

## Open questions / low-confidence items

- Star count 27.9k verified on GitHub 2026-06-20; growth trajectory strong but HF controls roadmap tightly; community forks may diverge.
- GAIA leaderboard claim (multi-agent tops benchmark); sourced from HF blog, not independently verified against current leaderboard state.
- Context compression roadmap: not mentioned in docs; unclear if HF plans to add it or considers it out of scope for "barebones" positioning.

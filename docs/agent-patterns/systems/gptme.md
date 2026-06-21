# gptme: pattern brief

- Repo: https://github.com/gptme/gptme | License: MIT | Language: Python 83%, TypeScript 15% | Stars: ~4.3k (as of 2026-06-20)
- Maturity: Stable-ish; active release cadence (v0.31.0 mid-2025); production-usable but API surface still shifting
- Surfaced where: Must-cover seed; also appears in awesome-cli-coding-agents curated list
- Source links: https://gptme.org/docs/agents.html, https://gptme.org/docs/tools.html, https://github.com/gptme/gptme

## What it is

Local-first CLI agent. Single process, terminal-native. Personal AI assistant that runs anywhere a terminal runs. No cloud dependency; supports llama.cpp for fully local inference.

## Architecture summary

Thin Python shell wrapping LLM calls. Tool registry (~28 built-ins) loaded via `gptme.tools.*` modules. Agent loop: build context -> call LLM -> execute tool -> yield `Message` objects -> repeat. Git repo = agent "brain"; each agent gets a structured workspace (`journal/`, `tasks/`, `knowledge/`, `lessons/`, `people/`, `projects/`). Context assembly pulls static files (declared in `gptme.toml`) + dynamic `context_cmd` output + recent journal entries + current git status. Plugin system (v0.30.0+) + MCP integration for third-party tool discovery.

## 13-dimension extraction

1. **Context assembly**: Static toml-declared files + dynamic `context_cmd` shell output + recent journal entries + git status; layered composition, not a single prompt template
2. **Tool/skill registry**: Python module per tool in `gptme.tools.*`; declarative allowlist via toml or `--tools` flag; MCP protocol for external tool discovery; plugin system since v0.30.0
3. **Permission/authority/HITL**: Hook-based confirmation system; profile-based allowlists (explorer/verifier/isolated presets); user can restrict tool set at CLI invocation; specific dangerous-action prompts not fully documented publicly
4. **Tool execution & sandbox**: Shell and Python tools execute in local process; no container sandbox; path containment checks not noted in gptme itself (contrast with Codeman); tmux tool isolates long-running processes
5. **Loop control**: Three-phase: context build -> LLM call -> tool exec -> journal/task update; `Subagent` and `Complete` tools enable recursive delegation; `Restart` tool resets context
6. **Context management**: Conversation compression (v0.30.0); content-addressable storage (v0.31.0); RAG tool for semantic file search; token awareness flag; lessons injected based on keyword/tool pattern matching
7. **Recovery logic**: `Vent` tool for error expression; `Precommit` tool gates git commits; `Autocommit` tool creates atomic checkpoints; lessons system records failure patterns to avoid repeating mistakes
8. **Memory**: Git repo as episodic + semantic store; `journal/` = episodic log; `knowledge/` = semantic accumulation; `lessons/` = procedural rules; no vector DB by default (RAG tool optional); recall via grep/read over git history
9. **Self-improvement/learning**: `Lessons` tool injects contextual guidance based on current tool patterns; journal reflection loop; `Todo` tool tracks tasks across sessions; cross-referenced knowledge grows over time
10. **Multi-agent orchestration**: `Subagent` tool spawns child agents with restricted context/tools; `gptme-contrib` shared template ecosystem; specialized agents per domain (dev/research/productivity); no built-in message bus
11. **Model routing**: CLI flag `-m provider/model`; supports Anthropic, OpenAI, Google, DeepSeek, OpenRouter (100+ models); local via llama.cpp; no automated per-task routing logic built-in
12. **Scheduling/daily-ops**: `gptme-agent-template` includes daily journal automation; `context_cmd` can pull calendar/news; no built-in scheduler; cron + CLI invocation is the pattern
13. **Deep-research capability**: `Browser` tool (headless); `RAG` tool; `Vision` + `Screenshot`; `Chats` for conversation history search; research workflows documented in agent template

## Reusable pattern(s)

**Git-repo-as-brain**: Structured directories (`journal/`, `knowledge/`, `lessons/`) committed via git = zero-infrastructure persistent memory. Every state change is diffable. Agent "remembers" by writing files; "recalls" by reading files or grepping history. Directly portable to 420-ent: use a git repo as the agent's working memory store rather than a DB.

**Profile-based tool allowlist**: Same agent binary, different capability envelope per task profile. Explorer profile = read+vision only. This is the right pattern for restricting a powerful agent in risky contexts without code changes.

**Lessons injection by keyword**: Pre-action guidance pulled from `lessons/` based on what tool is about to be used. Cheap procedural memory: no vector search, just keyword match against lesson tags.

## Anti-pattern / pitfall

No container sandbox. Shell tool executes directly on host. Fine for personal use; dangerous in multi-tenant or automated-overnight contexts. Also: the "git repo as brain" pattern creates large histories over time with no built-in compaction; `context_cmd` can pull stale data if not carefully designed.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Memory**: Git-repo pattern is the simplest viable long-term memory for 420-ent; no infrastructure, full auditability
- **Loop**: Three-phase loop (context -> LLM -> tool -> update) maps cleanly to 420-ent's cook session model
- **Taste-Filter**: Profile/allowlist pattern enables 420-ent to present a restricted, opinionated tool surface to different users

## Open questions / low-confidence items

- Specific HITL confirmation triggers not documented publicly; "hook-based" architecture referenced but implementation details require reading source
- Conversation compression algorithm (v0.30.0) specifics unknown; may be naive truncation
- MCP dynamic loading behavior (v0.29.0) under high tool count: no performance data

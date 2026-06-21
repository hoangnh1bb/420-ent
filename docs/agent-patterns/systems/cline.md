# Cline: pattern brief

- Repo: https://github.com/cline/cline | License: Apache-2.0 | Language: TypeScript (97.9%) | Stars: ~63.6k (verified 2026-06-20)
- Maturity: Production. 6,174+ commits, active monorepo, ships VS Code extension + JetBrains + CLI + SDK from single agent core.
- Surfaced where: Primary; GitHub #1 trending coding agent consistently since 2024; r/ChatGPTCoding (dominant tool thread); HN "Show HN: Cline" threads. Roo-Code (fork, ~30k stars) confirms architectural influence.
- Source links: https://github.com/cline/cline | https://docs.cline.bot/core-workflows/plan-and-act | https://docs.cline.bot/features/memory-bank

## What it is

VS Code-native autonomous coding agent. Executes multi-file edits, terminal commands, browser actions, and MCP tool calls with per-action HITL approval. Shared agent core runs across IDE extension, CLI (`apps/cli/`), and SDK; so architectural patterns transfer across surfaces.

## Architecture summary

Single TypeScript agent core that surfaces in multiple shells (extension, CLI, SDK). Main loop: receive task -> plan (read-only exploration) -> act (file/terminal execution) -> checkpoint after each tool call -> surface diff to user for approval or auto-approve. MCP servers extend tool surface dynamically. Memory Bank is a file-based convention (not a runtime system) that persists structured context documents between sessions. Context overflow handled by "Auto Compact" (progressive summarization of older messages) reserving recency window at full fidelity.

## 13-dimension extraction

1. **Context assembly**: System prompt + task + conversation history + tool results; Memory Bank docs injected via custom instructions; Auto Compact compresses old turns progressively
2. **Tool/skill registry**: `createTool(name, description, schema, fn)` SDK API; MCP servers register tools dynamically; built-ins cover file ops, terminal, browser, search
3. **Permission/authority/HITL**: Every file edit and terminal command requires explicit approval by default; auto-approve toggle available; Plan mode hard-blocks all write tools
4. **Tool execution and sandbox**: Executes in host environment (no container isolation); terminal commands run in user shell; browser via headless; no native sandboxing
5. **Loop control**: Plan mode = read-only loop; Act mode = full execution; manual mode-switch or cycle back to Plan on unexpected complexity; max-step limits configurable
6. **Context management**: Conversation history carries across Plan/Act mode switches; Auto Compact progressive summarization; Memory Bank files re-injected at session start
7. **Recovery logic**: Per-tool-call checkpoints enable rollback (undo last action); user reviews diff before applying; re-entering Plan mode is the re-scoping escape hatch
8. **Memory**: Memory Bank = markdown files (projectBrief, activeContext, progress, etc.) maintained by convention; no vector store; no cross-session runtime memory beyond files
9. **Self-improvement/learning**: None natively; Memory Bank accumulates "lessons learned" doc by convention; no automated reflection or fine-tuning loop
10. **Multi-agent orchestration**: N/A in core; each Cline instance is single-agent; SDK could be used to chain instances externally but no built-in orchestration primitive
11. **Model routing**: Provider-agnostic; supports Anthropic, OpenAI, Google, Ollama, LiteLLM-compatible; user selects model per session; no automatic routing/fallback
12. **Scheduling/daily-ops/messaging**: CLI surface enables piping into scripts; Slack/Telegram/Discord access-control config mentioned in docs; no native scheduler
13. **Deep-research**: Plan mode does codebase exploration (reads, greps, searches) before acting; web search via MCP; no dedicated research pipeline

## Reusable pattern(s)

**Plan/Act mode split with context preservation.** Plan mode restricts the agent to read-only tools, forcing explicit alignment before any mutation. Context transfers losslessly on mode switch. This is a lightweight HITL gate that costs no extra infra; just a tool permission mask. Applicable to any agent loop where premature mutation is the primary failure mode (which is almost all coding agents).

**Memory Bank convention.** Six structured markdown files (projectBrief, productContext, systemPatterns, techContext, activeContext, progress) give the LLM a stable, human-readable "second brain" that survives context resets. Pattern is implementation-free: any agent that reads files can adopt it.

## Anti-pattern / pitfall

**No native sandbox.** Cline executes arbitrary terminal commands in the host shell. Auto-approve mode with a weak model is a meaningful security risk; an errant LLM instruction can run `rm -rf`. The HITL gate is the only protection; removing it removes all safety.

**Memory Bank is convention, not enforcement.** If the agent forgets to update the files (or the user doesn't prompt it to), context degrades silently. The pattern only works if maintained religiously; it has no automated consistency check.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: Plan/Act mode split is directly applicable to 420-ent's two-phase operation (taste-filter analysis before mutation). Adopt the tool-permission-mask pattern.
- **Memory**: Memory Bank file convention maps cleanly to 420-ent's persistent taste/preference files. Use the same six-file structure; replace "projectBrief" with "taste-rubric" etc.
- **HITL**: Per-action approval gate is a model for 420-ent's authority policy; low-risk reads auto-approved, writes require confirmation. Already partially encoded in `authority-policy.md`.

## Open questions / low-confidence items

- Auto Compact compression algorithm specifics not documented publicly; unclear if summarization is model-generated or rule-based.
- Roo-Code divergence: Roo-Code has added boomerang tasks and sub-agent spawning not in Cline core; unclear if Cline will merge these.
- Checkpoint granularity: docs say "every tool call is a checkpoint" but implementation details (git snapshot? diff state?) not confirmed from source.

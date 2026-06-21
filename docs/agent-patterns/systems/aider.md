# Aider: pattern brief

- Repo: https://github.com/Aider-AI/aider | License: Apache-2.0 | Language: Python 80% | Stars: ~46.5k (as of 2026-06-20)
- Maturity: Production; most widely adopted open-source coding assistant CLI; stable API since ~v0.40; active weekly releases
- Surfaced where: Must-cover seed; top result for "AI pair programming CLI"; NeurIPS-adjacent adoption
- Source links: https://aider.chat/docs/, https://aider.chat/2023/10/22/repomap.html, https://aider.chat/docs/config/options.html, https://aider.chat/docs/usage/modes.html, https://aider.chat/HISTORY.html

## What it is

Terminal-based AI pair programmer. Integrates with any git repo, maintains a live repo map, and submits code changes as atomic git commits. Supports 100+ LLM providers via litellm. Primary value: LLM edits are immediately version-controlled, reviewable, and reversible.

## Architecture summary

Single-process CLI. No daemon, no server. Context built per-request from: system prompt + repo map (tree-sitter graph-ranked symbols) + selected file contents + chat history (summarized when over token budget). Edits proposed as unified diffs or whole-file replacements (edit format negotiated per model). Post-edit hooks: auto-lint, optional auto-test, auto-commit. Three-model slots: primary chat model, weak model (commit messages + history summarization), editor model (diff application in architect mode).

## 13-dimension extraction

1. **Context assembly**: System prompt + dynamic repo map (tree-sitter AST, graph-ranked by reference frequency, token-budgeted via --map-tokens default 1k) + explicitly added file contents + summarized chat history. Map expands 2x when no files added. Prompt caching layers: system prompt, repo map, read-only files cached separately (Anthropic/DeepSeek).
2. **Tool/skill registry**: No plugin registry. Tools are edit formats (udiff, whole-file, search/replace) negotiated per model via LiteLLM. No runtime tool dispatch; the LLM outputs structured text, not function calls.
3. **Permission / HITL model**: Default: auto-commit on (--auto-commits), auto-lint on, auto-test off. Watch mode: inline AI/AI!/AI? comment triggers. Architect mode: auto-accept-architect default True. Human can /undo last commit. Deliberate choice: human reviews git diff, not individual edits.
4. **Tool execution / sandbox**: No sandbox. Runs in the user's shell directly. Lint and test commands run as subprocess. Risk mitigated entirely by git (every change is a reversible commit).
5. **Loop control**: Single request-response by default. With --auto-lint/--auto-test, loops until lint/tests pass or max-requeries hit. No explicit iteration cap documented; practical limit is token budget.
6. **Context management**: Tree-sitter repo map with token budget. Chat history summarized by weak model when over --max-chat-history-tokens. Prompt caching (--cache-prompts) with keepalive pings prevents 5-min provider expiry.
7. **Recovery logic**: Lint failure -> resubmit with error output. Test failure -> resubmit with test output. max_requeries per error cycle (not globally documented). /undo is manual human recovery. No automatic escalation.
8. **Memory**: No persistent memory across sessions. Within-session: full chat history (summarized when large). Repo map provides structural memory. No episodic/semantic store.
9. **Self-improvement / learning**: None. No Reflexion, no DSPy, no skill writing. Leaderboard (aider polyglot benchmark, 225 Exercism exercises) is eval infrastructure but not used for self-improvement at runtime.
10. **Multi-agent orchestration**: None natively. Architect mode is a dual-model pipeline (planner -> editor), not multi-agent. No agent spawning.
11. **Model routing**: Three slots (primary, weak, editor). Weak model auto-selected per provider defaults. Editor model user-configurable. No dynamic routing by task type beyond architect mode.
12. **Scheduling / daily-ops**: None. Pure CLI; no scheduler, no daemon, no messaging interface.
13. **Deep-research capability**: None. Can be given web page content as context but no plan->search->synthesize loop.

## Reusable pattern(s)

**Graph-ranked repo map with token budget**: Build a dependency graph from tree-sitter ASTs; rank nodes by reference frequency (PageRank-style); include only top-N symbols within a token budget. Budget expands when no files are explicitly in context. This gives the LLM structural awareness of large codebases without flooding the context window. Transferable to any agent that needs codebase orientation.

**Three-model slot architecture**: Separate models for (a) planning/chat quality, (b) cheap summarization/commit messages, (c) precise diff application. Allows using expensive reasoning models for planning while using cheap models for mechanical tasks.

**Atomic git commit as the unit of change**: Every LLM edit becomes a git commit immediately. Human review is git diff review, not session replay. Undo is `git revert`. This sidesteps custom state management entirely.

## Anti-pattern / pitfall

No persistent memory and no multi-agent means context must be rebuilt from scratch each session. For large repos with complex cross-session tasks, the agent regresses to re-discovering context the human already explained. The repo map partially mitigates this but does not replace episodic memory.

## Relevance to 420-ent

- **Taste-Filter**: Repo map approach directly applicable: 420-ent needs structural codebase orientation; graph-ranked symbol map within a token budget is the right mechanism.
- **Memory**: Aider's lack of persistence is the gap 420-ent must fill. Aider proves git is sufficient as a change log; 420-ent needs the episodic layer on top.
- **Loop**: Auto-lint/auto-test loop with weak-model summarization is the right pattern for cheap repair cycles. 420-ent should adopt the three-model slot concept.

## Open questions / low-confidence items

- Exact graph ranking algorithm not confirmed as PageRank; article says "graph ranking algorithm" without naming it. LOW CONFIDENCE.
- Whether --map-refresh "auto" strategy uses file change detection or token pressure. NOT DOCUMENTED in public sources.
- max_requeries default value for the full lint/test loop not publicly stated (only per-error cycle from SWE-agent comparison).

# claude-squad: pattern brief

- Repo: https://github.com/smtg-ai/claude-squad | License: AGPL-3.0 | Language: Go (89.7%) | Stars: ~7.9k (verified 2026-06-20)
- Maturity: Early production. Active development, frequent releases. Single-maintainer-origin (smtg-ai org) with growing contributor base. AGPL license limits commercial embedding.
- Surfaced where: r/ChatGPTCoding "manage multiple Claude Code sessions" threads; HN comments on Claude Code launch; X/Twitter coding-agent discourse (cited by @simonw and others); Claude Code official docs link to it as community orchestration tool.
- Source links: https://github.com/smtg-ai/claude-squad | https://deepwiki.com/smtg-ai/claude-squad | https://smtg-ai.github.io/claude-squad/

## What it is

Terminal-native TUI for managing up to 10 concurrent AI coding agent sessions (Claude Code, Aider, Codex, Gemini, OpenCode, Amp) in isolated tmux + git worktree pairs. Not an agent itself; a session manager and lightweight orchestrator that solves the "10 tabs of Claude Code" sprawl problem. Each session runs an independent agent against its own branch.

## Architecture summary

Core abstraction: `Instance` struct with four states (Ready, Running, Loading, Paused). Each Instance owns one tmux session (named `claudesquad_<title>_<timestamp>`) and one git worktree (at `~/.claude-squad/worktrees/`, branch `<prefix>_<name>_<timestamp>`). Lifecycle: Start = create worktree + spawn tmux + launch agent; Pause = commit changes + detach tmux + remove worktree filesystem; Resume = recreate worktree from branch + reattach tmux. TUI is a finite state machine (`home` struct, six states) driving a Bubbletea/Lipgloss terminal UI. Polling: 100ms preview refresh, 500ms metadata/diff updates via SHA256 content hashing. Prompt delivery: keystrokes sent to tmux pane via PTY; agents receive input as if typed interactively. Configuration in `~/.claude-squad/config.json`; named profiles define agent program + flags.

## 13-dimension extraction

1. **Context assembly**: Each agent assembles its own context independently; claude-squad does not inject shared context. User passes initial prompt at session creation; subsequent prompts sent via TUI text input -> tmux keystroke injection.
2. **Tool/skill registry**: N/A; claude-squad is a session manager, not an agent. Tool registries belong to the underlying agent (Claude Code, Aider, etc.).
3. **Permission/authority/HITL**: Default: user reviews diffs in TUI preview tab before committing (`s` to push). Auto-approve mode (`--autoyes` / `-y`) removes HITL entirely; background daemon sends `TapEnter` to accept all agent prompts.
4. **Tool execution and sandbox**: Isolation via git worktree (filesystem) + tmux session (process). No container/VM boundary; agents share host OS. Worktree deletion on pause prevents accidental cross-session file pollution.
5. **Loop control**: Agent loop is internal to underlying agent (e.g., Claude Code's own loop). claude-squad controls session lifecycle (start/pause/kill) not the agent's reasoning loop. Polling detects when agent output changes via content hash.
6. **Context management**: No shared context between instances. Each tmux session accumulates its own agent conversation. Pause/resume preserves branch state but tmux scrollback may be lost depending on config.
7. **Recovery logic**: Pause = commit current changes to branch; recoverable via `git log` on the worktree branch. Kill = branch preserved, worktree deleted. No automatic error recovery; user must inspect diff and decide.
8. **Memory**: No cross-session memory layer. Agents use their own memory (e.g., Claude Code's Memory Bank files in the worktree). Git branch IS the persistent memory; all agent work is committed.
9. **Self-improvement/learning**: None. Session manager has no learning mechanism.
10. **Multi-agent orchestration**: Parallel independent sessions only; no inter-agent communication, no task delegation, no shared state. Human is the orchestrator: assigns tasks to instances, reviews outputs, merges branches.
11. **Model routing**: N/A at claude-squad level. Each session uses whatever model the underlying agent is configured for. Profiles allow different agents per session type.
12. **Scheduling/daily-ops/messaging**: `--autoyes` daemon mode enables background unattended runs. No native scheduler or messaging integration. Cron + claude-squad CLI is a common community pattern.
13. **Deep-research**: N/A. Each agent can do its own research within its session; no coordinated multi-agent research pattern built in.

## Reusable pattern(s)

**Worktree-per-agent isolation.** Git worktrees give each agent an isolated filesystem view of the repo on its own branch with zero container overhead. Pause serializes state to git; resume restores it. This is the cheapest possible isolation primitive for multi-agent parallelism on a single repo. Directly applicable to any orchestrator that needs to run N agents against the same codebase concurrently.

**Content-hash change detection.** SHA256 hashing of tmux pane output to detect when an agent has produced new content (vs idle). Avoids polling the agent API; works with any agent that writes to a terminal. Simple, robust, agent-agnostic.

**Four-state Instance lifecycle (Ready/Running/Loading/Paused).** Clean state machine for session management with well-defined transitions. Pause is a first-class operation that commits and checkpoints rather than just suspending. Pattern generalizes to any resource that needs persist-on-pause semantics.

## Anti-pattern / pitfall

**Human is still the orchestrator.** claude-squad does not coordinate agents with each other. If two sessions modify the same file on different branches, merge conflicts are the user's problem. There is no conflict-detection or work-partitioning layer. At scale (5+ agents on overlapping code), manual merge becomes the bottleneck.

**AGPL license.** Embedding claude-squad in a commercial product or SaaS requires open-sourcing the entire stack or obtaining a commercial license. This is a hard blocker for any proprietary 420-ent deployment that wraps claude-squad.

**tmux is a non-portable dependency.** Windows users need WSL. Any cloud/container environment without tmux requires a shim. The PTY keystroke injection approach is fragile if the underlying agent changes its input handling.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Orchestration**: Worktree-per-agent pattern is directly adoptable for 420-ent's parallel agent dispatch (already encoded in `orchestration-protocol.md` as file-ownership discipline; worktrees make this automatic rather than convention).
- **Loop**: Four-state lifecycle is a clean model for 420-ent's agent session management if 420-ent needs to pause/resume long-running tasks.
- **Memory**: Git branch as session memory is elegant for coding tasks. For 420-ent's taste/preference memory, complement with Memory Bank files committed to the worktree branch.
- **AGPL risk**: Do not embed claude-squad directly in ss-pagefly infrastructure. Use the patterns, not the binary.

## Open questions / low-confidence items

- Star count 7.9k verified 2026-06-20; growth pace UNVERIFIED (no historical chart consulted).
- `--autoyes` daemon reliability at 10 concurrent sessions not independently benchmarked; community reports mixed results on long-running autonomous runs.
- smtg-ai org ownership/maintenance continuity: single-org project, abandonment risk non-trivial if maintainer moves on. AGPL adds some protection via fork rights.
- tmux scrollback preservation on pause/resume: not confirmed from source; may lose agent conversation history in the terminal buffer.

# Codeman: pattern brief

- Repo: https://github.com/Ark0N/Codeman | License: MIT | Language: TypeScript 67%, JavaScript 24% | Stars: ~428 (verified 2026-06-20)
- Maturity: Active; 1,257 commits; latest release June 19, 2026; Node.js 22+ required; production-usable for personal/team use; not a framework, a harness
- Surfaced where: Must-cover seed; also in andyrewlee/awesome-agent-orchestrators
- Source links: https://github.com/Ark0N/Codeman (verified: repo exists, APIs confirmed via page fetch)

## What it is

Web-based mission control for CLI coding agents. Drives Claude Code, OpenCode, and Codex CLIs inside tmux sessions via a Fastify REST API + SSE + WebSocket terminal. The agent brains live in the CLI tools; Codeman is the harness layer that spawns, monitors, respawns, and orchestrates them from a browser UI.

## Architecture summary

Three-layer stack: (1) tmux session layer; each agent runs in a named tmux pane; (2) Fastify API layer; ~140 handlers across 15 route modules; REST + SSE + WebSocket; (3) xterm.js browser UI; renders terminal, orchestrator panel, multi-agent visualizer. State persisted to `state.json` (crash-safe). Orchestrator is a state machine: `idle -> planning -> approval -> executing -> verifying -> (replanning) -> completed`. Respawn Controller is a separate loop watching for agent idle/completion, then automatically feeding `/clear` + `/init` + `CONTINUE` to keep sessions alive. Security: loopback-by-default, host-header allowlist, CSRF guards, per-IP rate limiting, path containment.

## 13-dimension extraction

1. **Context assembly**: Delegated entirely to the CLI agent being driven (Claude Code manages its own context); Codeman injects `/init` scripts and `CONTINUE` prompts at respawn boundaries; no LLM context assembly in Codeman itself
2. **Tool/skill registry**: N/A at Codeman level; tool registry lives inside each CLI agent; Codeman routes user goals to the right agent preset via Orchestrator
3. **Permission/authority/HITL**: Explicit approval gate in Orchestrator flow (`planning -> approval -> executing`); human must approve generated plan before execution begins; `POST /api/orchestrator/approve`; per-phase verification gate pauses before proceeding
4. **Tool execution & sandbox**: Execution happens inside tmux panes running CLI agents; Codeman never executes code directly; security enforced at network layer (loopback, CSRF, rate-limit) not at execution layer; no container isolation
5. **Loop control**: Respawn Controller drives the outer continuation loop; idle detection via 4 layers (completion message, AI idle check, output silence, token stability); circuit breaker (CLOSED -> HALF_OPEN -> OPEN) stops runaway respawns; health score 0-100 composite
6. **Context management**: Fully delegated to CLI agent; Codeman's `/clear` + `/init` cycle at respawn boundaries resets CLI agent context; this is blunt (full reset) not surgical
7. **Recovery logic**: Circuit breaker prevents respawn thrashing on repeated failures; health score tracks progress per cycle; rate-limit auto-resume parses Claude's reset-time from dialog, waits it out + 2-min buffer, then dismisses and resumes
8. **Memory**: No agent memory in Codeman itself; state.json stores orchestrator/respawn state across crashes; agent memory is whatever the CLI tool maintains (Claude Code's CLAUDE.md + file system)
9. **Self-improvement/learning**: None in Codeman; learning is delegated to CLI agents; Orchestrator can replan on phase failure but this is reactive, not learned
10. **Multi-agent orchestration**: Orchestrator distributes phases across multiple tmux sessions (team agents); animated parent-child connection lines in UI show agent relationships; `POST /api/orchestrator/start` accepts team config; up to N parallel agents (no hard cap documented)
11. **Model routing**: No model routing; model selection lives in each CLI tool's config; Codeman is model-agnostic by design
12. **Scheduling/daily-ops**: No built-in scheduler; respawn presets encode duration limits (60-480 min); `overnight-autonomous` preset enables 8-hour unattended runs; rate-limit auto-resume enables multi-day continuous operation across 5-hour Claude windows
13. **Deep-research capability**: N/A at Codeman level; delegates to CLI agent capabilities

## Reusable pattern(s)

**Harness-driver separation**: Agent intelligence lives in CLI tools; Codeman owns only lifecycle (spawn, watch, respawn, approve). This separation means you can swap the underlying agent without changing orchestration logic. For 420-ent: the meta-agent brain is separate from the harness that keeps it running.

**Multi-layer idle detection**: Four independent signals (completion string, AI inference, silence timer, token stability) voted together before triggering respawn. Single-signal idle detection is fragile; voting ensemble is robust. Direct pattern for 420-ent's loop watchdog.

**Circuit breaker on respawn**: Consecutive no-progress iterations trip the breaker to OPEN, halting autonomous loop. Prevents infinite cost burn on stuck agents. Essential for any 24-hour autonomous operation.

**HITL approval gate as state machine node**: `planning -> approval -> executing` is a first-class state, not an afterthought. The plan is a durable artifact (stored in state.json); approval is an API call, not a terminal prompt. This enables async HITL from phone/browser.

**Rate-limit auto-resume**: Parse reset timestamp from provider dialog, sleep, resume. Turns a hard stop into a transparent pause. Low-effort, high-value for overnight runs.

## Anti-pattern / pitfall

Context reset at respawn is blunt: full `/clear` + `/init` loses in-flight reasoning. Works for task-based workflows (each task is atomic) but breaks conversational or long-horizon reasoning sessions. Also: no execution-level sandbox; security is network-layer only; if tmux pane escapes, there's no containment.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Loop**: Respawn Controller + circuit breaker is the reference implementation for 420-ent's outer continuation loop; adopt the 4-signal idle detection + health score pattern directly
- **HITL**: Async approval gate via REST is the right pattern for 420-ent's human checkpoint; avoids blocking a terminal session
- **Memory**: Codeman's non-answer (state.json for harness state, CLI agent owns content memory) is itself a useful pattern: keep harness state separate from agent knowledge state

## Open questions / low-confidence items

- VERIFIED: REST API routes `POST /api/sessions/:id/input`, `GET /api/events` (SSE), `POST /api/orchestrator/{start|approve|status|stop}`, `POST /api/sessions/:id/respawn/{enable|stop}` all confirmed via repo page
- VERIFIED: Presets (solo-work, subagent-workflow, team-lead, ralph-todo, overnight-autonomous) confirmed with idle thresholds and duration limits
- UNVERIFIED: Maximum stable parallel agent count; no benchmark or stress-test data found
- UNVERIFIED: Whether Orchestrator replanning uses LLM inference or rule-based logic; "generates phased plans" implies LLM but not confirmed in source
- Low-confidence: QR auth described as addressing USENIX Security 2025 paper; plausible but could not cross-verify against the specific paper

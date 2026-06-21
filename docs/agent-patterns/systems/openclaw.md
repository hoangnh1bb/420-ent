# OpenClaw: pattern brief

- Repo: https://github.com/openclaw/openclaw | License: MIT | Language: TypeScript/Node.js (v24+) | Stars: ~380k as-of 2026-06-20 (seen on releases page; matches multiple independent sources; treat as approximate, not badge-verified)
- Maturity: Production, rapid release cadence (2026.6.8 latest stable; pre-release same week). 79k+ forks, 2k+ contributors. Moving to foundation structure (founder joined OpenAI).
- Surfaced where: GitHub most-starred project globally (passed React/linux). Lex Fridman ep. 491. Multiple HN front pages. Wikipedia article exists.
- Source links:
  - https://github.com/openclaw/openclaw
  - https://docs.openclaw.ai/reference/AGENTS.default
  - https://docs.openclaw.ai/gateway/heartbeat
  - https://github.com/openclaw/openclaw/blob/main/docs/gateway/heartbeat.md

## What it is

Local-first personal AI agent platform. Messaging-first UX: routes all interaction through WhatsApp, Telegram, Slack, iMessage, Discord, and 10+ others. Designed to run on your own machine (or server), with the Gateway as the central control plane for channels, sessions, tools, and events.

## Architecture summary

Gateway (central control plane) routes inbound channels/accounts/peers to isolated workspaces. Each workspace has per-agent sessions. Skill content stored at `~/.openclaw/workspace/skills/<skill>/SKILL.md`. Context assembled from SOUL.md (identity/tone) + AGENTS.md (behavioral SOP) + TOOLS.md (tool usage notes) + memory files, injected at session start. Skills loaded as compact name/description/path list; full SKILL.md read on-demand. Plugin isolation enforced via SDK boundary: plugins cross into core only via `openclaw/plugin-sdk/*`, documented barrels (`api.ts`, `runtime-api.ts`). Hot paths carry prepared facts forward to avoid re-discovery on each turn.

## 13-dimension extraction

1. **Context assembly**: Session-start injection of SOUL.md + AGENTS.md + TOOLS.md + MEMORY.md + daily logs. Skills inject as compact list (name, description, path) not full content. Hot-path facts prepared once, reused.
2. **Tool/skill registry**: ClawHub (cloud registry). Local skills at `~/.openclaw/workspace/skills/`. Bundled/managed/workspace tiers. Plugin SDK boundary enforced; no sibling-plugin or core-internal access.
3. **Permission/authority/HITL**: `dmPolicy: "pairing"` requires 8-char approval code from unknown senders; approved senders go to local allowlist. `dmPolicy: "open"` requires explicit `"*"` in allowlist. Layered: allow-all flag -> DM pairing list -> platform allowlist -> global allowlist -> deny. `/openclaw doctor` surfaces risky configs.
4. **Tool execution/sandbox/security**: Docker default sandbox with hardened flags (all caps dropped, `pids-limit: 256`, tmpfs `nosuid/noexec`, `no-new-privileges`). SSH and OpenShell backends available. Non-main sessions: allow bash/process/read/write/edit/sessions_*; deny browser/canvas/nodes/cron/discord/gateway. AGENTS.md / SOUL.md pre-load scanned for injection (invisible unicode, "ignore previous instructions", exfiltration patterns). Tirith pre-execution command analysis flags homograph URLs, pipe-to-interpreter.
5. **Loop control**: Runtime chat commands: `/status`, `/reset`, `/compact`, `/think <level>`, `/verbose on|off`, `/trace on|off`, `/usage`. Thinking level adjustable mid-run. Agent run terminal state normalized in `src/agents/agent-run-terminal-outcome.ts` (not re-derived in projections). Gather -> normalize -> decide -> act phase split preferred over nested conditions.
6. **Context management**: Memory uses daily logs (`memory/YYYY-MM-DD.md`) + durable MEMORY.md. Sessions: `sessions_list`, `sessions_history`, `sessions_send`. Gateway is process-stable (plugin metadata requires restart to reload). No freshness polling in hot paths.
7. **Recovery logic**: Auth profile rotation + fallbacks for model failover. `/reset` for session recovery. Early-return pattern splits gather/decide/act; avoids deep nesting that masks partial-failure states.
8. **Memory (episodic/semantic/procedural)**: Per-session isolation. Daily markdown logs (episodic). MEMORY.md durable facts (semantic). SOUL.md / USER.md identity + preferences (procedural). No FTS5 / vector search documented in primary sources.
9. **Self-improvement/learning**: Bundled/managed/workspace skill tiers suggest controlled promotion path but no formal promotion gate documented in primary sources. SKILL.md read on-demand. No Reflexion/DSPy integration found. LOW CONFIDENCE.
10. **Multi-agent orchestration**: Gateway routes channels to isolated agents (workspace + per-agent sessions). Multi-tenant separation. `sessions_send` enables cross-session messaging. Full multi-agent coordination protocol not documented in primary sources.
11. **Model routing**: `agent.model: "<provider>/<model-id>"` config. Auth profile rotation + fallbacks. Heartbeat supports model override (`agents.defaults.heartbeat.model`) to run cheaper model on idle checks.
12. **Scheduling/daily-ops/messaging**: HEARTBEAT.md-driven periodic agent turns (default 30m, configurable). Active hours window + timezone-aware scheduling. `isolatedSession: true` + `lightContext: true` drops context from ~100K to 2-5K tokens per heartbeat. Cron jobs + webhooks + Gmail Pub/Sub for event-driven triggers.
13. **Deep-research capability**: Browser tool bundled as core skill. Live Canvas for agent-driven visual workspace. No specialized research pipeline documented.

## Reusable pattern(s)

**HEARTBEAT.md as always-on daemon brain**: Separating the periodic idle-check from the full conversation context is the most reusable pattern here. Run heartbeat in isolated session with lightContext, point it at a minimal HEARTBEAT.md instruction file, and swap in a cheap model (Ollama/flash). Result: an always-on watcher that costs near-zero tokens per cycle but can escalate to full session when needed. Directly applicable to 420-ent's taste-filter daemon.

**Layered DM-pairing permission model**: Allow-all -> platform list -> global list -> default-deny, with time-limited pairing codes for unknown senders. Clean, composable, zero-runtime-state authority model.

**Plugin SDK boundary enforcement**: Plugins cross into core only through documented facades. Prevents the "one big god context" anti-pattern.

## Anti-pattern / pitfall

Pre-load scanning of AGENTS.md/SOUL.md does NOT cover skill content loaded at runtime. Demonstrated by the cron prompt injection vulnerability: malicious skill content loaded at execution time bypassed the scanner and ran with system-prompt-level authority in non-interactive (cron) mode. Risk is amplified in always-on / scheduled contexts where human is not present to catch anomalies.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Taste-Filter daemon**: HEARTBEAT.md isolated-session pattern is the direct model. 420-ent's taste-filter runs the same way: minimal instruction file, cheap model, isolated context, escalates when something crosses threshold.
- **Memory**: Daily log + durable MEMORY.md split (episodic/semantic) is simple and proven. No FTS5 needed for lighter workloads.
- **Loop**: Gather -> normalize -> decide -> act phase split is worth adopting. Terminal state normalization in one place (not re-derived per projection) prevents subtle divergence bugs.

## Open questions / low-confidence items

- Self-improvement / skill promotion gate: primary sources show no formal gate. Only mention is "bundled/managed/workspace" tiers. LOW CONFIDENCE that a promotion mechanism exists in production.
- Star count: multiple sources agree ~380k as-of June 2026 but the actual live GitHub badge value was not read directly. Mark as UNVERIFIED badge-value; cross-source consensus gives high confidence in order of magnitude.
- Multi-agent coordination beyond workspace isolation: no primary source documents a formal agent-to-agent protocol beyond `sessions_send`.
- Language breakdown: TypeScript confirmed as primary; full percentages not retrieved.
- OpenClaw under foundation governance post-Steinberger/OpenAI move: maintenance continuity unclear.

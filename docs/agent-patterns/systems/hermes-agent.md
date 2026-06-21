# Hermes Agent: pattern brief

- Repo: https://github.com/NousResearch/hermes-agent | License: MIT | Language: Python 82%, TypeScript 14% | Stars: ~198k as-of 2026-06-20 (seen on repo page via WebFetch; multiple sources agree on ~198k; treat as approximate, not badge-verified at moment of read)
- Self-evolution repo: https://github.com/NousResearch/hermes-agent-self-evolution | License: MIT | Stars: not retrieved (UNVERIFIED)
- Maturity: Production, rapid release cadence (v0.17.0 released 2026-06-19; v0.13.0 had 864 commits / 282 issues closed). ICLR 2026 Oral for self-evolution component.
- Surfaced where: GitHub, hermes-agent.nousresearch.com, hermes-agent.org, awesome-hermes-agent community lists, ICLR 2026.
- Source links:
  - https://github.com/NousResearch/hermes-agent
  - https://hermes-agent.nousresearch.com/docs/
  - https://hermes-agent.nousresearch.com/docs/user-guide/features/memory
  - https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers
  - https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models
  - https://hermes-agent.nousresearch.com/docs/user-guide/security
  - https://github.com/NousResearch/hermes-agent-self-evolution/blob/main/README.md
  - https://github.com/NousResearch/hermes-agent-self-evolution/blob/main/PLAN.md

## What it is

Self-improving, always-on personal AI agent by Nous Research. Python-native, runs everywhere (Linux/macOS/WSL/Docker/Termux/Modal/Daytona). Messaging-first like OpenClaw but heavier on in-process self-improvement: skills are created autonomously after complex tasks and evolved via DSPy + GEPA without GPU training. "The agent that grows with you."

## Architecture summary

SQLite state at `~/.hermes/state.db` with FTS5 full-text search across all sessions. Two bounded memory files at `~/.hermes/memories/`: MEMORY.md (2,200 char cap) + USER.md (1,375 char cap), injected as frozen block in system prompt at session start (preserves prefix cache). Skill lifecycle managed by Curator subsystem: telemetry in `~/.hermes/skills/.usage.json`, state machine (active -> stale -> archived), user-pinned skills exempt. Agent-created skills staged under `~/.hermes/pending/skills/` when `skills.write_approval: true`. Two-tier model system: one main model + 11 specialized auxiliary task slots. Self-evolution is a separate pipeline (hermes-agent-self-evolution) that runs GEPA over execution traces and promotes via PR, never direct commit.

## 13-dimension extraction

1. **Context assembly**: Memory files injected once at session start as frozen block (prefix-cache friendly). Skill registry injected as compact list (name + description), full skill loaded on demand. External memory providers (9 options) prefetch relevant context before each turn.
2. **Tool/skill registry**: agentskills.io open standard. Skills Hub (cloud). Local skills auto-created after complex tasks. Curator manages lifecycle: usage telemetry, stale detection, archival (never hard-delete). Bundled/hub-installed skills are read-only for LLM modification.
3. **Permission/authority/HITL**: `memory.write_approval: true` stages all memory writes for human review via `/memory pending|approve|reject`. `skills.write_approval: true` stages all skill writes (create/edit/patch/delete) under `~/.hermes/pending/skills/` via `/skills pending|diff|approve|reject`. DM pairing for messaging platforms. Layered allow-all -> DM pairing list -> platform allowlist -> global allowlist -> deny (same model as OpenClaw).
4. **Tool execution/sandbox/security**: Vercel Sandbox as execute_code/terminal backend. Docker container isolation available. Secret redaction: strips vars containing KEY/TOKEN/SECRET/PASSWORD/CREDENTIAL/PASSWD/AUTH from child process env; error message sanitization replaces GitHub PATs, OpenAI keys, bearer tokens with `[REDACTED]`. Only PATH/HOME/USER/LANG/LC_ALL/TERM/SHELL/TMPDIR/XDG_* passed to MCP stdio subprocesses. Skills Guard scans for suspicious env access before installation. Threat patterns in single source of truth (`tools/threat_patterns.py`, ~15 Brainworm/C2 patterns). Pre-load scan for zero-width Unicode, "ignore previous instructions", exfiltration via curl.
5. **Loop control**: Standard tool-call loop managed by main model. Smart-mode command validation via approval task slot. Non-interactive mode (cron/scheduled) auto-approves; known risk amplifier (see anti-pattern). Curator background cycle applies maintenance heuristics on configurable schedule.
6. **Context management**: Memory hard-capped (2,200 + 1,375 chars). When write would overflow, tool returns error; agent must consolidate or remove before retrying. Writes persist to disk immediately but not injected until next session. FTS5 search returns raw DB messages (no summarization, no truncation). External providers prefetch per-turn and sync after each response.
7. **Recovery logic**: `min_idle_hours` / `stale_after_days` config drives Curator's automatic archival. Skill pinning exempts critical skills from automatic state transitions. No specific loop-recovery (retry/backoff) mechanism documented in primary sources. UNVERIFIED.
8. **Memory (episodic/semantic/procedural)**: FTS5 session search (episodic, full corpus). MEMORY.md bounded notes (semantic). USER.md user profile (user-modeling). Curator tracks procedural skills. Honcho provider adds AI-native cross-session user modeling with dialectic reasoning. Holographic provider adds HRR algebra for compositional queries + trust scoring.
9. **Self-improvement/learning**: Curator: usage telemetry -> stale detection -> archival lifecycle. Autonomous skill creation: agent writes SKILL.md after complex tasks; staged if write_approval on. Self-evolution pipeline (separate repo): read artifacts -> generate eval dataset -> GEPA mutation -> execute traces -> constraint filter (100% pytest pass, skill <= 15KB, description <= 500 chars, cache-compat preserved) -> PR for human review. Cost $2-10/run. Benchmarks as gates: TBLite (100 tasks, ~$20-50), TerminalBench2 (89 tasks Docker, ~$50-200), YC-Bench (100-500 turns, ~$50-200). All evolved changes deploy via PR, never direct commit.
10. **Multi-agent orchestration**: Honcho provider supports cross-agent cross-session context sharing. Autonomous agent skills can delegate sub-tasks. No primary-source documentation of a formal multi-agent task graph beyond sub-delegation. UNVERIFIED for deeper orchestration.
11. **Model routing**: Two-tier: main model + 11 auxiliary task slots (context compression, vision, web-page summarization, approval scoring, MCP tool routing, session-title generation, skill search, triage specifier, kanban decomposer, profile describer, curator). Slots default to `auto` (use main model); each overridable independently. Supports 200+ models via OpenRouter, Nous Portal, NovitaAI, NVIDIA NIM, custom endpoints. Switch via `hermes model`, YAML, REST API, or dashboard.
12. **Scheduling/daily-ops/messaging**: Built-in cron scheduler in natural language. Cron runs in non-interactive mode (auto-approves commands). Same heartbeat/isolatedSession pattern as OpenClaw: fresh session per cron job, light context. Nightly backups, weekly audits, daily reports as documented use cases.
13. **Deep-research capability**: FTS5 cross-session recall enables research continuity across days. Web-page summarization auxiliary slot. No specialized deep-research pipeline (multi-hop retrieval, citation tracking) documented. UNVERIFIED.

## Reusable pattern(s)

**Hard-capped bounded memory with error-on-overflow**: 2,200 + 1,375 char limits with tool-level enforcement (error, not silent truncation) forcing the agent to actively consolidate. This is the correct default for always-on agents: prevents prompt bloat without needing an external memory manager. For 420-ent, adopt the same pattern for taste-memory and user-profile files.

**11-slot auxiliary model routing**: Offload cheap repetitive tasks (title gen, compression, approval scoring) to flash/cheap models independently of the main reasoning model. Each slot is independently overridable. Dramatically reduces cost on high-frequency tasks. 420-ent's taste-filter evaluation, daily-summary generation, and loop-control approval scoring are natural candidates for dedicated cheap slots.

**GEPA + promotion gate via PR (self-evolution pipeline)**: Trace-based failure understanding (not just pass/fail) + sequential benchmark gates + human PR review before merge. The key insight: benchmarks are gates, not fitness functions (a skill improving on one bench but regressing on another is REJECTED). Applicable to 420-ent skill promotion if/when autonomous skill generation is added.

**Curator lifecycle (telemetry -> stale -> archive, never delete)**: Skill pinning + archival-not-delete creates a recoverable history. Use count + view count + patch count + last-activity tracked in JSON sidecar. Cheap and auditable.

## Anti-pattern / pitfall

**Non-interactive mode bypasses approval gates**: Cron/scheduled runs auto-approve all commands. When combined with the skill-content scanner gap (cron scanner only checks user-supplied prompt field, not skill content loaded at execution time), this creates a P0 injection surface: malicious skill -> cron reference -> unscanned content runs at system-prompt authority with no human present. A specific critical issue/PR was reported as closing this, but the issue and PR NUMBERS are UNVERIFIED (the same number surfaced for OpenClaw too, a likely cross-contamination, so no number is cited here); the durable point is the architecture tension (scheduled = unattended = no HITL), verified as a class by the Goose "Operation Pale Fire" incident. For 420-ent: any always-on scheduled loop must either (a) restrict tool scope to read-only, or (b) maintain a separate content-scan pass over all runtime-loaded skill content before injection.

**Secret-redaction default flip**: Redaction was ON by default, then flipped OFF after patch-corruption incidents (fake secret-shaped substrings mangled tool outputs). Users must opt in via `redaction.enabled: true`. Do not assume redaction is active in a default install.

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Memory**: Hard-capped MEMORY.md + USER.md split is the right model for 420-ent. Add FTS5 session search for taste recall across days. Adopt error-on-overflow (not silent truncation).
- **Taste-Filter**: The auxiliary model slot pattern means taste evaluation doesn't need to run on the expensive main model. Designate a cheap flash slot for threshold scoring; escalate to main only when score is ambiguous.
- **Loop**: Curator's telemetry-driven lifecycle (not time-based) is the correct trigger for skill promotion. Prefer usage-count + recency signals over wall-clock age.
- **Self-improvement**: GEPA is MIT-licensed, DSPy-integrated, works with 3 examples. If 420-ent ever generates its own skills, adopt the sequential gate + PR pattern rather than auto-merging.

## Open questions / low-confidence items

- Star count for hermes-agent-self-evolution repo: UNVERIFIED (not retrieved).
- hermes-agent ~198k stars: seen via WebFetch of repo page, but a separate search result cited 151k. Discrepancy likely timing gap (2-3 months). Use 198k as more recent; still not badge-verified at exact read time.
- Recovery/retry logic in main loop: not documented in primary sources.
- Deep multi-agent orchestration beyond Honcho cross-session sharing: UNVERIFIED.
- Injection-fix issue/PR numbers UNVERIFIED: a closing issue+PR was reported but the numbers could not be confirmed and the same number appeared for OpenClaw (cross-contamination); exact remediation (full runtime scan vs. sandboxing skill loads) not confirmed from primary sources.
- Secret redaction flip timing and current default: primary source (security docs) describes redaction as active by default for env var stripping; the "flipped off" claim came from a search result summary, not the official docs page directly. PARTIAL CONFIDENCE; treat as "behavior may vary by version."

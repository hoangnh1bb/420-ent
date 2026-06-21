# Brief: Agentic Systems / Harness Pattern-Extraction Research (for 420-ent)

Paste the compact GOAL (separate) into the goal skill; it points here. Read and follow this brief exactly.

## MISSION & FRAMING

Survey the open-source agentic / agent-harness landscape and extract reusable ARCHITECTURE PATTERNS to inform the design of "420-ent" (the operator's planned meta-agent = build a Taste-Filter layer + upgrade the Memory/learning layer ON TOP of the existing autopilot + Claude Code stack).

CRITICAL FRAMING: this is **pattern extraction and architecture learning, NOT a foundation/tool hunt.** The operator's own `docs/ai-founder/07-anti-patterns.md` flags "tool-chasing" and "harness-shaving" as failure modes. So: extract how these systems are BUILT (the reusable patterns, the pitfalls), NOT "which one should we adopt." Output is knowledge, not a buy recommendation. Do NOT recommend replacing autopilot + Claude Code.

## WHAT GOOD LOOKS LIKE

For each surveyed system: identify the reusable pattern, the anti-pattern/pitfall, and map it to the operator's harness model. Then synthesize the cross-cutting patterns worth learning from.

## PATTERN TAXONOMY (extract these dimensions for every system)

Anchor on the operator's `docs/ai-founder/04-harness.md` 8-component model, plus learning + orchestration:
1. Context assembly (how they build the prompt/context, persona injection)
2. Tool/skill registry & extensibility (how tools/skills are defined, added)
3. Permission / authority / HITL model (allow/deny/approval gates, how granular)
4. Tool execution & sandbox/security model
5. Loop control (when to stop/retry/iterate; Ralph-style loops)
6. Context management (token limits, compaction, memory windowing)
7. Recovery logic (error handling, escalation)
8. Session + long-term MEMORY (episodic/semantic/procedural; storage; retrieval)
9. SELF-IMPROVEMENT / learning (skill-writing, Reflexion, DSPy/GEPA, promotion gates, human-in-loop curation)
10. Multi-agent ORCHESTRATION (supervisor/worker, plan-execute, deer-flow style, parallelization)
11. Model routing (multi-model, task-to-model)
12. Scheduling / daily-ops / messaging interface
13. Deep-research capability (plan -> search -> synthesize, citation/verification)

## CANDIDATE SYSTEMS (seed list; DISCOVER MORE)

Must cover: OpenClaw (openclaw/openclaw), Hermes Agent (NousResearch/hermes-agent + hermes-agent-self-evolution), ByteDance deer-flow (bytedance/deer-flow), gptme, OpenHands, SWE-agent, Aider, Goose (block/goose), Codeman (Ark0N/Codeman), claude-flow/ruflo (ruvnet).

Also evaluate if relevant: Cline / Roo-Code, OpenManus / MetaGPT, Suna, Khoj, smolagents, Letta (MemGPT), OpenAI Agents SDK, claude-squad, tmux-orchestrator, AutoGPT successors, Devika, Trae, Manus (note if closed).

DISCOVERY: actively search GitHub (trending/awesome lists), Reddit (r/LocalLLaMA, r/AI_Agents, r/ChatGPTCoding, r/selfhosted), X/Twitter threads, and HN for other notable open-source agentic systems mentioned mid-2026. Add any high-signal ones you find. Note where each was surfaced.

## SOURCE DISCIPLINE (the operator and prior research got burned by bad data)

- PRIMARY sources only for facts: the GitHub repo (README, docs, ARCHITECTURE, source layout), official docs, real GitHub issues/discussions, and real HN/Reddit/X threads.
- SEO-spam / content-farm blogs (random ".ai" blog domains, "ultimate guide 2026" posts) are SUSPECT. Do not rely on them for facts. 
- Star counts, "fastest-growing" claims, CVE numbers: verify against the actual repo / a credible source, or mark UNVERIFIED. Do NOT state shaky numbers as fact.
- Cross-reference 2+ sources before asserting. Mark low-confidence items.

## OUTPUT (write to docs/420-ent/agent-patterns/)

1. `pattern-catalog.md` — the cross-cutting patterns organized by the 13 taxonomy dimensions. For each pattern: what it is, which systems use it, when it works, the pitfall, and whether/how it could inform 420-ent's Taste-Filter / Memory / loop (mapped to the 04-harness 8 components). This is the main deliverable.
2. `systems/<name>.md` — one short brief per surveyed system: what it is, architecture summary, the reusable pattern(s), the anti-pattern, license, language, maturity (honest), where it was surfaced (GitHub/Reddit/X/HN), source links. Keep each tight.
3. `synthesis.md` — top patterns worth learning from for 420-ent (ranked), explicit "do NOT adopt as foundation" reminder, and a short list of designs to borrow vs avoid. End with open questions.

## CONSTRAINTS

- Tools: WebSearch + WebFetch + reading repos. DO NOT use the `gemini` CLI (free quota unreliable, errors).
- 16GB RAM machine: no heavy local commands, no cloning/building. If you spawn sub-agents, keep them few and scoped with explicit targets.
- Writing style (operator rule): no em dashes, no double-hyphens. Concision over grammar.
- Read-only research. No code changes. No commits. Do not stage plans/. Markdown output only under docs/420-ent/agent-patterns/.
- Stay in scope: patterns + knowledge, not a foundation recommendation.

## ACCEPTANCE CRITERIA (verify before done)

1. pattern-catalog.md covers all 13 taxonomy dimensions, each with >=2 systems cited.
2. systems/ has a brief for every must-cover system (10) plus >=3 discovered ones, each with source links + honest maturity + surfaced-where.
3. Every factual claim cites a primary source or is marked UNVERIFIED; no unverified star/CVE numbers stated as fact.
4. synthesis.md ranks borrow-worthy patterns, maps them to 420-ent's Taste-Filter + Memory + loop, and explicitly reaffirms "do not replace autopilot + Claude Code".
5. Each file ends with "Open questions / low-confidence items".

## REPORT BACK

Summary: systems covered (must-cover + discovered), top 5 patterns worth learning, systems flagged as hype/astroturf or insecure, and exactly what you covered vs sampled/skipped.

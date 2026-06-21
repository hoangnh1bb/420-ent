# Suna (Kortix): pattern brief

- Repo: https://github.com/kortix-ai/suna | License: Apache-2.0 (UNVERIFIED; listed as "open source, self-hostable"; LICENSE file exists but type not confirmed from source) | Language: TypeScript 87.8%, Python, Shell | Stars: ~19.9k (verified 2026-06-20)
- Maturity: Early production. Rapid growth (3.4k forks). Self-hostable via Docker Compose. Active development with cloud + self-hosted deployment paths.
- Surfaced where: r/selfhosted "Manus alternative" threads post-March 2025; r/AI_Agents "open source generalist agent" discussions; awesome-ai-agents-2026 GitHub list (https://github.com/caramaschiHG/awesome-ai-agents-2026); Medium writeups citing it as Manus open-source replication.
- Source links: https://github.com/kortix-ai/suna | https://aiadoptionagency.com/suna-ai-the-open-source-generalist-agent-revolutionizing-task-automation/

## What it is

Open-source generalist AI agent by Kortix. Positioned as self-hostable Manus alternative. Each task runs in an isolated Docker container with browser automation, code execution, file management, and API integration. Distinguishing characteristic: "git-repository-as-company" philosophy; projects are versioned repos containing agents, skills, and runtime config; sessions run on branches; work merges to main only via human-approved change requests.

## Architecture summary

Three-layer model: (1) Agents = markdown persona files with scoped tool access; (2) Skills = reusable encoded procedures shared across sessions; (3) Sessions = disposable microVM Linux sandboxes on isolated git branches. Task execution modes: on-demand, human-assisted, fully automated (cron or webhook trigger). Integration surface: MCP, OpenAPI, GraphQL, raw HTTP, 3,000+ app connectors (UNVERIFIED count). Change-request-gated merge: all agent mutations reach main only through reviewed PRs. Secrets management: encrypted, per-person/group scoped, injected at runtime. Stack: TypeScript frontend/orchestration, Python agent logic, Docker for sandboxing.

## 13-dimension extraction

1. **Context assembly**: Agent personas defined as markdown files; scoped tool access defined per-agent; session context = branch state + task instructions
2. **Tool/skill registry**: Skills as versioned repo files (reusable across agents); MCP + OpenAPI + GraphQL + raw HTTP as integration primitives; 3k+ app connectors (UNVERIFIED)
3. **Permission/authority/HITL**: Change-request gate is the primary HITL; no agent mutation reaches main without human review. On-demand and human-assisted modes add pre-execution approval.
4. **Tool execution and sandbox**: microVM Docker container per session; browser automation, code execution, file ops all sandboxed; sandbox builder in repo (`pnpm dev:sandbox`)
5. **Loop control**: Session runs until task complete or human intervenes; three automation levels (on-demand, assisted, fully automated) control loop autonomy
6. **Context management**: Git branch IS the context; all session state committed to branch; human can inspect full history at any point
7. **Recovery logic**: Branch-per-session means recovery = checkout previous commit; change-request gate prevents bad state from reaching main
8. **Memory**: Skills repo = procedural memory (encoded procedures); git history = episodic memory; no explicit semantic/vector memory layer documented
9. **Self-improvement/learning**: Agents described as "self-modifying" (can update their own persona/skill files); mechanism specifics UNVERIFIED
10. **Multi-agent orchestration**: Parallel agents each in isolated sandboxes on separate branches; thousands of concurrent instances claimed (UNVERIFIED at that scale); no native inter-agent communication protocol documented
11. **Model routing**: Not documented from primary sources; inferred to support multiple providers via TypeScript backend (UNVERIFIED)
12. **Scheduling/daily-ops/messaging**: Cron triggers, signed webhooks, Slack/chat bot deployment natively supported; fully automated mode for background workflows
13. **Deep-research**: Browser automation + API integration + code execution in sandboxed session covers research workflows; no dedicated research pipeline beyond general tool access

## Reusable pattern(s)

**Git-branch-as-session-state.** Each agent session lives on its own branch. All mutations are commits. Pause = current branch HEAD. Resume = checkout branch. Review = diff against main. Merge = PR approval. This makes the entire git history an audit trail and the branch model the isolation mechanism simultaneously. No extra state store needed.

**Change-request-gated mutation.** Agent work never auto-merges. Every session's output goes through a PR/change-request review before touching main. This is the strongest HITL pattern of the four systems reviewed; mutation cannot escape review even in fully-automated mode.

**Skill-as-versioned-file.** Skills are files in the project repo, versioned alongside agents and config. Promotes reuse across agents, diffability, and rollback. Contrast with smolagents tools (in-process Python objects) or Cline MCP servers (external processes); skills here are repo artifacts.

## Anti-pattern / pitfall

**"3,000+ apps in a click" is marketing language.** Integration breadth is UNVERIFIED from primary source code. Actual connector quality and maintenance burden are unknown. Treat as aspirational until confirmed by reading connector implementations.

**microVM overhead per session.** Spinning a Docker container per task adds latency and resource cost. For lightweight tasks (a quick file read, a single API call), this is over-engineered. The sandbox-everything default trades startup cost for safety; acceptable for long-running generalist tasks, wasteful for short-lived tool calls.

**Self-modifying agents are a double-edged sword.** If agents can update their own persona/skill files, a compromised or hallucinating agent can corrupt its own future behavior. The change-request gate partially mitigates this but only if self-modifications also go through review (UNVERIFIED).

## Relevance to 420-ent (Taste-Filter / Memory / loop)

- **Memory**: Git-branch-as-session-state + skills-as-versioned-files is the strongest memory pattern found. Directly applicable to 420-ent's taste persistence: taste-rubric.md, anti-patterns-blocklist.md etc. as versioned skill files.
- **HITL**: Change-request gate is the gold standard for authority policy. 420-ent's `authority-policy.md` should reference this pattern for high-stakes mutations.
- **Orchestration**: Branch-per-agent isolation is the correct primitive for parallel 420-ent sessions (reinforces existing `feedback_parallel_agent_discipline.md`).
- **Loop**: Three automation levels (on-demand / assisted / automated) maps cleanly to 420-ent's escalation tiers.

## Open questions / low-confidence items

- License type UNVERIFIED; repo says "open source" but specific SPDX identifier not confirmed.
- "Self-modifying agents" mechanism not confirmed from primary source; may be aspirational docs language.
- "Thousands of concurrent instances" claim UNVERIFIED; no infrastructure benchmarks found.
- Star count growth rate not tracked; 19.9k at time of writing suggests strong traction but trajectory unclear.
- Relationship to Kortix (the parent brand) vs Suna (the agent) is conflated in some sources; the repo appears to be a rebrand/pivot.

# OpenHands: pattern brief

- Repo: https://github.com/All-Hands-AI/OpenHands | License: MIT (software-agent-sdk confirmed MIT; main repo license unconfirmed in public README) | Language: Python 63.6%, TypeScript 34.8% | Stars: ~77.8k (as of 2026-06-20) UNVERIFIED (star count from GitHub repo page scrape; may include Agent Canvas product rebranding inflation)
- Maturity: Production-grade platform. Formerly OpenDevin. Active; commercial cloud offering exists (OpenHands Cloud). Core agent code migrated to separate software-agent-sdk repo (828 stars). Platform layer (Agent Canvas) is now the flagship product.
- Surfaced where: Must-cover seed; formerly "OpenDevin"; largest open-source coding agent by star count
- Source links: https://docs.openhands.dev/usage/architecture/runtime, https://docs.openhands.dev/usage/architecture/backend, https://github.com/All-Hands-AI/OpenHands, https://github.com/OpenHands/software-agent-sdk

## What it is

Full-stack autonomous software engineering platform. Combines a Docker-sandboxed runtime, an event-stream agent loop, a browser/Jupyter-capable execution environment, and a web UI (Agent Canvas). Primary agent is CodeActAgent: combines code execution + file editing + bash in one action space. Agent SDK recently extracted into standalone repo for embedding in other systems.

## Architecture summary

Client-server: TypeScript frontend SPA communicates via HTTP/WebSocket with Python backend. Backend core: EventStream (central bus) receives agent Actions, dispatches to Runtime (Docker container via REST), receives Observations, returns to agent. Container image is built by OH at startup: base image -> OH Runtime Image (ActionExecutionServer injected). Within container: bash shell + Jupyter plugin + browser plugin + optional VS Code plugin. Agent loop: Agent.step() produces Action -> EventStream -> ActionExecutionClient -> REST -> ActionExecutionServer in container -> Observation returns upstream. Three runtime modes: Docker (default), Local (no sandbox), Remote. Multi-agent: agent can emit AgentDelegateAction to spawn a sub-agent; parent waits for AgentFinishAction from child.

## 13-dimension extraction

1. **Context assembly**: System prompt + full EventStream history (actions + observations as serialized events) + optional task context. No repo map; agent reads files via bash/file tools. Context grows unbounded unless truncated; no documented summarization in public sources.
2. **Tool/skill registry**: CodeActAgent uses an action space (bash, file edit, browser, Jupyter) rather than a plugin registry. software-agent-sdk exposes FileEditorTool, TerminalTool, TaskTrackerTool as first-class objects. New tools registered as PluginRequirement on agent class definition.
3. **Permission / HITL model**: GUI mode: user can type into chat mid-run to interrupt or redirect. No formal approval gates documented. Docker sandbox is the primary safety boundary. Agent Canvas adds workflow-level HITL via scheduled/webhook triggers with human review before merge (implied by GitHub integration).
4. **Tool execution / sandbox**: Docker container with three volume modes (bind mount, named volume, copy-on-write overlay). ActionExecutionServer (REST) inside container. Agent cannot escape sandbox boundary. Image rebuilt per run with three-tier tagging (versioned/lock/source) to optimize cache hits.
5. **Loop control**: Agent.step() called repeatedly until AgentFinishAction emitted or max_iterations hit. AgentDelegateAction pauses parent loop until child finishes. No documented backoff or retry count per error beyond re-querying the model.
6. **Context management**: EventStream grows with every action/observation. No summarization documented. Practical limit: model context window. This is a known weakness; no public solution in current docs.
7. **Recovery logic**: Model re-queries on error observation. No structured retry count in public docs. For sandbox errors, observation includes stderr; agent decides whether to retry or abandon. No automatic escalation.
8. **Memory**: No persistent cross-session memory in core agent. EventStream is session-scoped. No semantic/episodic store in public architecture. Agent Canvas automation server implies session state persisted for scheduled jobs but no retrieval mechanism documented.
9. **Self-improvement / learning**: None documented in public sources. No trajectory promotion, no DSPy, no Reflexion. The platform collects analytics but no runtime self-improvement loop visible.
10. **Multi-agent orchestration**: AgentDelegateAction is the canonical pattern: parent agent emits delegate action naming a sub-agent type + task; EventStream routes to child agent; child runs to AgentFinishAction; result returned to parent. Enables specialist routing (e.g., BrowsingAgent, VerificationAgent). Agent Canvas manages multiple independent agent sessions via REST API, not true orchestration.
11. **Model routing**: Single LLM config per agent session. No dynamic routing by task type within a run. Agent Canvas allows different backend configs per session but that is user-level selection, not automatic routing.
12. **Scheduling / daily-ops**: Agent Canvas Automation Server: event-triggered (webhooks from GitHub, Slack, Linear) or scheduled. REST API for programmatic dispatch. Slack/GitHub/Linear integrations for messaging interface. This is the strongest scheduling story of the three systems.
13. **Deep-research capability**: BrowsingAgent sub-agent provides web browsing. No structured plan->search->synthesize pipeline documented. Browser access exists but is a tool, not a research loop.

## Reusable pattern(s)

**EventStream as universal bus**: Every action and observation is a typed event on a central stream. Agent reads history by replaying events. This decouples the agent loop from the runtime: swap Docker for local or remote without changing agent code. Enables audit trail, replay, and future retrieval-augmented history.

**AgentDelegateAction for specialist routing**: Parent agent emits a typed delegation with task description; framework routes to a named specialist agent class; result flows back as an event. Clean multi-agent without explicit orchestration logic in the parent. Pattern is composable and schema-driven.

**Docker image layering for fast sandbox startup**: Base image + OH runtime layer with three-tier tagging (versioned/lock/source) means cache hits on the OH layer even when base changes. Startup is fast after first build. Applicable to any system needing reproducible sandboxed environments.

## Anti-pattern / pitfall

EventStream grows unbounded; no documented summarization means long-running agents hit context limits with no graceful degradation. The core agent code migrating to a separate SDK repo (software-agent-sdk, 828 stars vs 77.8k for main repo) creates a documentation split: platform docs don't reflect SDK internals accurately. Builders targeting the SDK hit undocumented behavior.

## Relevance to 420-ent

- **Taste-Filter**: AgentDelegateAction pattern is directly applicable for 420-ent's taste-filter sub-agent dispatch: emit a delegate action with a typed task, receive typed result. No coupling between orchestrator and specialist.
- **Memory**: EventStream approach is sound for session-scoped memory; 420-ent needs to add a retrieval layer on top (semantic search over historical events) that OpenHands lacks.
- **Loop**: Scheduling/webhook integration (Agent Canvas) is the most mature daily-ops model of the three systems. 420-ent's "always-on" requirement maps directly to the Agent Canvas Automation Server pattern.

## Open questions / low-confidence items

- Main repo license not confirmed from public README. software-agent-sdk is MIT; assume main repo MIT but UNVERIFIED.
- Star count (77.8k) may include pre-rebranding OpenDevin stars and Agent Canvas product period; not normalized. UNVERIFIED.
- AgentDelegateAction details (schema, routing mechanism) inferred from backend architecture doc; not confirmed from source code. LOW CONFIDENCE.
- EventStream summarization: absence in docs may mean it exists but is undocumented, or that it genuinely does not exist. UNVERIFIED.
- Whether Agent Canvas Automation Server is open-source or cloud-only not confirmed.

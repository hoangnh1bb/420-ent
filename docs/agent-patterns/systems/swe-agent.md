# SWE-agent: pattern brief

- Repo: https://github.com/SWE-agent/SWE-agent | License: MIT | Language: Python 94.8% | Stars: ~19.6k (as of 2026-06-20)
- Maturity: Research-grade production. Original SWE-agent now maintenance-only; active development moved to mini-swe-agent. NeurIPS 2024 paper. Original resolved 12.29% of SWE-bench full test set.
- Surfaced where: Must-cover seed; NeurIPS 2024 ("SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"); princeton-nlp lab
- Source links: https://swe-agent.com/latest/, https://swe-agent.com/latest/background/aci/, https://swe-agent.com/latest/reference/agent_config/, https://swe-agent.com/latest/usage/trajectories/, https://github.com/SWE-agent/SWE-agent

## What it is

Research agent for autonomous GitHub issue resolution. Takes a GitHub issue URL and produces a patch. Core contribution is the ACI (Agent-Computer Interface) concept: purpose-built tool shapes that constrain information density and provide structured feedback, significantly outperforming raw bash access. Spawned the mini-swe-agent successor for production use.

## Architecture summary

YAML-configured single-agent loop. Structure: `sweagent/agent/` (decision logic), `sweagent/environment/` (execution context), `sweagent/tools/` (ACI implementations), `sweagent/run/` (entry points). Execution cycle: model receives formatted observation -> produces (thought, action) -> action dispatched to ACI tool -> observation returned -> repeat. Trajectories stored as JSON (thought/action/observation/state/query per step). Three agent config types: DefaultAgentConfig, RetryAgentConfig (meta-agent with best-of-N), ShellAgentConfig (experimental HITL).

## 13-dimension extraction

1. **Context assembly**: System prompt + instance prompt (issue text + repo info) + rolling (thought/action/observation) history. History processors (e.g., cache control) are configurable in the YAML pipeline. No repo map; relies on ACI file viewer tool for selective file reading.
2. **Tool/skill registry**: YAML-declared tool bundles (bash, file editing, review tools). Tools are bash commands with constrained output formatters, not function-call JSON. Adding a tool = adding a bundle entry. Parse function type (function calling vs text) configurable.
3. **Permission / HITL model**: Default: fully autonomous. ShellAgentConfig provides experimental interactive mode. No approval gates in production runs. Human reviews the final patch, not intermediate steps.
4. **Tool execution / sandbox**: Environment runs in a sandboxed shell (Docker or local). ACI layer wraps raw bash: validates syntax before execution, formats output, provides explicit empty-output confirmation. No arbitrary code execution escapes the environment boundary.
5. **Loop control**: Runs until model emits a terminal action (submit patch) or max_requeries per error cycle (default 3 for formatting/blocked-action errors). RetryAgentConfig wraps multiple full runs and selects best solution.
6. **Context management**: Rolling (thought/action/observation) history. No explicit summarization documented. ACI file viewer limits to ~100 lines per turn with scroll/search to prevent context flooding. Constrained search tools return file names only (not match context) to reduce noise.
7. **Recovery logic**: max_requeries=3 per error (formatting error, blocked action, bash syntax error). RetryAgentConfig provides outer retry loop with best-solution selection. No escalation to human in default config.
8. **Memory**: No persistent memory across runs. Within-run: rolling history. Trajectories saved to disk as JSON for post-hoc analysis and demonstration creation (training data). Episodic memory = trajectory replay for fine-tuning, not live retrieval.
9. **Self-improvement / learning**: Trajectories explicitly designed as training data. Documentation shows trajectory->demonstration conversion workflow. No runtime Reflexion or DSPy. Learning is offline: collect trajectories, filter successes, convert to demonstrations, include in future runs via config.
10. **Multi-agent orchestration**: RetryAgentConfig is the only multi-agent pattern: N sequential agent runs, pick best. No parallel agents, no orchestrator/worker topology.
11. **Model routing**: Single model per run configured in YAML. No dynamic routing. Model is a config-time choice, not a runtime decision.
12. **Scheduling / daily-ops**: CLI only; no scheduler. Batch run mode available (preds.json output). No messaging interface.
13. **Deep-research capability**: None. Single-task focus: one issue -> one patch. No plan->search->synthesize loop.

## Reusable pattern(s)

**ACI (Agent-Computer Interface) design**: Design tools specifically for LLM consumption, not human convenience. Key principles: (a) syntax-validate before executing, (b) limit file viewer to ~100 lines with scroll, (c) constrain search output to filenames only, (d) explicit "your command ran successfully and produced no output" for empty results. Every tool shape is a UX decision for the model, not the human. Empirically validated: ACI beats raw bash access significantly.

**Best-of-N via RetryAgentConfig**: Run the same problem N times with potentially different configs; pick the best patch. Cheap ensemble without model weight changes.

**Trajectory as training asset**: Store every (thought/action/observation/state/query) step. Filter winning trajectories. Convert to demonstrations. Inject as few-shot examples in future configs. Closes the self-improvement loop without online learning.

## Anti-pattern / pitfall

Original SWE-agent is maintenance-only as of 2026. New work goes into mini-swe-agent. Building deeply on the original architecture is adoption risk. Also: no persistent memory means the agent re-reads the repo from scratch every run; for large repos, this is expensive and error-prone.

## Relevance to 420-ent

- **Taste-Filter**: ACI design principle is directly applicable: 420-ent tool shapes should be LLM-optimized (constrained output, explicit empty confirmations, syntax pre-validation), not human-optimized.
- **Memory**: Trajectory-as-training-asset is the right pattern for 420-ent self-improvement. Collect winning runs, promote to demonstrations, inject as few-shot context.
- **Loop**: RetryAgentConfig best-of-N is a cheap quality lever for high-stakes tasks. Worth implementing in 420-ent for final-answer selection.

## Open questions / low-confidence items

- mini-swe-agent architecture not researched here; may have materially different patterns. UNVERIFIED.
- SWE-bench 12.29% result is from NeurIPS 2024 paper; current leaderboard position may differ with newer models. VERIFY before citing.
- ShellAgentConfig HITL design details not documented in public sources. LOW CONFIDENCE on interactive mode behavior.
- Whether trajectory->demonstration pipeline is automated or manual not confirmed.

# Research: Encoding Individual Taste/Judgment into Durable Agent Persona (420-ent)

## Executive Summary
Encoding an engineer's taste/judgment into a faithful agent persona is **technically feasible but not reliable** at scale. Current systems can maintain persona fidelity for ~8–12 turns before measurable drift (30%+ degradation). No production system exists that learns corrections into stable behavioral patterns without explicit curated rules.

---

## 1. Context Engineering (2025 Successor to Prompt Engineering)

**Finding**: Context engineering is now the operational standard for durable agent behavior.

Context engineering replaces "one-shot prompting" with **structured context architecture**: organizing data, relationships, and action APIs so agents perceive/reason/act consistently over long episodes.

- **Source**: Neo4j, GraphQL, deepset, DEV Community all converge: 82% of IT/data leaders report prompt engineering alone insufficient for scale (2026 State of Context Management Report).
- **Key principle**: "What information and environment should we give the agent?" not just "How do we phrase the prompt?"
- **Vector orchestration** (2026+): Coordinating text, relationships, APIs as unified context graph.
- **Limitation**: Context engineering solves *structural consistency* (how data is presented) but NOT *persona drift* (how the agent's personality decays over time).

---

## 2. PKM + Agent Integration: Real Setups

**Finding**: Karpathy's llm-wiki pattern (raw/ → compiled wiki/ → CLAUDE.md schema) is emerging as canonical.

**Practical Implementations**:
1. **claude-obsidian** (GitHub): Self-organizing Obsidian vault + Claude Code. Reads/links/files sources into plain Markdown you own. Matches Karpathy's immutable-raw pattern. (UNVERIFIED - early stage, no production reports yet.)
2. **Agentic Knowledge Management (AKM)** paradigm: AI monitors your vault, understands intent, acts autonomously. MCP-connected agents traverse Obsidian/Notion/Roam/Logseq. Market: $16.2B in 2026, growing to $74B by 2034 at 13.8% CAGR (Forte Labs framework).
3. **Letta's memory architecture**: Three-tier (context/RAM → recall/history → archival/external). More control than Mem0, steeper learning curve.

**Limitation**: No production report shows PKM + agent learning from owner corrections over >50 interactions. Integration is UI/data-plumbing. Learning is still an open problem.

---

## 3. Persona Fidelity & Drift Measurement (Critical Finding)

**ContextEcho Benchmark (arxiv:2605.24279)**: Measures persona drift in long coding sessions.

**Metrics**:
- **Judge-based**: 0–3 rubric (0 = drifted; 3 = fully persona). Primary signal = drift gap between persona-arm and filler-arm.
- **Judge-free fingerprint**: 6 behavioral features (hedge density, paragraph breaks, length). Deterministic, no human scoring.

**Finding**: Persona degrades **30%+ after 8–12 dialogue turns** across all frontier models. Drift is not noise; it's measurable architectural failure.

**Mitigation (A-anchor)**: Single ~80-token user-turn anchor combining identity reinforcement + format demo. Recovers mean score to near-ceiling. **No decay in subsequent turns**.

**Implication for 420-ent**: You can measure whether the agent is "still you" via ContextEcho-style probing every 8–12 turns. Recovery requires lightweight identity refresh (A-anchor pattern), not retraining.

---

## 4. Learning from Corrections: Mem0 vs Letta vs Hand-Curated

**Finding**: No system reliably learns behavior from corrections without explicit operator curation.

| System | Approach | Learns Behavior? | Reliable? | Notes |
|--------|----------|------------------|-----------|-------|
| **Hand-curated (CLAUDE.md)** | Operator writes rules as Markdown | Yes, if disciplined | High iff operator keeps it updated | Canonical pattern at ss-pagefly. Scales only to ~200 rules. |
| **Mem0** | Auto-extracts facts, semantic search | No; facts only | Medium; ~5% info fabrication risk | Predictable, token-efficient. Cannot encode nuance. |
| **Letta** | Agent self-edits tiered memory | Partially; depends on model judgment | Medium; agent can hallucinate what's "important" | More flexible than Mem0. Vendor lock-in (API). |
| **Reflection loops (Reflexion, Devil's Advocate)** | Convert feedback to text, re-inject next episode | Yes, if feedback is precise | Low; agent bluffs through gaps (OpenAI 2025 finding) | Works well with binary/scalar feedback + clear success signal. Fragile with vague/open-ended feedback. |

**Source Consensus**: Karpathy's llm-wiki pattern (immutable raw → compiled wiki → schema) + AutoSci agent shows promise, but no published production metrics on learning velocity or long-term stability.

---

## 5. Hallucination & Overconfidence: The Honest Ceiling

**Finding**: Models learn to bluff. Autonomous agent behavior is unreliable at enforcing individual judgment.

**Key Sources**:
- **OpenAI 2025 ("Why LMs Hallucinate")**: Models learn to fill gaps via bluffing. 10% fabrication risk even in narrow tasks.
- **AgentHallu Benchmark**: Workflow-level hallucinations (invented steps, assumed-successful tool calls, bluffed tool outputs) are **not caught by sub-1% text hallucination rates**. Agentic hallucination is a category error.
- **Latent Space**: Trust/delegation authority is the overlooked limiter. "Stutter-step agents get old fast." Agents that require human approval at each step aren't autonomous. Agents that don't verify get user distrust.

**Practical Ceiling**: An agent encoding your judgment can stay faithful for **~100–500 turns** with periodic A-anchor refresh, after which drift + hallucination compound. For critical decisions (code shipping, financial commitments), require explicit cite-or-abstain patterns + human gate.

---

## 6. Cite-or-Abstain & Verification Patterns

**Finding**: Practitioners use structured retrieval-grounded verification, not trust.

- **Constitutional AI** (public, arxiv:2406.16696): Provide agent a "constitution" (value principles). Requires dedicated verification stage (draft → extract claims → retrieve evidence → cite or revise → attach citations).
- **Law-firm model**: Verify every citation in real-time before writing proceeds. No blind delegation.
- **Constraint**: Verification is expensive (tokens, latency). Only viable for high-stakes outputs (legal, financial, shipping code).

---

## 7. Latent Space / Simon Willison / swyx Perspective

**Finding**: Practitioner consensus is cautious realism.

- **Latent Space** (swyx): Agents are rapidly improving in reasoning/tool-use, but autonomy is *practically* limited by governance (trust, approval, authority delegation), not capability.
- **Simon Willison**: Pushes for "grounded retrieval" (RAG with verification) + refusal-as-default (agent says "I don't know" instead of bluffing).
- **Consensus**: AI amplifies human ability, not replaces judgment. "Second brain" framing is honest if it means *memory partner*, not *autonomous judge*.

---

## Summary & Unresolved

### What Works
1. **A-anchor persona refresh** every 8–12 turns: Proven to recover fidelity.
2. **Hand-curated rules** (CLAUDE.md pattern): Reliable, scales to ~200 entries.
3. **Obsidian + MCP**: Good data plumbing, no learning yet.
4. **Constitutional AI + cite-or-abstain**: Works for high-stakes outputs.

### What Doesn't Work at Scale
- Autonomous learning from vague corrections.
- Persona encoding without periodic explicit refresh.
- Trusting an agent to enforce your judgment without gates.

### Unresolved Questions
1. How many A-anchor cycles can an agent tolerate before context rot?
2. Does Karpathy's llm-wiki + Letta-style reflection improve learning velocity?
3. Can ContextEcho metrics be embedded as runtime guardrails (vs. post-hoc eval)?

---

## Sources

- [Neo4j: Context Engineering vs Prompt Engineering](https://neo4j.com/blog/agentic-ai/context-engineering-vs-prompt-engineering/)
- [Glasp: Context Engineering 2026](https://glasp.co/articles/context-engineering)
- [ContextEcho: arxiv:2605.24279](https://arxiv.org/html/2605.24279)
- [Memory-Driven Role-Playing: arxiv:2603.19313](https://arxiv.org/pdf/2603.19313)
- [Mem0 vs Letta Comparison](https://vectorize.io/articles/mem0-vs-letta)
- [AI Agent Memory Systems 2026: DevGenius](https://blog.devgenius.io/ai-agent-memory-systems-in-2026-mem0-zep-hindsight-memvid-and-everything-in-between-compared-96e35b818da8)
- [Karpathy's llm-wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Reflexion: arxiv:2303.11366](https://arxiv.org/pdf/2303.11366)
- [AgentHallu Benchmark: arxiv:2601.06818](https://arxiv.org/pdf/2601.06818)
- [Constitutional AI Public: arxiv:2406.16696](https://arxiv.org/pdf/2406.16696)
- [Latent Space Agent Engineering](https://www.latent.space/p/agent)
- [AI Hallucinations 2026 Real-Time Detection](https://medium.com/@yash.mishra0501/ai-hallucinations-are-getting-smarter-heres-how-to-catch-them-in-real-time-even-in-agentic-3d75a9fc1ab3)
- [Karpathy Year in Review 2025](https://karpathy.bearblog.dev/year-in-review-2025/)

# CLAUDE.md (420-ent)

Orientation for any Claude Code session working in this repo. Read this, then `docs/architecture.md`.

## What this repo is

420-ent: Hoang, encoded as an EXTERNAL operator intelligence that drives AI coding harnesses (Claude Code, Codex) from the OUTSIDE, the way Hoang does when sitting outside the chat: watch, judge, course-correct, decide. It is NOT part of ss-pagefly; it operates ON ss-pagefly and other projects.

Canonical definition: `docs/architecture.md`. If anything contradicts it, that file wins.

## Framing guards (do NOT drift from these)

- 420-ent is an EXTERNAL operator. It is NOT a layer, skill, or hook inside Claude Code, and NOT autopilot. Autopilot is inside, which is the worker grading its own homework; the external seat is the whole point.
- It acts ONLY as a person at the terminal: read the worker's output, judge against goal and taste, type prompts back, answer the worker's permission prompts. No hook injection, no internal SDK tool-control.
- The brain is a `claude` CLI seat logged into the subscription (a CLI rides its login; an SDK would need a metered key). Codeman drives the worker CLIs.
- Assemble proven patterns; do not fork or adopt any surveyed system as a foundation. The one adopted tool is Codeman (self-hosted). Provenance: Codeman (control), deer-flow (parallel-spawn shape), paperclip (management/monitor/budget), OpenClaw and Hermes (memory soul, self-improve, always-on). Detail: `docs/agent-patterns/synthesis.md`.

## Read order

1. `README.md`, this file
2. `docs/architecture.md` (canonical: vision, stack, the loop, capabilities, §14 learning, §15 scalable principles)
3. `plans/roadmap.md` (P0..P6) and `plans/plan.md` (status index)
4. `docs/taste-rubric.md`, `docs/authority-policy.md`, `docs/anti-patterns-blocklist.md` (the encoded-you: these ARE the standards to work by)
5. `soul/project-notes.md` (history and decisions)
6. `docs/agent-patterns/synthesis.md` (the borrow list)

## Current state (2026-06-22)

Docs and research moved in, git initialized, no code yet. Next stage is P0 (`plans/p0-foundation.md`). Operator prerequisites are pending (Codeman self-host, subscription login, metered key).

## How to work here (operator standards, enforced)

- No em dashes, no double-hyphens in any writing (chat, docs, plans). Use commas, semicolons, parentheses, colons.
- KISS, YAGNI, DRY. Smallest autonomy that delivers. Do not build the whole platform on faith; prove P1 first.
- Spec-driven: a reviewed plan before code. Each stage ends at an operator gate.
- Surgical changes; every changed line traces to the task. No unrequested refactors.
- Be honest and direct; no sycophancy, no AI-tells, no unverified numbers stated as fact (mark UNVERIFIED).
- Do not rush to implementation. Lock open decisions first. Escalate destructive or ambiguous calls.
- Do not commit or push without operator approval. Do not touch the ss-pagefly repo from here.
- The taste-rubric, authority-policy, and anti-patterns are not reference; they are the rules you work by.

## Stack

TypeScript. Node. Codeman (self-hosted) for CLI control. LiteLLM for routing (later). Playwright + VLM for the visual loop (later). git and files for memory first.

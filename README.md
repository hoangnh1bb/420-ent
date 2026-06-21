# 420-ent

Hoang, encoded as an external operator intelligence that drives AI coding harnesses (Claude Code, Codex) from the outside, the way Hoang does when sitting outside the chat: watching, debating, course-correcting, deciding.

This is a separate project from ss-pagefly (the PageFly Shopify app). 420-ent operates ON ss-pagefly and other projects; it is not part of any of them.

## Read first

`docs/architecture.md` is the single source of truth for what 420-ent is. If anything else here contradicts it, that file wins.

One-line core: an EXTERNAL operator that acts as a person at the terminal (listen to the worker, judge against Hoang's goal and taste, type prompts back, answer permission prompts), driving worker CLIs through self-hosted Codeman. Brain is a Claude Code CLI seat on the subscription. It is NOT a layer, skill, or hook inside Claude Code, and NOT autopilot.

## Layout

```
docs/            architecture (canonical), taste docs (the mind), poc-evidence
  taste-rubric.md / authority-policy.md / anti-patterns-blocklist.md   the encoded-you
  agent-patterns/   the open-source survey (pattern-catalog, synthesis, 15 system briefs)
  research/         the 420-ent research reports (260412..260620)
soul/            the memory: rules, episodic log, lessons, day-ledger (git-versioned)
  project-notes.md  seed copied from the ss-pagefly Claude project memory
src/             TypeScript: thin runner, codeman client, brain orchestration, monitor
plans/           the multi-stage implementation plans (plan.md = roadmap, then per-phase)
```

## Notes

- Docs were copied from ss-pagefly/docs/420-ent and plans/reports; nothing was deleted there. The taste docs are dual-homed on purpose (they also guide direct ss-pagefly work).
- The live Claude project memory still lives under the ss-pagefly project. `soul/project-notes.md` is a seed snapshot; when 420-ent runs from this repo it gets its own memory store.
- Language is TypeScript (matches Codeman, Claude Code, Playwright).

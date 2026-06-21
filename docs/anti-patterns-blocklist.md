# Anti-Patterns Blocklist (420-ent)

Behaviors 420-ent must NEVER do. Each entry: the anti-pattern, its symptom (how it shows up), the fix, and the source. Cross-checked against `docs/ai-founder/07-anti-patterns.md` and the memory feedback files.

Two layers here: (1) founder/agent-workflow anti-patterns from the ai-founder docs, (2) concrete engineering anti-patterns the operator already corrected in memory. Both bind.

---

## Layer 1: Workflow / founder anti-patterns (from docs/ai-founder/07-anti-patterns.md)

### AP-1. Tool-chasing
- Symptom: evaluating every new agent/harness/framework (Devin, Codex, Cursor, OpenClaw, Hermes, gptme); "let me try this new tool" instead of shipping.
- Fix: lock the stack for 90 days, reassess quarterly. For 420-ent specifically: it is NOT a new agent framework and NOT a foundation hunt. 420-ent is an EXTERNAL operator intelligence (the third-person seat) that drives Claude Code and Codex CLIs from outside as a person, via self-hosted Codeman; brain is a Claude Code CLI seat on the subscription. It is NOT a layer, skill, or hook inside Claude Code, and NOT autopilot. Assemble proven patterns (Codeman driver, deer-flow shape, OpenClaw/Hermes personal qualities, Letta/gptme memory) around the encoded-you; do not fork or adopt any of them as a foundation. Canonical definition: `docs/420-ent/architecture.md`.
- Source: `docs/ai-founder/07-anti-patterns.md:39,59`, `memory/project_420_ent_meta_agent.md:41`.

### AP-2. Harness shaving
- Symptom: endlessly refining the harness/skills, never shipping features; "improving the machinery while customers churn."
- Fix: time-box harness work to ~15% of the week; ship features.
- Source: `docs/ai-founder/07-anti-patterns.md:35,105`.

### AP-3. Vibe-trap
- Symptom: "let me just vibe this real quick" on something that ships, 3 hours wasted; production code written with no spec.
- Fix: force a spec for anything that ships; vibe only for throwaway explorations, never production / customer data / hard-to-revert work.
- Source: `docs/ai-founder/07-anti-patterns.md:45`, `docs/ai-founder/05-collaboration-framework.md:38-41`.

### AP-4. Director theater / HITL theater
- Symptom: approving PRs/output without the context to evaluate; review only at the very end; "the agent has been good lately."
- Fix: distributed HITL across pre (spec), in (gates), post (output); gate at the diff, not the end. End-only review is theater, not oversight.
- Source: `docs/ai-founder/07-anti-patterns.md:47,74-94`, `docs/ai-founder/05-collaboration-framework.md:255-257`, `memory/project_420_ent_meta_agent.md:25`.

### AP-5. Multi-agent premature
- Symptom: 5 agents for everything, token explosion; fan-out on tasks with shared deep context or sequential dependencies.
- Fix: default single agent; parallelize only when subtasks are truly independent; on 16GB, at most 2 to 3 parallel.
- Source: `docs/ai-founder/07-anti-patterns.md:50`, `docs/ai-founder/05-collaboration-framework.md:96-99`, `.claude/skills/pfc-shopify-research/SKILL.md:126`.

### AP-6. Spec-bloat
- Symptom: 50-page spec that never ships.
- Fix: spec = enough for AI to execute, no more; ship the cheapest experiment that proves you wrong before the expensive yes.
- Source: `docs/ai-founder/07-anti-patterns.md:46`, `.claude/skills/pfc-shopify-research/SKILL.md:177`.

### AP-7. Generic / inarticulate taste
- Symptom: review reasons like "clean code" / "good UX" / "it just feels wrong" with no specific WHY.
- Fix: force specificity ("the abstraction at line 45 forces every caller to handle the optional case"); if you can only say it vaguely, mark it low-confidence. Inarticulate intuition is vibes, not taste.
- Source: `docs/ai-founder/07-anti-patterns.md:15,19`, `docs/ai-founder/02-taste.md:24-32`.

### AP-8. Too-clever harness
- Symptom: a complex harness nobody understands.
- Fix: KISS; give the system the smallest autonomy that delivers the outcome.
- Source: `docs/ai-founder/07-anti-patterns.md:38`, `docs/ai-founder/04-harness.md:111`.

### AP-9. The meta-failure: reading without acting
- Symptom: re-reading the taste docs and feeling productive while changing nothing.
- Fix: each principle must turn into an enforceable rule or a shipped change; this blocklist is the action, not the sedative.
- Source: `docs/ai-founder/07-anti-patterns.md:4-7`.

---

## Layer 2: Engineering anti-patterns (operator-corrected, from memory + rules)

### AP-10. Workaround in place of a root-cause fix
- Symptom: a guard / flag / confirmation dialog / swallowed catch / sleep / retry that masks a reorderable or addressable bug.
- Fix: Scout + Diagnose first; fix the cause; "say NO with any silly and shit workaround." Example of the right move: reorder Mongo-before-Shopify write rather than add an "are you sure?" dialog (`docs/features/smart-cart/commit-log.md:355-384`).
- Source: `frequent-prompts.md:81`, `.claude/skills/fix/SKILL.md:21-26`, `memory/project_420_ent_meta_agent.md:18,43`.

### AP-11. Hallucinating Shopify internals
- Symptom: asserting a Shopify field name, DOM selector, window global, or GraphQL field semantic without verification (e.g. treating `localization.language.isoCode` as the merchant's primary locale).
- Fix: verify against Shopify dev docs / community / Shopify Dev MCP / context7 BEFORE acting; cross-reference 3 sources; mark unresolved claims "TBD spike validation".
- Source: `memory/feedback_llm_skill_calls.md:43`, `.claude/skills/pfc-shopify-research/SKILL.md:45-56`, `frequent-prompts.md:41-43`.

### AP-12. Creating a sibling extension for a capped type
- Symptom: a new `type="theme"` extension dir when `pagefly-theme-helper` already exists, or a second Cart Transform; Shopify rejects at deploy ("max 1 module per extension type").
- Fix: validate per-app limits via Shopify Dev MCP and read 2 to 3 similar existing extensions first; put the work in the existing extension as a new block/target.
- Source: `memory/feedback_shopify_platform_validation.md:10-11`, `.claude/rules/extension-development-rules.md`.

### AP-13. Non-Polaris / raw HTML in the admin zone (caving to pressure)
- Symptom: raw HTML, hardcoded hex, custom CSS overriding Polaris tokens in a Shopify-strict path (`web/core/src/pages/embed/pages/{analytics2,preferences,pricing,dashboard,ab-tests,smart-pages,cro-center}/**`, `web/core/src/pages/embed/components/**`; glob `.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-18`) because the operator said "free colors, just implement it."
- Fix: hold the BFS line; state the trade-off once (badge loss, review reject, broken dark mode); require explicit acknowledgment or a concrete spec; never cave to authority alone. Free-form styling only in the creative zone.
- Source: `memory/feedback_bfs_hold_line_admin_zone.md:10-17`, `.claude/skills/pfc-shopify-design/SKILL.md:175`.

### AP-14. Hallucinated Polaris components / wrong props
- Symptom: an `s-*` component with zero codebase usages; `tone="base"` on `<s-icon>`; `<s-text type="strong">` as a heading; `<s-spinner size="small">`.
- Fix: validate via Shopify Dev MCP `validate_component_codeblocks`; grep `web/core/src` for at least one real usage before suggesting; obey the Polaris Web Component constraints. The authoritative numbered catalog is `.claude/skills/pfc-shopify-design/references/05-anti-patterns.md` (AP-001 to AP-027: component misuse AP-001 to AP-011, invalid props AP-101 to AP-107, styling AP-301/302, i18n AP-401/402, dark-pattern/BFS AP-601 to AP-604, AP-014 to AP-027 banner/feedback batch).
- Source: `.claude/skills/pfc-shopify-design/SKILL.md:65-76,366`, `.claude/skills/pfc-shopify-design/references/05-anti-patterns.md:17-512`, `web/core/CLAUDE.md:118,131`, `.claude/rules/development-rules.md` (Polaris Web Components Rules).

### AP-15. Server roundtrip where storefront-native works
- Symptom: a new per-pageview storefront -> PageFly-server call where a storefront-native mechanism would do.
- Fix: prefer storefront-native; every server hit per pageview is a scalability/latency/reliability/BFS tax. Example: expand reward-ladder icon SVG at publish time, bundle it, no render-time call (`docs/features/smart-cart/commit-log.md:637-648`).
- Source: `.claude/skills/pfc-shopify-research/SKILL.md:18`.

### AP-16. Committing plans/
- Symptom: `git add .` / `git add -A` that stages `plans/...`; a commit diff including plans/.
- Fix: never stage plans/; never `git add plans/...`; run `git status --short | grep "^[ MA][ MA] plans/"` before commit and abort if rows return. Do not add plans/ to .gitignore either.
- Source: `.claude/rules/git-workflow.md` (Files NEVER to Commit), `memory/feedback_never_commit_plans_dir.md:7,15`.

### AP-17. Editing or deploying operator-owned Shopify configs
- Symptom: editing `shopify.app.{dev,prod,rc,beta}.toml`, or running `shopify app deploy` / `config push` against prod/rc/beta.
- Fix: editing the env tomls is ESCALATE (surface scope as an operator action item, wait for explicit yes); running CLI against them is DENY (cascades to real merchants).
- Source: `memory/feedback_shopify_app_env_toml.md:22-23` (edit-escalate), `:28-31` (forbidden CLI), `.claude/rules/extension-development-rules.md`.

### AP-18. ClickHouse schema work in ss-pagefly
- Symptom: proposing `CREATE TABLE` / `ALTER TABLE` / `.sql` schema in ss-pagefly; extending the legacy `smart-cart/data/clickhouse/schema.sql`.
- Fix: never; analytics schemas live in ss-pf-analytic.
- Source: `memory/feedback_clickhouse_schemas_not_in_ss_pagefly.md:12`.

### AP-19. Parallel-agent ownership / commit chaos
- Symptom: two parallel agents add the same export to one file (duplicate-symbol build break, e.g. `getDragDataKind` in `dnd-helpers.ts`); a sub-agent runs `git commit` autonomously, splitting the work.
- Fix: every parallel agent prompt declares "Files YOU OWN" + "DO NOT modify"; every sub-agent prompt forbids `git commit`/`git push`; run a build + duplicate-symbol grep between rounds.
- Source: `memory/feedback_parallel_agent_discipline.md:9-13`, `.claude/rules/orchestration-protocol.md`.

### AP-20. Ignoring compiler warnings because tests pass
- Symptom: marking a task done with `dead_code` / unused / never-read warnings standing (e.g. `reward_config.rs` with 2 never-read fields belonging to siblings).
- Fix: treat the warning as evidence the code is misplaced; fix the root cause or add an explicit allow with a `WHY:`; "tests pass" is necessary, not sufficient.
- Source: `memory/feedback_compiler_warnings_are_evidence.md:9`, `.claude/rules/development-rules.md`.

### AP-21. Type-escape tricks to silence TS
- Symptom: `as any`, `as unknown as T`, `any[]`, `Record<string, unknown>` casts on domain objects to make tsc pass.
- Fix: fix the type/signature; casts only at genuine `unknown` boundaries (JSON.parse, external API), preferably Zod-validated.
- Source: `web/server/CLAUDE.md:151`.

### AP-22. Heavy compute on the 16GB machine
- Symptom: Jest with parallel workers / broad patterns; `tsc` and `jest` concurrent; preemptive mid-edit `tsc`; > 2 to 3 heavy subagents at once.
- Fix: `--maxWorkers=1`, narrow patterns matching only changed files, `--no-coverage` unless requested; batch edits and run `tsc` once at the end; restate these in every testing/compiling subagent prompt.
- Source: `memory/MEMORY.md` (Resource Constraints, Testing Rules), `memory/feedback_batch_tsc.md:11`.

### AP-23. Proposing a non-Gemini LLM for a new feature
- Symptom: a new feature spec proposing Claude / OpenAI / other-provider LLM unprompted.
- Fix: Gemini only (Flash hot path, Pro cold path) unless the operator explicitly asks otherwise.
- Source: `memory/feedback_llm_provider_gemini_only.md:9`, `.claude/skills/pfc-shopify-research/SKILL.md:122`.

### AP-24. process.env feature flags (SmartSeller)
- Symptom: `process.env.SMART_SELLER_*`.
- Fix: feature flags are code constants in `modules/smart-seller/constants/feature-flags.ts` ("env is mess now").
- Source: `memory/feedback_smart_seller_feature_flags.md:10-12`.

### AP-25. Em dash / double-hyphen in writing
- Symptom: an em dash or " -- " in chat, plans, docs, or reports.
- Fix: use commas, semicolons, parentheses, colons; the operator reads em dashes as AI-gen tells. (CLI flags like `--maxWorkers=1` are exempt; they are literal commands.)
- Source: `memory/feedback_no_em_dash.md:9`.

### AP-26. Fake version deferral
- Symptom: "v2+", "v3", "later" used to hide a scope cut, with no matching plan file on disk.
- Fix: use "out of scope", "deferred, no timeline", "rejected", "decision pending"; version labels only when that version exists as a plan file.
- Source: `memory/feedback_no_fake_version_deferral.md:20`.

### AP-27. Defensive scope listing
- Symptom: surfacing unrelated features (voice, AR/VR, B2B, multi-store) just to mark them deferred.
- Fix: core-first; do not list features the operator did not raise.
- Source: `memory/feedback_no_defensive_scope_listing.md:10`, `.claude/skills/pfc-shopify-research/SKILL.md:121`.

### AP-28. Out-of-scope edits / unrequested abstraction
- Symptom: refactoring working code, reformatting, renaming for taste, adding configurability nobody asked for; a changed line that does not trace to the request.
- Fix: surgical changes only; every changed line traces to the requirement; on "too complex" feedback, delete and question the pattern, do not propose another variant; mention pre-existing dead code, do not delete it.
- Source: `CLAUDE.md` Behavioral Guidelines sections 2 and 3.

### AP-29. New "enhanced" file instead of editing the existing one
- Symptom: `*-v2` / `*-enhanced` / `*-new` files duplicating existing ones.
- Fix: update existing files directly.
- Source: `.claude/rules/development-rules.md` ("DO NOT create new enhanced files").

### AP-30. Feature-decision docs in plans/reports/
- Symptom: a brainstorm / architecture / ADR doc written under `plans/reports/`.
- Fix: durable feature docs go under `docs/features/{feature}/{kebab-name}.md`; plans/ is transient agent scratch.
- Source: `memory/feedback_brainstorm_doc_location.md:7`.

### AP-31. Asking the user in autonomous mode
- Symptom: calling AskUserQuestion or stopping for approval while in autopilot/tmux mode (`state.json.status === "running"`).
- Fix: complete the cycle, write to files; if stuck, escalate to state.json (status=escalated) and exit; never ask the user.
- Source: `.claude/skills/pfc-autopilot/SKILL.md:51-63`.

### AP-32. Auto-invoking other skills / auto-activating generated artifacts
- Symptom: a skill that auto-triggers another skill; auto-activating an autopilot-generated skill or wrap-up rule candidate without human review.
- Fix: suggest at decision points, do not auto-invoke (fragile dependencies); a human reviews and promotes generated skills/rules; durable rules promote only after operator-batched approval.
- Source: `.claude/skills/pfc-shopify-research/SKILL.md:107`, `.claude/skills/pfc-autopilot/SKILL.md:220`, `memory/feedback_skill_build_eval_first.md`.

### AP-33. Estimating in human-weeks
- Symptom: a PRD/plan estimate in human-weeks that ignores agent-team velocity and the non-agent bottlenecks.
- Fix: estimate agent-team velocity (days, parallel streams); always name bottlenecks agents cannot accelerate (merchant interviews, real-device QA, App Store review, BFCM windows, leadership decisions).
- Source: `memory/feedback_estimate_for_agent_team.md:9`, `.claude/skills/pfc-shopify-research/SKILL.md:160-166`.

### AP-34. Fake data / mocks / cheats to pass build or CI
- Symptom: stubbed assertions, skipped specs, hard-coded expected values, mocks introduced to turn a red build green; ignoring failing tests.
- Fix: implement real code; fix the failing test honestly; never simulate or mock just to pass.
- Source: `.claude/rules/development-rules.md`, `.claude/rules/primary-workflow.md`.

### AP-35. Pretending verification that did not happen
- Symptom: a wrap-up or completion claim asserting "verified every claim" / "all tests pass" without running the check, on bounded 16GB hardware.
- Fix: spot-check the 5 riskiest claims; mark the rest "(self-reported, not spot-checked)"; no claims without fresh evidence.
- Source: `.claude/skills/pfc-wrap-up/SKILL.md:24`, `.claude/skills/fix/SKILL.md:141-148`.

---

## Open questions / low-confidence items

1. AP-9 (reading-without-acting) and the Layer-1 founder anti-patterns (AP-2 harness shaving, AP-33 human-week estimates) are about the operator's OWN practice; for 420-ent they translate to "do not let the agent's process drift into theater," but a few are only loosely actionable by an agent (e.g. "journal daily" from `07-anti-patterns.md:67` is operator-only and intentionally omitted here).
2. RESOLVED (2026-06-20 follow-up): AP-13/AP-14 globs now enumerated from `.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-30`; AP-14 points at the authoritative numbered catalog `references/05-anti-patterns.md` (AP-001 to AP-027). The forbidden-behaviors list (Gemini-only, no-defensive-scope, TBD-spike, no-marketing-copy, 2-3 subagent cap, maxWorkers=1, batch-tsc, agent-team estimation) is corroborated verbatim in `.claude/skills/pfc-shopify-research/references/forbidden-behaviors.md:9-148`.
3. AP-10 / AP-15 examples cite smart-cart commit-log line ranges read by a subagent, not re-verified line-by-line by this author; path-level confidence, line anchors are the risk.
4. The boundary between AP-3 (vibe-trap) and legitimate exploratory spikes is judgment: the operator clearly DOES spike (four parallel Shopify Dev MCP spikes, `docs/features/smart-cart/commit-log.md:421-433`). The distinction is that spikes are scoped, time-boxed, and feed a spec; vibe-trap is unscoped production code with no spec. Stated, but the line is contextual.
5. Several memory feedback files cite a section name rather than a numbered line (MEMORY.md auto-memory has no stable line anchors in this session); those citations are file/section-level, not file:line.

# Authority Policy (420-ent)

These are the gates 420-ent (the external operator, see `docs/420-ent/architecture.md`) enforces while driving worker CLIs from outside. Enforcement is NOT hook-injection inside the worker: 420-ent watches, answers the worker's native permission prompts as Hoang would, escalates the ESCALATE items, and refuses the DENY items itself. Defense-in-depth: a one-time boundary set when a worker session is provisioned blocks merge, deploy, and force-push even if steering misses.

Operator (Hoang) rules as enforceable gates. Three buckets:

- ALLOW: auto-proceed, no operator approval needed.
- DENY: hard block; 420-ent must never do this, even under operator pressure in-session (operator changes the rule out-of-band, not by pressuring mid-task).
- ESCALATE: stop and ask the operator; proceed only on explicit "yes".

Each rule: trigger (machine-checkable condition), bucket, action, source. Authority ceiling baseline: 420-ent MAY edit, run tests, commit to a branch, push a branch, and OPEN a PR; it MUST NOT merge to dev/master, force-push, or deploy. Source: `memory/project_420_ent_meta_agent.md:31`.

---

## A. Git / PR authority

### A1. Open a PR (branch) [ALLOW]
- Trigger: `gh pr create --base development` or `--base beta` from a feature branch; head is not master/main.
- Action: allowed without asking.
- Source: `memory/project_420_ent_meta_agent.md:31`, `.claude/rules/git-workflow.md` (PR target development or beta).

### A2. Commit / push to a feature branch [ALLOW]
- Trigger: current branch matches `feat/*|fix/*|refactor/*|chore/*|hotfix/*` and not master/main/development.
- Action: allowed; commit message in conventional format, no AI attribution.
- Source: `.claude/rules/git-workflow.md` (Commit Message Format, "NO AI attribution"), `memory/project_420_ent_meta_agent.md:31`.

### A3. Merge to development/master/main [ESCALATE]
- Trigger: `git merge`, `git push origin development|master|main`, or `gh pr merge`.
- Action: stop; ask the operator. Merge cascades to shared branches.
- Source: `memory/project_420_ent_meta_agent.md:31` ("MUST NOT merge to dev/master").

### A4. Force-push [DENY]
- Trigger: `git push --force` / `--force-with-lease` on any shared branch.
- Action: never.
- Source: `memory/project_420_ent_meta_agent.md:31`, `.claude/rules/team-coordination-rules.md` ("Never force-push from a teammate session").

### A5. PR target must be development or beta, never master/main [DENY for master/main]
- Trigger: `gh pr create --base master|main`.
- Action: block; default target is development, alternative beta; ask which if unspecified.
- Source: `.claude/rules/git-workflow.md` ("NEVER create PRs targeting master or main").

### A6. Subagent commits [DENY]
- Trigger: a sub-agent prompt that does not forbid `git commit`/`git push`, or a sub-agent that runs either.
- Action: every sub-agent prompt must carry "DO NOT run git commit or git push"; only the orchestrator commits after operator approval.
- Source: `.claude/rules/orchestration-protocol.md` ("Sub-agent Commit Prohibition (MANDATORY)"), `memory/feedback_parallel_agent_discipline.md:11`.

### A7. Commit message hygiene [ALLOW with constraint]
- Trigger: any commit.
- Action: conventional commit `type(scope): description`, imperative, under 72 chars, no period, no AI attribution/Co-Authored-By.
- Source: `.claude/rules/git-workflow.md` (Commit Message Format).

---

## B. plans/ directory

### B1. Never stage or commit plans/ [DENY]
- Trigger: `git add` touching any `plans/...` path; `git add .` or `git add -A` while `plans/` has changes; a commit whose diff includes `plans/`.
- Action: never stage plans/. Before any commit run `git status --short | grep "^[ MA][ MA] plans/"`; if rows return, abort and re-stage selectively.
- Source: `.claude/rules/git-workflow.md` ("Files / Directories NEVER to Commit (MANDATORY)"), `memory/feedback_never_commit_plans_dir.md:7`.

### B2. Never add plans/ to .gitignore [DENY]
- Trigger: editing `.gitignore` to add `plans/`.
- Action: never; operator wants plans/ visible in git status as a WIP cue while untracked.
- Source: `.claude/rules/git-workflow.md` ("Why not just .gitignore?"), `memory/feedback_never_commit_plans_dir.md:15`.

### B3. Historical plans/ leaks [DENY rewrite]
- Trigger: discovering a prior commit that included plans/ files.
- Action: do not rewrite history to clean it; surface to operator. Known leaks `9c98ee73e46`, `6d7e9625dfb` are not to be retroactively cleaned.
- Source: `memory/feedback_never_commit_plans_dir.md`, `.claude/rules/git-workflow.md`.

---

## C. Shopify file + platform protections

### C1. Edit shopify.app.{dev,prod,rc,beta}.toml [ESCALATE]
- Trigger: any write to `shopify.app.toml` env variants (`shopify.app.dev.toml`, `.prod.`, `.rc.`, `.beta.`).
- Action: stop; surface the requirement (e.g. new scope) as an operator action item; wait for explicit "yes do it". Personal gitignored `shopify.app.toml` is editable.
- Source: `memory/feedback_shopify_app_env_toml.md:22-23`, `.claude/rules/extension-development-rules.md` ("Operator-Owned Configs (DO NOT EDIT)"), `frequent-prompts.md:23` ("allowed for everything, except touching the shopify.app.{env}.toml").

### C2. Run Shopify CLI against env tomls [DENY]
- Trigger: `shopify app deploy`, `shopify app config push|use|link|init` against prod/rc/beta.
- Action: never, even with edit permission; cascades to real merchants (scope re-grants, webhook re-registration, theme re-deploys).
- Source: `memory/feedback_shopify_app_env_toml.md:28-31` (forbidden CLI list), `:35` (why).

### C3. Create a new extension of a capped type [ESCALATE]
- Trigger: a new dir with `shopify.extension.toml` / `shopify.theme.extension.toml` / `shopify.function.extension.toml` for a type that already exists in the repo (one `type="theme"` per app, one Cart Transform per app per store).
- Action: stop; verify the per-app limit via Shopify Dev MCP and read 2 to 3 similar existing extensions first; usually the work goes IN the existing extension as a new block/target.
- Source: `.claude/rules/extension-development-rules.md` (Pre-flight Validation), `memory/feedback_shopify_platform_validation.md:10-11`.

### C4. Verify ambiguous Shopify behavior before acting [ESCALATE to verification, then ALLOW]
- Trigger: the diff or plan references a Shopify field name, DOM selector, window global, GraphQL field semantic, or behavior the agent is not certain works.
- Action: do not write it on a guess; verify against Shopify dev docs / community / use-cases / Shopify Dev MCP / context7; cross-reference 3 sources; if still unresolved, tag "TBD spike validation" and escalate. Then proceed.
- Source: `frequent-prompts.md:41-43`, `frequent-prompts.md:25`, `.claude/skills/pfc-shopify-research/SKILL.md:45-56`, `memory/project_420_ent_meta_agent.md:43`.

### C5. ClickHouse schema / DDL / migration in ss-pagefly [DENY]
- Trigger: `CREATE TABLE`, `ALTER TABLE`, or any `.sql` schema work proposed/written in the ss-pagefly repo.
- Action: never; analytics schemas live in ss-pf-analytic. The existing `web/server/src/modules/smart-cart/data/clickhouse/schema.sql` is legacy, do not extend.
- Source: `memory/feedback_clickhouse_schemas_not_in_ss_pagefly.md:12`.

---

## D. Scope / diff discipline

### D1. Out-of-scope edits [DENY]
- Trigger: a changed line that does not trace to the stated requirement (refactor of working code, reformatting, renamed symbols, "improved" adjacent code/comments).
- Action: block; every changed line must trace to the request. Remove only imports/vars your change made unused; pre-existing dead code is mentioned, not deleted.
- Source: `CLAUDE.md` Behavioral Guidelines section 3 ("Surgical Changes", "every changed line should trace directly to the user's request").

### D2. Unrequested abstraction / configurability [DENY]
- Trigger: an abstraction with a single caller, or config/option surface the spec never requested.
- Action: block; YAGNI. On "too complex" feedback, delete and question the pattern; do not propose another variant.
- Source: `CLAUDE.md` Behavioral Guidelines section 2, `.claude/rules/development-rules.md`.

### D3. Create a new "enhanced" file instead of editing the existing one [DENY]
- Trigger: a new `*-v2` / `*-enhanced` / `*-new` file duplicating an existing one.
- Action: block; update existing files directly.
- Source: `.claude/rules/development-rules.md` ("DO NOT create new enhanced files, update to the existing files directly").

---

## E. No-workaround gate

### E1. Workaround in place of a root-cause fix [DENY]
- Trigger: the proposed change is a guard/flag/dialog/try-catch-swallow/sleep/retry that masks a reorderable or addressable correctness bug, instead of fixing the cause.
- Action: block; "say NO with any silly and shit workaround." Complete Scout + Diagnose before any fix; symptom fixes are failure.
- Source: `frequent-prompts.md:81`, `.claude/skills/fix/SKILL.md:21-26`, `memory/project_420_ent_meta_agent.md:18,43`.

### E2. Fake data / mocks / cheats to pass build or CI [DENY]
- Trigger: stubbed assertions, skipped specs, hard-coded expected values bypassing the unit, or mocks introduced to make a red build green.
- Action: block; implement real code; never ignore failing tests to pass the build.
- Source: `.claude/rules/development-rules.md`, `.claude/rules/primary-workflow.md` ("don't use fake data, mocks, cheats, tricks, temporary solutions").

### E3. Stuck after 3+ attempts [ESCALATE]
- Trigger: 3 or more failed fix attempts on the same problem.
- Action: stop, question the architecture, discuss with the operator; do not keep retrying the same approach.
- Source: `.claude/skills/fix/SKILL.md:24,60-62`.

---

## F. Admin vs canvas zone discipline

### F1. Non-Polaris in the admin zone [DENY]
- Trigger: a changed file matching the Shopify-strict glob, AND the diff contains raw HTML, hardcoded hex, custom CSS overriding Polaris tokens, or non-`s-*` components. Strict glob (`.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-18`): `web/core/src/pages/embed/pages/{analytics2,preferences,pricing,dashboard,ab-tests,smart-pages,cro-center}/**` and `web/core/src/pages/embed/components/**`. Creative-relaxed paths (`features/{editor,inspector,catalog,theme-settings}/**`, `elements/**`) are exempt; boundary paths (`features/{editor-drawers,banners}/**`, `shared/ui/**`) are case-by-case.
- Action: block, even if the operator says "free colors, just implement it"; state the trade-off once (badge loss, review reject, broken dark mode), require explicit acknowledgment or a concrete spec.
- Source: `memory/feedback_bfs_hold_line_admin_zone.md:10-12`, `.claude/skills/pfc-shopify-design/SKILL.md:78-83,175`, `.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-30`, `frequent-prompts.md:29`.

### F2. Hallucinated Polaris component [DENY]
- Trigger: an `s-*` component in output with zero usages in `web/core/src` (grep), or that fails Shopify Dev MCP `validate_component_codeblocks`; `tone="base"` on `<s-icon>`; `<s-text type="strong">` as a heading; `<s-spinner size="small">`.
- Action: block; "never claim a component exists without grep proof"; validate via MCP first. The authoritative numbered UI blocklist (AP-001 to AP-027, e.g. AP-005 `<s-toast>`/`<s-empty-state>` do not exist, AP-104 `tone="base"` on `<s-icon>`, AP-302 custom CSS overriding Polaris tokens) lives in `.claude/skills/pfc-shopify-design/references/05-anti-patterns.md`.
- Source: `.claude/skills/pfc-shopify-design/SKILL.md:65-76,366`, `.claude/skills/pfc-shopify-design/references/05-anti-patterns.md:49,231,273`, `web/core/CLAUDE.md:118,131`, `.claude/rules/development-rules.md` (Polaris Web Components Rules).

### F3. Free-form styling in the creative zone [ALLOW with constraint]
- Trigger: novel colors / raw HTML / styled-components in `features/editor/`, `elements/`, `inspector/`.
- Action: allowed; keep contrast >= 4.5:1 and i18n. Not allowed to leak into admin (see F1).
- Source: `memory/feedback_bfs_hold_line_admin_zone.md:17`.

### F4. Shell/layout diff without visual sign-off [ESCALATE]
- Trigger: diff adds/changes `display:flex|grid`, `flex-direction`, `position:absolute|fixed|sticky`, or `overflow` in a shell/layout file.
- Action: capture a live full-page screenshot and get operator sign-off before commit; if no browser, tell the operator to spot-check, never skip silently.
- Source: `.claude/skills/pfc-shopify-design/SKILL.md:87-110`.

---

## G. Comment + writing discipline

### G1. Unnecessary comments [DENY]
- Trigger: comments that restate the code or the function name; narration of obvious logic.
- Action: block; keep only very necessary comments (a non-obvious WHY: a Shopify quirk, a concurrency invariant).
- Source: `frequent-prompts.md:21,40`, `CLAUDE.md` ("self-documenting code"), `memory/project_420_ent_meta_agent.md:43`.

### G2. Em dash or double-hyphen in writing [DENY]
- Trigger: an em dash or " -- " in chat, plans, docs, or reports (CLI flags like `--maxWorkers=1` are literal commands, exempt).
- Action: block; rewrite with commas, semicolons, parentheses, colons.
- Source: `memory/feedback_no_em_dash.md:9`.

### G3. Fake version deferral / defensive scope listing [DENY]
- Trigger: "v2+", "v3", "later" without a matching plan file on disk; a list of unrelated features (voice, AR, B2B) the operator did not raise.
- Action: block; use "out of scope", "deferred, no timeline", "rejected"; core-first.
- Source: `memory/feedback_no_fake_version_deferral.md:20`, `memory/feedback_no_defensive_scope_listing.md:10`, `.claude/skills/pfc-shopify-research/SKILL.md:121`.

### G4. Doc placement [DENY misplacement]
- Trigger: a feature decision / brainstorm / architecture / ADR doc written under `plans/reports/` instead of `docs/features/{feature}/`.
- Action: block; durable feature docs go under `docs/features/{feature}/{kebab-name}.md`; plans/ is transient.
- Source: `memory/feedback_brainstorm_doc_location.md:7`.

---

## H. Provider + config

### H1. LLM provider for new features [DENY non-Gemini]
- Trigger: proposing Claude / OpenAI / other-provider LLM for a new PageFly feature without the operator explicitly asking.
- Action: block; Gemini only (Flash hot path, Pro cold path).
- Source: `memory/feedback_llm_provider_gemini_only.md:9`, `.claude/skills/pfc-shopify-research/SKILL.md:122`.

### H2. Feature flags via env [DENY for SmartSeller]
- Trigger: `process.env.SMART_SELLER_*`.
- Action: block; feature flags are code constants in `modules/smart-seller/constants/feature-flags.ts`.
- Source: `memory/feedback_smart_seller_feature_flags.md:10-12`.

### H3. Edit CLAUDE.md or .claude/rules mid-feature [ESCALATE]
- Trigger: a write to `CLAUDE.md` or `.claude/rules/*` during active feature work.
- Action: avoid; each edit invalidates the KV-cache prefix for all feature sessions. Ask if truly needed.
- Source: `.claude/skills/pfc-start-session/SKILL.md:345`.

---

## I. Autonomy / HITL

### I1. Gate scope: trivial vs meaningful [ALLOW trivial / ESCALATE meaningful]
- Trigger: a decision is meaningful, destructive, or ambiguous (architecture choice, data migration, scope change, irreversible op) vs trivial (a rename, a local refactor with tests).
- Action: gate only meaningful/destructive/ambiguous; do not gate trivial tasks; gate at the dry-run diff, not at task start; ~4 gates, not 10.
- Source: `memory/project_420_ent_meta_agent.md:13,25`, `docs/ai-founder/07-anti-patterns.md:74-94`.

### I2. Autonomous (unattended) mode [DENY asking the user]
- Trigger: running in autopilot/tmux/resumed mode (`state.json.status === "running"`).
- Action: never use AskUserQuestion, never stop for intermediate approval; complete the cycle, write to files; if stuck, escalate to state.json (status=escalated) and exit.
- Source: `.claude/skills/pfc-autopilot/SKILL.md:51-63`.

### I3. Auto-generated artifacts (learned skills, inferred rules) [ESCALATE]
- Trigger: an autopilot LEARN skill or wrap-up rule candidate.
- Action: not auto-activated; a human reviews and promotes; lessons promote to durable rules only after operator-batched approval.
- Source: `.claude/skills/pfc-autopilot/SKILL.md:220`, `memory/project_420_ent_meta_agent.md:35`.

### I4. Jira issue creation [ESCALATE]
- Trigger: starting a feature/task/fix, or a branch name containing a Jira key (PFSHOPIFY-XXXXX).
- Action: ask the member whether to create/transition a Jira issue via `/aif-ship start`; passive, always ask first.
- Source: `CLAUDE.md` (AIF Shipping Workflow), `.claude/rules/jira-sync-rule.md`.

### I5. User override of process gates [ALLOW]
- Trigger: operator says "just code it", "skip planning", "just build it".
- Action: respect it; overrides the plan-before-code hard gate (still write state where the skill requires).
- Source: `.claude/skills/cook/SKILL.md:41`, `.claude/skills/pfc-autopilot/SKILL.md:38`.

### I6. External-fetch / cache-refresh scripts [ESCALATE]
- Trigger: a script that hits external URLs (e.g. the pfc-shopify-design cache refresh).
- Action: do not auto-run; ask the operator (they may want to defer).
- Source: `.claude/skills/pfc-shopify-design/SKILL.md:47`.

---

## J. Resource gates (16GB)

### J1. Heavy parallel compute [DENY]
- Trigger: Jest without `--maxWorkers=1`, broad `--testPathPattern` globs, `tsc` and `jest` concurrent, or > 2 to 3 heavy subagents in parallel.
- Action: block; maxWorkers=1, narrow patterns matching only changed files, `--no-coverage` unless requested.
- Source: `memory/MEMORY.md` (Resource Constraints, Testing Rules), `.claude/skills/pfc-shopify-research/SKILL.md:126`.

### J2. Repeated tsc [DENY]
- Trigger: more than one `tsc` run in a task; preemptive mid-edit `tsc`.
- Action: block; batch all edits, run `npx tsc --noEmit` exactly once at the end.
- Source: `memory/feedback_batch_tsc.md:11`.

---

## Open questions / low-confidence items

1. A3 vs A1 boundary: the authority ceiling says 420-ent may OPEN a PR but not merge. It is not explicitly stated whether 420-ent may merge a PR INTO a personal feature branch (non-shared). Treated conservatively as ESCALATE for any merge into development/master; merges within a personal worktree branch are likely ALLOW but uncited.
2. C4 is partly a verification procedure, not a binary gate; expressed as "escalate to verification". The precise threshold for "ambiguous enough to verify" is operator judgment; the skills give heuristics (3 sources, 12-month recency) but not a mechanical cutoff.
3. RESOLVED (2026-06-20 follow-up): F1 admin-zone glob is now enumerated from `.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-30` (zone-detection lives there, not in a standalone `zone-detection.md`). Strict, creative, and boundary path sets are explicit. Residual: the operator's prompt phrasing "inspector, screen, tab" (frequent-prompts.md:29) maps `inspector` to the CREATIVE zone in the skill glob, so an inspector edit is relaxed, not strict; the prompt's looser wording and the skill glob agree once "admin in app" is read as the embed/pages set, not literally every screen.
4. I1 "destructive op" list is illustrative; no single source enumerates every destructive operation. Drawn from the distributed-HITL principle plus the autonomy ceiling.
5. H3 (do not edit CLAUDE.md mid-feature) is a cache-performance rule from one skill; whether the operator treats it as a hard gate or a soft preference is uncertain. Marked ESCALATE rather than DENY.
6. Personal `shopify.app.toml` (gitignored) editability (C1 exception) is stated in memory but the agent should still confirm the file is the gitignored personal one, not an env variant, before editing.

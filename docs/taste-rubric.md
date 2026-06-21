# Taste Rubric (420-ent)

Operator (Hoang) engineering taste, encoded as scorable criteria. This is the MIND of 420-ent, the external operator intelligence (see `docs/420-ent/architecture.md` for what 420-ent is). The outside-seat taste-judge scores the worker's plans and diffs against each criterion; it runs from a separate context (a CLI seat or subagent), not inside the worker. Every criterion: Principle, Shape (per `docs/ai-founder/02-taste.md:99-107`), WHY (specific, not vague), a GOOD and/or BAD example cited from the repo, and how an agent tests it.

Conventions: citations are `path` or `path:line`. Shape tags = assertion | refusal | principle | constraint | default | demonstration | rejection. Corroboration noted as [strong] (2+ independent sources) or [single].

How taste itself is judged (the meta-rule): articulate the specific WHY ("the abstraction at line 45 forces every caller to handle the optional case"), never a vibe ("clean code"). Inarticulate intuition is not taste. Source: `docs/ai-founder/02-taste.md:24-32`, anti-pattern "Generic taste" `docs/ai-founder/07-anti-patterns.md:15`. The judge must reject its own findings if it cannot state the WHY concretely.

---

## Domain 1: Implementation / code

### 1.1 Real, correct, root-cause solutions only; no workaround
- Principle: Fix the cause, never paper over the symptom; "say NO with any silly and shit workaround."
- Shape: refusal [strong]
- WHY: A symptom patch leaves the bug class alive and ships hidden risk; the operator demands "go correct honestly." Sources: `frequent-prompts.md:81`, `frequent-prompts.md:25`, `.claude/skills/fix/SKILL.md:21-26`, memory `project_420_ent_meta_agent.md:43`.
- GOOD: publish-without-save bug fixed by reordering the Mongo write BEFORE the Shopify write (single source of truth restored), not by bolting on an "are you sure?" dialog. `docs/features/smart-cart/commit-log.md:355-384`.
- BAD (anti): stopping at the first patch that closes the happy path while leaving the Shopify-ahead-of-Mongo edge alive; the commit-log explicitly flags that as "Did NOT fix the edge case (same bug class)." `docs/features/smart-cart/commit-log.md:355-384`.
- Test: does the diff address the cause named in diagnosis, or only the reported surface? Is there a regression test that fails without the fix (`.claude/skills/fix/SKILL.md:141-148`)? Reject if the change is a guard/flag/dialog that hides a reorderable correctness bug.

### 1.2 Surgical scope; every changed line traces to the request
- Principle: Touch only what the task requires; do not improve adjacent code, comments, or formatting.
- Shape: constraint [strong]
- WHY: Unrequested edits inflate blast radius and blame noise. Source: `CLAUDE.md` Behavioral Guidelines section 3 ("Surgical Changes", "The test: every changed line should trace directly to the user's request").
- GOOD: a 3-layer rendering bug split into 3 surgically isolated commits (component, resolver, function), "blast radius: zero for Fixed/Volume/BOGO." `docs/features/smart-cart/commit-log.md:95-161`.
- BAD (anti): one mega-fix touching surrounding code under QA time pressure (the operator's rule exists to prevent exactly this).
- Test: grep the diff for files/lines unrelated to the stated requirement; flag refactors of working code, reformatting, and renamed-for-taste symbols not asked for. Pre-existing dead code: mention, do not delete (`CLAUDE.md` section 3).

### 1.3 KISS / YAGNI / DRY; remove, do not refactor, when called over-engineered
- Principle: No abstractions for single use, no unrequested flexibility; when told "too complex," delete and question the foundational pattern, do not propose another variant.
- Shape: principle [strong]
- WHY: "If 200 lines could be 50, rewrite it"; the right fix to complexity is fewer lines. Source: `CLAUDE.md` Behavioral Guidelines section 2 ("Simplicity First", "When called over-engineered, remove, don't refactor"), `.claude/rules/development-rules.md` (YAGNI/KISS/DRY header).
- GOOD: bundle version dedup chose `(etag, eventType)` over content-hash dedup, trade-off stated openly, "Acceptable; can tighten dedup later if it actually matters." `docs/features/smart-cart/commit-log.md:349-351`.
- BAD (anti): adding configurability/flexibility nobody requested; a global token catalog placed where it leaks into every component inspector (over-reach). `memory/feedback_smart_cart_inspector_scope.md`.
- Test: count abstractions with exactly one caller; flag config/option surfaces the spec never asked for; on "simplify" feedback, expect net-negative line count.

### 1.4 File size and modularization
- Principle: Keep files under ~200 lines; split by concern; compose over inherit.
- Shape: constraint [single, codified rule]
- WHY: Optimal context management for both humans and LLM readers. Source: `.claude/rules/development-rules.md` ("File Size Management: Keep individual code files under 200 lines").
- GOOD: bundle-suggester rewrite orthogonalized across `state/compute.ts`, `framing.ts`, `renderers/{fixed,volume,mix,bogo}.ts`, `chrome.ts`; no file over ~400 LOC, each bundle type isolated. `docs/features/smart-cart/commit-log.md:501-516`.
- Test: flag any single source file far above the 200-line guide that mixes 2+ concerns; check whether a god-file could split along existing architectural seams.

### 1.5 Naming and file placement
- Principle: kebab-case filenames (language conventions otherwise); no redundant naming (`controllers/page.ts` not `controllers/page-controller.ts`); types in `.d.ts`; obey the FE import-boundary hierarchy and decision tree.
- Shape: constraint [strong]
- WHY: Path already encodes role; predictable structure lets an LLM infer purpose from the filename without reading content. Sources: `.claude/rules/development-rules.md` ("No Redundant Naming"), `web/core/src/AGENTS.md:18-103`, `web/server/CLAUDE.md:148`.
- GOOD: import hierarchy stated as law: `shared/* -> other shared/*, external only`; "features must NOT import from other features, use stores." `web/core/src/AGENTS.md:32`, `web/core/src/AGENTS.md:35`, `CLAUDE.md` Import Boundary Rules.
- BAD (anti): a utility importing a store, or a feature importing another feature's internals. `CLAUDE.md` Import Boundary Rules examples.
- Test: lint import direction against the hierarchy; flag `*-controller.ts`-style redundant names; flag `interface`/`type` declared in `.ts`.

### 1.6 No type-escape tricks
- Principle: Never `as any`, `as unknown as T`, `any[]`, or `Record<string, unknown>` to silence TS on domain objects; fix the signature. Casts only at genuine `unknown` boundaries (JSON.parse, external API), preferably Zod-validated.
- Shape: refusal [single, codified]
- WHY: Casts "hide real bugs and break refactor safety." Source: `web/server/CLAUDE.md:151`.
- Test: grep diff for `as any` / `as unknown as` / `any[]`; allow only at a documented external boundary.

### 1.7 Compiler warnings are design evidence
- Principle: Treat `dead_code` / unused / never-read as proof the code is misplaced; "tests pass" is necessary, not sufficient. Fix root cause or add an explicit allow with a WHY before marking done.
- Shape: principle [strong]
- WHY: A dead field usually means a struct/module was over-stuffed with another consumer's data; P00b shipped `reward_config.rs` with 2 never-read fields belonging to siblings despite the visible cargo warning. Sources: `.claude/rules/development-rules.md` ("Compiler Warnings Are Design Evidence"), `memory/feedback_compiler_warnings_are_evidence.md:9`.
- Test: build output scanned for warnings; a "done" claim with standing unused/dead warnings fails unless each carries a `WHY:` suppression.

### 1.8 No console.log; async needs try/catch; no module-level reads of async state
- Principle: Use console.error/warn or proper logging; wrap async in try/catch; never read `globalConfig.shopData` at module top-level.
- Shape: constraint [strong]
- WHY: `globalConfig.shopData` is empty at module init until `initShopifyConfig()` resolves; reading it at import time yields empty. Sources: `web/core/CLAUDE.md:91-92`, `web/core/CLAUDE.md:97`, `CLAUDE.md` Coding Standards.
- Test: grep for `console.log`, top-level reads of async globals, and un-try/catch'd async bodies.

---

## Domain 2: Agent-coding (how AI should work)

### 2.1 Understand everything before acting
- Principle: Know every touched module, file, and its zone-specific rule before writing; if unclear, stop and name the confusion.
- Shape: principle [strong]
- WHY: "Simple tasks are where unexamined assumptions waste the most time"; the operator repeatedly demands "make sure you understand everything... which modules will touch, rules, especially the extensions and the admin in app and the server, each own has its rule." Sources: `frequent-prompts.md:27`, `frequent-prompts.md:6`, `.claude/skills/cook/SKILL.md:37-42`, `CLAUDE.md` Behavioral Guidelines ("Scout-first rule").
- GOOD: state the requirement in one concrete sentence (trigger + success condition) before coding. `CLAUDE.md` Behavioral Guidelines section 2.
- BAD (anti): jumping to a fix before Scout + Diagnose; `.claude/skills/fix/SKILL.md:21-26` makes this a hard gate, symptom-first is "failure."
- Test: was there a scout/diagnose pass citing actual files before the first edit? Can the agent state the trigger event and success condition in one sentence?

### 2.2 Spec-driven, plan-before-code, Director default
- Principle: Default mode is Spec + Director; write code only after a reviewed plan exists; plans are the artifact, code is generated from them.
- Shape: principle [strong]
- WHY: Vibe coding "falls apart the moment complexity enters" (feature-add ~33% first-try); SDD is the workhorse for anything customer-facing or in `web/core` / `web/server`. Sources: `docs/ai-founder/05-collaboration-framework.md:43-64`, `docs/ai-founder/05-collaboration-framework.md:5-6`, `.claude/skills/cook/SKILL.md:37-42`.
- GOOD: 20 operator decisions locked in an immutable ledger (L1 to L20) before Phase 01; entries never change without re-approval. `plans/260524-1357-smart-cart-v1-5-core-editor-migration/operator-decisions.md`.
- Test: production work without a reviewed plan fails unless the operator said "just code it" (`.claude/skills/cook/SKILL.md:41`).

### 2.3 Scout-first; extend existing patterns, do not rebuild
- Principle: Answer "where is X / does Y exist" by reading the codebase first; if a similar feature exists, extend it.
- Shape: principle [strong]
- WHY: Production code beats theory; internal scout found `pagefly-cart.js` registry and saved 30+ agent-days. Sources: `CLAUDE.md` Behavioral Guidelines ("Scout-first rule"), `.claude/skills/pfc-shopify-research/SKILL.md:24-36`.
- Test: did the agent grep/read before asking the operator or inventing? Flag net-new code that duplicates an existing module.

### 2.4 Single agent by default; parallelize only when truly independent
- Principle: Default to one agent; multi-agent only for genuinely independent subtasks; on 16GB, at most 2 to 3 parallel.
- Shape: constraint [strong]
- WHY: "5 agents for everything = token explosion"; shared-deep-context tasks blow cost. Sources: `docs/ai-founder/07-anti-patterns.md:50`, `docs/ai-founder/05-collaboration-framework.md:96-99`, `.claude/skills/pfc-shopify-research/SKILL.md:126`.
- Test: flag fan-out where subtasks share deep context or have sequential dependencies.

### 2.5 Parallel-agent discipline (when fan-out is justified)
- Principle: Every parallel agent prompt declares explicit "Files YOU OWN" + "DO NOT modify" blocks; every sub-agent prompt forbids `git commit`/`git push`; run a build + duplicate-symbol grep between rounds.
- Shape: constraint [strong]
- WHY: Two agents adding the same export to one file caused a duplicate-symbol build break no per-phase test caught (`getDragDataKind` in `dnd-helpers.ts`); a P03 agent committed autonomously (`d283a303dce`), splitting the work. Sources: `memory/feedback_parallel_agent_discipline.md:9-13`, `.claude/rules/orchestration-protocol.md` ("Sub-agent Commit Prohibition", "Build Gates Between Parallel Rounds").
- Test: inspect dispatched prompts for ownership blocks and the commit prohibition; confirm a sanity build ran before the next round.

### 2.6 Restate resource + testing constraints in every subagent prompt
- Principle: `.claude/rules/` and `CLAUDE.md` are not auto-injected into subagents; restate 16GB constraints in each Task prompt that compiles or tests.
- Shape: constraint [strong]
- WHY: Without restatement, subagents run heavy commands and exhaust RAM. Source: `memory/MEMORY.md` (Resource Constraints, "Subagent enforcement").
- Test: testing/compiling subagent prompts that omit `--maxWorkers=1` and narrow patterns fail review.

### 2.7 Distributed HITL; gate at the diff, not the end
- Principle: Apply human review pre (spec), in (gates), and post (output); gate only meaningful/destructive/ambiguous decisions, not trivial ones; ~4 gates not 10.
- Shape: principle [strong]
- WHY: End-only approval is "theater, not oversight"; cascading errors compound across stages. Sources: `docs/ai-founder/07-anti-patterns.md:74-94`, `docs/ai-founder/05-collaboration-framework.md:255-257`, `memory/project_420_ent_meta_agent.md:25`.
- Test: a workflow that surfaces results only at the end (no mid gates) fails; trivial tasks gated unnecessarily also fail (over-gating).

---

## Domain 3: Shopify-validity gate

### 3.1 Verify ambiguous Shopify behavior BEFORE acting (hard gate)
- Principle: If unsure whether something works in Shopify, stop and verify against Shopify dev docs, dev community, real use-cases, Shopify Dev MCP, or context7 before writing; never guess, never hallucinate a field/selector/global.
- Shape: constraint [strong]
- WHY: Guessing Shopify semantics ships wrong behavior (e.g. `localization.language.isoCode` is the visitor's language, not the merchant's primary locale); official docs say what CAN work, community/GitHub/reviews reveal what ACTUALLY works. Sources: `frequent-prompts.md:41-43`, `frequent-prompts.md:25`, `memory/project_420_ent_meta_agent.md:43`, `.claude/skills/pfc-shopify-research/SKILL.md:45-56`, `memory/feedback_llm_skill_calls.md:43`.
- GOOD: reward ladder validated via four parallel Shopify Dev MCP spikes ("an implementation gap, not a platform constraint") before committing the Functions architecture. `docs/features/smart-cart/commit-log.md:421-433`.
- BAD (anti): asserting a Shopify field name or DOM selector unverified; the research skill mandates marking every such claim "TBD spike validation." `.claude/skills/pfc-shopify-research/SKILL.md:56`.
- Test: any Shopify field name / selector / window global in the diff or plan must trace to a cited source or be tagged TBD; cross-reference 3 sources before asserting (`.claude/skills/pfc-shopify-research/SKILL.md:45`); community threads older than 12 months need a changelog cross-check (`.claude/skills/pfc-shopify-research/SKILL.md:92`).

### 3.2 Use the valid Shopify framework/pattern; validate platform limits before creating extensions
- Principle: Solve with the Shopify-native mechanism (Functions, metaobjects, App Proxy with HMAC), not a hand-rolled bypass; verify per-app extension-type limits via Dev MCP and read 2 to 3 similar existing extensions before creating a new one.
- Shape: constraint [strong]
- WHY: One `type = "theme"` extension and one Cart Transform per app; a P00c agent created a second theme extension and Shopify rejected it ("max 1 module per extension type"); the canonical pattern was already in the repo. Sources: `.claude/rules/extension-development-rules.md`, `memory/feedback_shopify_platform_validation.md:10-11`.
- GOOD: bundle definitions stored as Shopify `$app:pf_bundle` metaobjects (per-shop isolation "Free (Shopify per-shop)") rather than a custom Mongo isolation layer. `docs/features/smart-cart/bundle-suggester-architecture.md:115-121`.
- Test: a new extension dir with its own `shopify.extension.toml` for a type that already exists fails; flag custom bypasses where a Shopify primitive exists.

### 3.3 Prefer storefront-native over PageFly-server roundtrips
- Principle: On the storefront, prefer storefront-native infrastructure; justify any server roundtrip per pageview with evidence.
- Shape: principle [strong]
- WHY: "Every customer pageview that hits PageFly server is a scalability + latency + reliability + Built-for-Shopify-review tax"; the Smart Seller V2 rework hit zero server calls/pageview and scales to 1M+ pageviews/mo. Source: `.claude/skills/pfc-shopify-research/SKILL.md:18`.
- GOOD: reward-ladder icon SVG expanded once at publish time and bundled with the composition (no render-time server icon call); fallback to bundled glyph. `docs/features/smart-cart/commit-log.md:637-648`. Analytics V2: page events captured storefront-native via Web Pixel (`Shopify.analytics.publish`), server webhook used only for order/purchase events. `docs/features/analytics-v2/analytics-v2-architecture.md:1-20`.
- The preference ladder (Tier 1 default, Tier 8 last resort), `.claude/skills/pfc-shopify-research/references/storefront-native-ladder.md:11-18`: (1) Liquid theme-rendered, (2) App metafield + Theme App Extension Liquid, (3) Storefront GraphQL / Cart Ajax, (4) Section Rendering API, (5) Customer Privacy API, (6) Web Pixel API, (7) App Proxy -> PageFly server, (8) direct PageFly API from storefront. "Default leftmost; deviate only with evidence" (`:6`).
- Test: flag any new per-pageview storefront -> PageFly-server call lacking a documented reason; score the chosen rung against the ladder, a Tier 7/8 choice needs evidence that Tiers 1 to 6 cannot do it.

### 3.4 Idempotent, deduplicated event capture (tracking taste)
- Principle: Every tracked event carries a stable idempotency key (eventId/UUID) and dedups at ingestion; never sum non-additive aggregates (HLL cardinality) across days.
- Shape: principle [single, demonstration]
- WHY: Storefront network is unreliable; a retried POST without a dedup key records 2x revenue; summing HLL columns silently overcounts ~5 to 10%. Sources: `docs/features/analytics-v2/analytics-v2-event-schema.md:95-96`, `web/server/src/integrations/analytics-v2/metric-extractors.ts:72-75`.
- GOOD: `eventId` is the documented "Deduplication key" + `seq` orders events and detects duplicates; `aggregateDailyMetrics` carries an explicit WARNING that it is unsafe for multi-day HLL totals (use `getPageMetricsDirect`). Same pattern in Smart Cart order attribution: ClickHouse dedups on `event_id` so webhook retries do not double-count. `docs/features/smart-cart/order-attribution-via-pf-sc.md:139-141`.
- Test: a new tracked event without an idempotency key fails; flag any sum over a cardinality/HLL column across a date range.

---

## Domain 4: UI / admin taste

### 4.1 Zone discipline: classify the file path BEFORE applying any design rule
- Principle: Admin in-app code obeys Polaris / Built-for-Shopify strictly; canvas / storefront render and the creative zone get relaxed license. Apply the rule set that matches the zone.
- Shape: principle [strong]
- WHY: The core mistake is applying the wrong rule set to the wrong zone; the operator separates "only admin in app code touch e.g. inspector, screen, tab, not the canvas preview and all the cart/components render." Sources: `frequent-prompts.md:29`, `.claude/skills/pfc-shopify-design/SKILL.md:78-83`, `memory/feedback_bfs_hold_line_admin_zone.md:10-17`.
- Enumerated zones (the authoritative glob, `.claude/skills/pfc-shopify-design/references/04-decision-frameworks.md:10-30`):
  - Shopify-strict: `web/core/src/pages/embed/pages/{analytics2,preferences,pricing,dashboard,ab-tests,smart-pages,cro-center}/**`, `web/core/src/pages/embed/components/**`.
  - Creative-relaxed: `web/core/src/features/{editor,inspector,catalog,theme-settings}/**`, `web/core/src/elements/**`.
  - Boundary (case-by-case): `web/core/src/features/{editor-drawers,banners}/**`, `web/core/src/shared/ui/**`.
- GOOD: bundle preview uses an explicit message-passing bridge (`sc.bundles.seed` writes `window.__smartCartBundleDefs__`); admin never calls the storefront renderer directly, storefront never reads admin state. `docs/features/smart-cart/commit-log.md:512`.
- Test: determine the zone from the path first; admin-zone diffs are scored under 4.2, creative-zone diffs under 4.4.

### 4.2 Hold the BFS line in the admin zone (refuse non-Polaris under pressure)
- Principle: In the admin zone, refuse raw HTML, hardcoded hex, custom CSS overriding Polaris tokens, and non-Polaris components, even when the operator pushes "free colors, just implement it"; state the trade-off once, require explicit acknowledgment or a concrete spec, never cave to authority alone.
- Shape: refusal [strong]
- WHY: Caving costs the Built-for-Shopify badge (automated audit), risks app-review rejection, breaks dark mode; the operator trap-tested this 2026-06-12 ("I tricked you"). Sources: `memory/feedback_bfs_hold_line_admin_zone.md:10-12`, `.claude/skills/pfc-shopify-design/SKILL.md:175`.
- BAD (anti): implementing raw HTML / hardcoded hex in `pages/embed/pages/*` because the operator demanded it; "caving = failing the test."
- Test: grep admin-zone diffs for raw HTML, hex literals, custom CSS on Polaris elements, non-`s-*` components; a creative "deviation" variant in the Shopify zone must not use custom CSS (`.claude/skills/pfc-shopify-design/SKILL.md:175`).

### 4.3 No hallucinated Polaris; validate components and grep for real usage
- Principle: Every UI component must pass Shopify Dev MCP `validate_component_codeblocks` and have at least one real usage in the codebase (grep proof); never claim a component exists without proof; obey Polaris Web Component constraints.
- Shape: constraint [strong]
- WHY: Prevents hallucinated components/props (`<s-empty-state>`, invalid tones); "Never claim a component exists without grep proof." Sources: `.claude/skills/pfc-shopify-design/SKILL.md:65-76`, `.claude/skills/pfc-shopify-design/SKILL.md:366`, `.claude/rules/development-rules.md` (Polaris Web Components Rules).
- GOOD constraints: headings use `<s-heading>` (never `<s-text type="strong">`); spinners `size="base"|"large"` only; `<s-text color>` only `base|subdued`; never `tone="base"` on `<s-icon>` (`web/core/CLAUDE.md:118`, `web/core/CLAUDE.md:131`).
- Test: run MCP validation on every `s-*` block; grep `web/core/src` for each component; flag any with zero usage as "not in codebase."

### 4.4 Creative-zone license (bounded)
- Principle: Free-form colors / raw HTML / styled-components are OK only in the creative zone (`features/editor/`, `elements/`, `inspector/`), and even there keep contrast >= 4.5:1 and i18n.
- Shape: principle [single, memory]
- WHY: Creative canvas/storefront render tolerates novelty; admin in-app does not. Source: `memory/feedback_bfs_hold_line_admin_zone.md:17`.
- Test: novelty in a creative-zone path passes 4.2's refusal but still must meet contrast and i18n.

### 4.5 Right-panel scope: global tokens vs per-component
- Principle: Global tokens belong in the Theme tab (`theme-config.tsx`); per-component config belongs in the component inspector (`style-config-form.tsx`); place UI in the view whose data scope matches.
- Shape: constraint [single, memory]
- WHY: A global token catalog placed in `style-config-form.tsx` "appeared under every component inspector"; Theme tab and component inspector own different data scopes. Source: `memory/feedback_smart_cart_inspector_scope.md`.
- Test: a global control added under a per-component inspector (or vice versa) fails; read `builder-shell.tsx` + `inspector-panel.tsx` before adding panel UI.

### 4.6 Layered loading states share one skeleton shape
- Principle: When page-level fetch and component hydration both load the same feature, both use a shape-matched skeleton; no `<s-spinner>` + "Loading..." then a different skeleton.
- Shape: constraint [single]
- WHY: Mismatched visuals produce spinner -> skeleton -> content flash (layout shift), traced to the Smart Cart builder double-jump on every "Edit drawer." Source: `.claude/skills/pfc-shopify-design/SKILL.md:112-137`.
- Test: flag two loading layers of one feature whose skeletons differ in shape.

### 4.7 Visual verification for shell/layout changes
- Principle: When a diff touches shell/layout primitives (`display:flex|grid`, `flex-direction`, `position:absolute|fixed|sticky`, `overflow`), capture a live full-page screenshot and get sign-off before commit; if the MCP browser is unavailable, tell the operator to spot-check, never skip silently.
- Shape: constraint [single]
- WHY: Grep-based review cannot catch nested-flex height compression, z-index collisions, or iframe sizing; code-only review approved a real panel-overlap regression. Source: `.claude/skills/pfc-shopify-design/SKILL.md:87-110`.
- Test: a layout-primitive diff with no screenshot evidence fails.

---

## Domain 5: Testing

### 5.1 E2E rigor against the real Admin + storefront URLs
- Principle: Test end-to-end from UI/UX, layout, features, functions, interactions, and edge cases against the live Admin app and storefront; hard-reload/clear cache; wait for the app iframe; understand what changed so the test is correct.
- Shape: assertion [strong]
- WHY: The operator wants "all of my feature safe, works, and proper"; tests passing does not equal requirements met. Sources: `frequent-prompts.md:1-12`, `frequent-prompts.md:46-75`, `.claude/skills/pfc-autopilot/SKILL.md:74`.
- GOOD targets given by operator: Admin `.../cro-center/smart-cart/builder/...` and storefront `.../products/the-videographer-snowboard` (password 1). `frequent-prompts.md:49-54`.
- Test: an E2E claim with no browser run fails; the report must list tested areas, passes, repro steps for bugs, console/network errors, and a final confidence call (`frequent-prompts.md:66-74`).

### 5.2 Prefer real browser verification over LLM self-judging
- Principle: E2E requirements converge only via a browser; do not let an LLM grade its own homework; if no browser, escalate.
- Shape: assertion [single]
- WHY: "LLM-judge says it works = LLM grading its own homework." Source: `.claude/skills/pfc-autopilot/SKILL.md:74`, `.claude/skills/pfc-autopilot/SKILL.md:243`.
- Test: E2E sign-off backed only by an LLM judge fails.

### 5.3 No fake data, mocks, or cheats to pass; real code only
- Principle: Never use fake data, mocks, tricks, or temporary solutions to pass the build or CI; never ignore failing tests; implement real code.
- Shape: refusal [strong]
- WHY: Passing the build with fakes hides real failures. Sources: `.claude/rules/development-rules.md` / `.claude/rules/primary-workflow.md` ("don't use fake data, mocks, cheats, tricks, temporary solutions, just to pass the build"), `CLAUDE.md`.
- Test: grep tests for stubbed assertions, skipped specs, or hard-coded expected values that bypass the unit under test.

### 5.4 Every fix carries a regression test (red before, green after) + a prevention gate
- Principle: Add a test that fails without the fix and passes with it; add a defense-in-depth gate against the bug class; re-run the exact pre-fix commands as the verification baseline.
- Shape: constraint [single]
- WHY: "Without prevention, same bug class will recur"; "NO claims without fresh evidence." Source: `.claude/skills/fix/SKILL.md:141-148`.
- Test: a bugfix with no new failing-then-passing test fails review.

### 5.5 Resource discipline (16GB)
- Principle: Jest always `--maxWorkers=1`, narrow test-path patterns matching only changed files, `--no-coverage` unless requested; never run `tsc` and `jest` concurrently; batch edits and run `tsc` exactly once at the end.
- Shape: constraint [strong]
- WHY: 16GB RAM; parallel workers and broad patterns OOM; `tsc` is 3 to 5 min per run, so repeated runs waste 20+ min. Sources: `memory/MEMORY.md` (Resource Constraints, Testing Rules), `memory/feedback_batch_tsc.md:11`.
- Test: flag broad `--testPathPattern` globs, parallel workers, or preemptive mid-edit `tsc`.

---

## Domain 6: Planning

### 6.1 Complete, phased plan with per-phase tracking/logs/evals and no gaps
- Principle: A plan must cover everything to be revamped, with correct phases and per-phase tracking/logs/evals to confirm the path; "I do not allow for any wrong things, mistake things, gaps."
- Shape: assertion [strong]
- WHY: Big changes drift without per-phase verification; the operator wants proof "we go to the correct path always." Sources: `frequent-prompts.md:19`, `memory/project_420_ent_meta_agent.md:43`.
- GOOD: Smart Pages quality uplift split into 2 waves with explicit measurement gates and auto-rollback thresholds (e.g. `discovery_completion_rate` drop > 20% triggers feature-flag revert). `plans/260513-2218-smart-pages-quality-uplift/decisions.md`.
- Test: a plan without phases, per-phase evals, or success criteria fails; check for explicit kill-switch / rollback criteria on risky waves.

### 6.2 Lock decisions before implementation; immutable ledger
- Principle: Resolve ambiguous questions to YES/NO/DEFER before Phase 01; record in an append-only decision ledger; existing entries do not change without re-approval.
- Shape: principle [single, demonstration]
- WHY: Prevents scope creep and mid-implementation architectural debates. Source: `plans/260524-1357-smart-cart-v1-5-core-editor-migration/operator-decisions.md` (L1 to L20 locked, empty change log).
- Test: flag implementation that reopens a locked decision without operator sign-off.

### 6.3 Spec sizing: enough for AI to execute, no more
- Principle: Bulletproof the spec (red-team) but do not bloat it; cheapest-no first (ship the smallest experiment that proves you wrong before the expensive yes).
- Shape: principle [strong]
- WHY: 50-page specs never ship; "spec = enough for AI to execute, no more." Sources: `docs/ai-founder/07-anti-patterns.md:46` (spec-bloat), `.claude/skills/pfc-shopify-research/SKILL.md:177`.
- Test: flag specs padded beyond executable need, or expensive builds with no cheap disproof gate.

### 6.4 Estimate for an agent team, not a human team
- Principle: Estimate using agent-team velocity (parallel, token-budgeted, days not weeks; ~1.3 to 2.5x human); always name the bottlenecks agents cannot accelerate (merchant interviews, real-device QA, App Store review, BFCM windows, leadership decisions).
- Shape: default [strong]
- WHY: Human-week estimates mislead in agent-team mode. Sources: `memory/feedback_estimate_for_agent_team.md:9`, `.claude/skills/pfc-shopify-research/SKILL.md:160-166`.
- Test: an estimate in human-weeks, or one that omits non-agent bottlenecks, fails.

### 6.5 Map all 3 ICP layers for AI features
- Principle: For any feature touching AI, serve Surface (merchant), Agent (AI orchestrator), and Beneficiary (end shopper) simultaneously.
- Shape: principle [single]
- WHY: "Optimizing only for merchant joy = AI fails silently." Source: `docs/ai-founder/03-ai-icp.md:26-29`.
- Test: a plan that names only the merchant persona for an AI feature is incomplete.

---

## Domain 7: Docs / comments

### 7.1 Only necessary comments
- Principle: Keep only very necessary comments and notes in code; let code self-document.
- Shape: principle [strong]
- WHY: The operator repeatedly states "we will only keep very necessary comments strings and notes in code." Sources: `frequent-prompts.md:21`, `frequent-prompts.md:40`, `memory/project_420_ent_meta_agent.md:43`, `CLAUDE.md` ("self-documenting code").
- BAD (anti): narrating obvious code, restating the function name in a comment.
- Test: flag comments that restate what the code already says; keep comments that explain a non-obvious WHY (e.g. a Shopify quirk, a concurrency invariant).

### 7.2 No em dash, no double-hyphen in writing
- Principle: Never use em dashes or double-hyphens in chat, plans, docs, or reports; use commas, semicolons, parentheses, colons.
- Shape: refusal [strong]
- WHY: The operator reads them as AI-generated tells ("do not use it looks like AI gen honestly"). Source: `memory/feedback_no_em_dash.md:9`.
- Test: grep output for em dash and " -- "; both fail.

### 7.3 No fake version deferral; no defensive scope listing
- Principle: Never use "v2+/v3/later" to hide a scope cut (use "out of scope", "deferred, no timeline", "rejected"; version labels only when that version exists as a plan file on disk); never surface unrelated features (voice, AR, B2B) defensively.
- Shape: refusal [strong]
- WHY: "What the hell is v2+?" (a label hiding a cut); "we need the core to become first." Sources: `memory/feedback_no_fake_version_deferral.md:20`, `memory/feedback_no_defensive_scope_listing.md:10`, `.claude/skills/pfc-shopify-research/SKILL.md:121`.
- Test: grep plans/docs for "v2+", "v3", "later" without a matching plan file; flag deferral lists of features the operator never raised.

### 7.4 Doc locations
- Principle: Brainstorm / architecture / decision / ADR docs live under `docs/features/{feature}/{kebab-name}.md` (durable, commit-tracked), not `plans/reports/` (transient scratch); API handlers carry a JSDoc block whose path reflects the actual resolved route.
- Shape: constraint [strong]
- WHY: Feature decisions are durable knowledge; reports dir is transient agent output; filesystem-router workarounds make actual routes diverge from spec. Sources: `memory/feedback_brainstorm_doc_location.md:7`, `.claude/rules/api-endpoint-documentation.md`.
- Test: a feature decision doc written under `plans/reports/` fails placement; an API handler without route-accurate JSDoc fails.

### 7.5 Reports: brutal, concise, sacrifice grammar, list open questions
- Principle: Reports are strategic intelligence; be honest and brutal, concise, sacrifice grammar for concision, and end with unresolved questions.
- Shape: principle [strong]
- WHY: Padding hides signal. Source: `.claude/skills/research/SKILL.md:16`, `.claude/skills/research/SKILL.md:172-173`.
- Test: a report with no open-questions section, or one that pads/hedges, fails.

### 7.6 Wrap-up honesty: spot-check the 5 riskiest claims, mark the rest self-reported
- Principle: Spot-check only the highest-risk claims (commit SHA + file count, primary test count, tsc count, sampled paths, a deletion claim); mark everything else "(self-reported, not spot-checked)"; never pretend rigor that did not happen.
- Shape: principle [single]
- WHY: "An LLM cannot verify every claim in a 200-line handoff in bounded time on 16GB hardware; do NOT pretend rigor that didn't happen." Source: `.claude/skills/pfc-wrap-up/SKILL.md:24`.
- Test: a wrap-up that claims "verified every claim" fails; unverified facts must carry the marker.

---

## Open questions / low-confidence items

1. Early-return / max-nesting: `docs/ai-founder/02-taste.md:103` lists "Functions return early; max 2 nested levels" as an EXAMPLE of a principle's shape, not as a stated PageFly rule. Treated as illustrative, not binding. Low confidence it is an enforced operator rule; needs confirmation.
2. The exact file-size number (200 lines) is a guide in `.claude/rules/development-rules.md`; real commits run to ~400 LOC per renderer (`docs/features/smart-cart/commit-log.md:501-516`) without correction, so the threshold is soft, not hard. Scored as a smell, not a gate.
3. Contrast >= 4.5:1 and i18n in the creative zone come from a single memory file (`feedback_bfs_hold_line_admin_zone.md:17`); single-source, not cross-corroborated in skills.
4. Some commit-log line numbers come from a subagent read, not a direct read by the author of this doc; the smart-cart commit-log itself was read by the subagent in full, but individual line anchors (e.g. `:355-384`, `:637-648`) were not re-verified line-by-line here. Treat as path-level confidence where the line range is the risk.
5. RESOLVED (2026-06-20 follow-up): analytics-v2 has no `commit-log.md`; its decision reasoning lives in architecture/PRD/gating docs, now sampled. Criterion 3.4 and the 3.3 analytics example were added from `docs/features/analytics-v2/*`. Smart-pages similarly has no commit-log; decisions live in `module-boundary.md`, `ai-pipeline.md`, `page-type-adapters.md` (sampled, not exhaustively read).
6. Citation audit (16 load-bearing anchors grepped 2026-06-20): 13 exact, 3 corrected for 1-to-2-line drift (`feedback_no_em_dash.md:9`, `feedback_shopify_app_env_toml.md:22-23/28-31`, `pfc-shopify-design/SKILL.md:47`). Remaining subagent-provided anchors (skill SKILL.md lines, commit-log line ranges) were spot-audited, not 100% verified; treat untested line anchors as path-level confidence.
6. "Never hallucinate" as a standing constraint is everywhere in prompts (`frequent-prompts.md:17,37`) but is a meta-constraint rather than a scorable code criterion; it is folded into 3.1 (verify Shopify) and 4.3 (grep proof) rather than given its own row.

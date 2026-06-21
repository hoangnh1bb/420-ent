# P0: Foundation

Stand up the project and prove the control channel works before any intelligence rides on it. Design: `docs/architecture.md` §5, §15. Roadmap: `plans/roadmap.md`.

## Exit goal

A compiling TypeScript skeleton with frozen interface contracts, plus a passing Codeman smoke test that opens, drives, reads, and restarts a real CLI session with zero intelligence.

## Operator prerequisites (do before p0c)

- [ ] Self-host Codeman; pin or fork a known-good commit. Record its base URL and any token.
- [ ] Log the `claude` CLI into the subscription (this is the brain seat later).
- [ ] Confirm a metered API key for the cheap watcher and vision models (not needed to pass P0, but record it).

## Work

### p0a: TS scaffold + interface contracts (no logic)
- package.json: typescript, tsx, eslint, prettier, vitest. Scripts: build (tsc), lint, test, typecheck.
- tsconfig.json: strict true.
- Directory layout under src/:
  - src/types.ts: Task, EpisodicEntry (typed per architecture §14), Lesson, Verdict, SteerAction, GateDecision.
  - src/codeman/client.ts: interface CodemanClient { openSession(opts), sendInput(id, text), streamEvents(id), answerPrompt(id, decision), restartSession(id), stopSession(id) }.
  - src/memory/store.ts: interface MemoryStore { recall(query): EpisodicEntry[]; append(entry): void; draftLesson(...): Lesson; promote(lesson, approver): void }.
  - src/brain/brain.ts: interface Brain { intake(task); understand(); brief(); steer(); gate(); reflect() }.
  - src/worker/worker.ts: worker session handle type.
  - src/judge/taste-judge.ts: interface TasteJudge { tier1(diff): Verdict[]; tier2(planOrDiff): Verdict }.
  - src/authority/gate.ts: interface AuthorityGate { classify(action): "ALLOW" | "ESCALATE" | "DENY" }.
  - src/router/router.ts: interface ModelRouter { pick(task): "reason" | "cheap" | "vision" }.
- All interfaces only, throw "not implemented" stubs. Goal: a stable contract every later stage codes against.
- .env.example: CODEMAN_BASE_URL, CODEMAN_TOKEN, METERED_API_KEY.

### p0c: Codeman smoke test
- scripts/smoke-codeman.ts (~30 to 50 lines): using CodemanClient implementation (the only concrete code in P0), open a worker session, send a trivial command (for example `echo 420-ent-ok` or a `claude -p` one-shot), read the SSE/event stream until the output appears, assert it contains the marker, then restart and stop the session.
- This is the only place P0 implements real logic; the CodemanClient concrete adapter is built here and frozen behind the interface.

## Implementation steps

1. p0a scaffold and interfaces; `npm run typecheck` clean.
2. Implement the CodemanClient adapter against the running Codeman (operator prereq done).
3. Write and run scripts/smoke-codeman.ts.
4. Iterate until the smoke test passes (handle SSE parsing, timeouts, restart).

## Success criteria

- [ ] `npm run typecheck` and `npm run lint` clean.
- [ ] All interfaces defined; no stray logic outside the CodemanClient adapter and the smoke script.
- [ ] Smoke test opens, drives, reads, restarts, and stops a real CLI session through Codeman, asserting the marker.

## Verify gate

The control channel is proven end to end with zero intelligence. Interfaces are frozen for P1.

## Risks

- Codeman is pre-1.0; its API may drift. Mitigation: pin a commit, keep all Codeman calls inside CodemanClient so churn is one file.
- SSE stream parsing edge cases (partial frames, reconnect). Mitigation: handle in the adapter, covered by the smoke test.

## Out of scope

No brain, no judge, no memory logic, no model routing. Those are P1+.

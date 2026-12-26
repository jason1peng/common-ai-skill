# Plan Quality Checklist

A menu for optional risks, not boilerplate to copy. Scope boundaries (section 1), grounded implementation decisions (section 2), concrete testing and verification (section 3), and the final execution checklist (section 8) belong in every plan. Pull in sections 4–7 only when they reduce real ambiguity for the task at hand; leave the rest out without comment. How the plan reads, including plain wording and its diagram, is covered by `PLAN_WRITING_GUIDE.md`.

## Phase justification test

Default to one phase. A second or later phase earns its place only if at least one holds:

- **(a) Concurrency** — it can genuinely execute at the same time as another unit, with disjoint write boundaries.
- **(b) Gate** — its result must pass a distinct review or validation gate before downstream work continues, and failure would stop or replan that work.
- **(c) Hard boundary** — different writer, worktree, owner, or an explicit handoff artifact.
- **(d) Reversible step** — a separately verifiable, separately reversible step in an ordered migration or deploy sequence, with its own failure-and-recovery mode.

If none holds, the phase becomes implementation bullets inside an adjacent phase. The test does not apply to a single-unit plan; nothing needs justifying there.

Merge on sight:

- Phase per file, layer, module, or component.
- Phase per activity: implementation / testing / documentation split apart.
- Phase per checklist section below.
- Verification-only phases that amount to "run the tests".
- Sequential same-writer phases with no gate or handoff between them.
- "Setup" or "investigate" phases that produce no artifact another phase consumes.

Final question for each phase: *what is lost about execution order, independence, gating, or failure recovery if this merges into its neighbor?* If nothing, merge it.

Inside a phase, pin decisions and boundaries rather than micro-steps: name target files, existing patterns to mirror, settled edge-case rules, and invariants, while omitting pre-written code dumps, brittle line numbers, and mechanical edit lists.

## Scope justification test

Apply this test to every feature, capability, edge case, configuration option, or extensibility hook in the plan, not just to phase count. An item earns a place in the plan only if at least one holds:

- **(a) Requested** — the user explicitly requested it in this task or an earlier turn of the conversation.
- **(b) Approved** — it is a previously approved requirement or feature in an authoritative spec, review, or accepted plan.
- **(c) Required** — it is necessary for correctness, safety, or a stated constraint of the chosen approach, rather than merely convenient or generally robust.
- **(d) Unavoidable** — it is required by the approach already selected, such as a migration step needed for the change to work at all.

If none holds, remove it or record it as deferred. When the user asks to simplify, reduce, or trim a plan, strip speculative future-proofing, unrequested optional edge cases, and hypothetical abstractions; do not drop explicitly requested or previously approved behavior. An earlier draft counts as approved only when the user or another authoritative decision explicitly accepted it. If a later explicit decision conflicts with earlier draft text, the later decision wins. If approval is unclear, ask rather than guessing, and disclose what was removed.

Remove on sight when simplifying:

- Speculative extensibility hooks ("in case we need X later")
- Optional edge cases not in acceptance criteria and not requested
- Configuration flags, feature toggles, or abstractions for hypothetical future use
- Phases or sections that exist only to host the above

Common judgment calls:

- **Requested behavior already exists**: say so in the Overview, keep it under `Not changing`, and verify it still works.
- **Mirroring a pattern** copies its shape, not its extra options; list those extras under `Out of scope`.
- **A caller would break** without an update: updating it is required (c). Improving it beyond that is new scope.
- **Existing code breaks a rule this change documents**: list it as an `Out of scope` follow-up unless the user asked for it.

## 1. Scope boundaries

- What must change; what must not change.
- Compatibility or legacy behavior to preserve.
- Explicit follow-up / out of scope.
- If the user asked to simplify, reduce, or trim the plan, whether every remaining feature, edge case, and phase passes the scope test; list anything removed for that reason.
- For cleanup, revert, or existing-review work: the intended review base or net diff target, and any surfaces that must stay zero-diff against it.

## 2. Implementation grounding and cold-start clarity

Always required, sized to the change. Assume the implementer is an LLM or engineer starting in a fresh session without planning context and without this skill.

- Verified against the live repository before writing: real source/config/doc paths, existing helpers or patterns to mirror, and repository standards (`AGENTS.md`, `CLAUDE.md`, `docs/index.md`, `docs/principles.md` when present). Files to create are marked `(new)`; commands not confirmed to exist and work in this repo are marked `(unverified)`.
- Pinned behavioral and edge-case decisions so the implementer never guesses behavioral or contract intent.
- Callers, consumers, and invariants that must hold, plus generated or local files that must not be committed. Repo-required delivery steps, such as a review loop before the PR, fit in one `Guardrails` line.
- Every data change is classified as schema-only, data migration/backfill, or seeding.
- Decisions and contracts only — no pre-written implementation code dumps, line numbers, or step-by-step mechanical edit scripts (small interface, CLI, or payload shapes are fine when defining a contract).
- Hierarchy of truth, stated in the plan's `Execution rules` block so the implementer sees it: `Scope`, `Not changing`, and behavioral/contract `Decisions` bind execution (stop and ask if one cannot hold); `Targets`, helper signatures, local control flow, and command flags yield to live code, and every deviation is listed in the final report.

## 3. Testing and surface-matched verification

Always required, sized to the change: an item that does not apply says `N/A` with a short reason. Prove real behavior rather than internal mocks or narrow compilation checks.

- **Meaningful behavioral tests**: target test file or suite and concrete scenarios (happy path, key failure/boundary cases, and non-regression). Prefer integration or real entry-point tests over isolated unit mocks that mock away the seam under change; skip useless tests for passive config or trivial data holders.
- **Fail-before-fix proof for bug fixes**: specify how the regression test reproduces the bug (fails without the fix, passes with it) so a tautological test cannot pass by accident.
- **Exact verified commands**: real repository commands for both focused tests and broader affected build, typecheck, and lint checks (never vague `"run tests"`).
- **Surface-matched runtime check** whenever unit tests alone do not exercise the real entry point:
  - *Frontend / UI*: browser usage, Playwright/e2e check, screenshot or DOM verification, or explicit manual browser steps when headless execution is unavailable.
  - *Backend / API / CLI*: direct CLI run or `curl`/HTTP call against a running or in-process server, checking status, payload, and side effects.
  - *Data / worker / state*: realistic input run with saved-state read-back and observable retry or failure behavior.
  - If sandbox, credentials, or missing tooling block the agent from running a live check, or running it would touch live or shared systems, require an explicit `Manual check:` item stating what a human must run and observe — never claim verified without running it.
- **External contracts** (when added or altered): contract-visible operations/entry points; request/response required fields, types, and nullability; status, error, and compatibility behavior.
- **Durable-state shape** (when added or altered): owner table/entity; columns, types, nullability, and defaults; keys/constraints; writer/reader; and saved-data read-back check.
- **Preservation work**: which surfaces need behavioral checks versus zero-diff checks.

## 4. Local prerequisites

Include only when local setup is non-trivial.

- Required profiles, feature flags, runtime modes, services.
- Required environment variables or dummy secrets.
- Required generated assets, dependency install, or build setup.
- Known boot blockers or setup quirks.
- If docs/config advertise an endpoint, port, profile, or run command, how the plan proves that mode actually starts.

## 5. Test data, state, and isolation

Use when the change touches scoped state, tenancy, sessions, caches, request context, feature flags, or shared stores.

- Which distinct scopes or identities to test.
- Whether an interleaved check is needed to prove isolation.
- Whether missing/default/no-context behavior needs verifying.
- What data must not leak across scopes.

## 6. Validation and error expectations

Use when the change touches input validation, status codes, parsing, auth, or failure behavior.

- Which invalid inputs must be tested.
- Expected status code, error shape, or message when it matters.
- Whether any non-2xx failure is acceptable.
- Which validation polish is follow-up rather than required now.

## 7. Multi-phase execution and parallelization

Use only when the work genuinely has more than one justified unit.

- Stable identifier per phase, plus its goal, grounded `Implementation` decisions, prerequisites, justification criterion, and concrete `Verification` that defines its completion gate; only (c) phases also pin the base ref/revision, writer/owner, and ownership handoff record.
- Which units start immediately and which are blocked.
- The exact artifact, decision, or evidence handed to each dependent unit.
- Join point: name the integration step, prerequisite completion gates, and combined final end-to-end evidence.
- Critical path, and which downstream units stop or get replanned if a gate fails.
- Whether concurrency actually reduces elapsed time by more than the coordination and rework it creates.

Conceptually different work is not automatically parallel. Parallel work needs independent write boundaries or an explicit coordination strategy. When work must stay sequential — shared files, mutable state, generated artifacts, undecided contracts, ordered migrations — say so in one line and move on.

## 8. Required final execution checklist

Every final plan ends with an `Execution checklist` section or clear equivalent, even a one-phase plan.

- One task-specific, observable checkbox per justified phase that states its outcome in one short plain line. A single-unit plan gets exactly one checkbox.
- Preceded by the template's `Execution rules` block, copied unchanged.
- Never a checkbox per work item, and never a copy of this canonical checklist.
- Order checkboxes by dependency and reference phase identifiers when they exist.
- Keep implementation decisions, test scenarios, commands, runtime checks, cleanup, and docs expectations inside `Implementation` and `Verification` (or the phase definition); the checkbox names the outcome and does not repeat them.
- Represent parallel waves and their integration point, or state that execution is sequential.
- Unresolved decisions needed before execution, including repository-instruction conflicts, become explicit blockers, not implementer guesswork; non-blocking assumptions are recorded separately.

## 9. Post-execution learning

After a plan is executed, reviewed, debugged, or abandoned, start from the implementer's reported deviations, then convert each lesson into one of:

- a shared-skill candidate, if broadly reusable across repos and workflows;
- repo-specific guidance, if it belongs in that repository's docs or agent instructions;
- a task-specific note only, if it would not generalize.

For shared-skill candidates, provide PR-ready wording rather than silently editing this checklist, unless the user asked and the repo is writable. Prefer replacing existing wording over appending to it.

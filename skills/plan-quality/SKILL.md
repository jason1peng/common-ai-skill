---
name: plan-quality
description: "Keeps implementation plans small, readable, and executable by a cold-start person or LLM: one cohesive change by default, plain words with a small diagram for the approver, grounded Implementation decisions and surface-matched Verification (tests, exact commands, and runtime checks) for the implementer, plus a task-specific execution checklist. Use when creating, reviewing, refining, retrofitting, or learning from a plan, especially when the user asks to write a plan, improve plan quality or readability, review a plan, or identify planning lessons after execution."
---

# Plan Quality

## Overview

Use this skill to turn a request into a small implementation plan that an approver can read quickly and a cold-start implementer (a person or an LLM in a fresh session, often without this skill) can execute reliably. It supports creating, reviewing, refining, retrofitting, and learning from plans.

A good plan is the **shortest** document that lets an approver decide without reading the code and lets a cold-start implementer make the right change and prove it works without guessing. Length, phase count, pre-written code dumps, and jargon are costs, not signals of quality.

This skill is workflow-agnostic. Do not assume any specific delivery system, issue tracker, CI setup, or retrospective format.

## The default plan is one phase

Start every plan as a single cohesive change with no phase identifiers. Add a second phase only when it passes the justification test in `references/PLAN_QUALITY_CHECKLIST.md`. Most tasks — including most multi-file refactors and feature additions — are one phase.

Rough calibration:

| Work | Expected phases |
| --- | --- |
| Any change one person can implement and verify in one sitting | 1 |
| Independent workstreams that can genuinely run concurrently | 1 per stream + 1 integration |
| Ordered migration/deploy with separately reversible steps | 1 per reversible step |

If a plan exceeds 3 phases, treat that as a defect until each phase is individually justified.

## Workflow

1. **Ground in the codebase before drafting.** Read the request, any existing plan, and repo standards when present (`AGENTS.md`, `CLAUDE.md`, `docs/index.md`, `docs/principles.md`). Inspect the actual target files, callers, existing patterns/tests to mirror, and real test/build/typecheck commands — never guess paths or commands. Mark any file the plan creates `(new)` and any command you have not confirmed exists and works in this repo `(unverified)`.
2. Read `references/PLAN_WRITING_GUIDE.md`, then draft the top of the plan (`Overview`, diagram, `Change`) as **one** change in plain words for the approver: scope, what must not change, and high-level done-when outcome, adding one small diagram unless the change is trivial.
3. Draft `Implementation` and `Verification` for a **cold-start implementer** with no memory of the planning conversation, following checklist sections 2 and 3. Pin decisions and boundaries; never paste pre-written code, line numbers, or micro-step edit scripts. Copy the template's `Execution rules` block unchanged: the implementer may not have this skill loaded, so the plan itself must say what binds, what bends, and how to report.
4. Read `references/PLAN_QUALITY_CHECKLIST.md` and pull in only the optional items that reduce real ambiguity for this task. Only when a plan adds or alters an external contract or changes data, require explicit contract/state-shape, data-classification (schema-only, migration/backfill, seeding), and read-back evidence. Always apply its scope test to planned features, edge cases, and future-proofing, removing unrequested scope while preserving explicitly requested or approved behavior.
5. Only if the work truly has separable units: split into `Phases`, write one `Why separate:` justification line per phase, give each phase concrete `Implementation` and `Verification` bullets, and draw the phase order when phases run in parallel.
6. Classify unknowns instead of guessing: decisions needed before execution are explicit blockers; everything else is a recorded assumption or follow-up. Put them under `Blockers and assumptions`, and leave that section out when there are none.
7. End with a task-specific `Execution checklist`: one short checkbox per phase (so usually one checkbox).
8. Reread twice: top sections (`Overview`, diagram, `Change`) as the **approver** who has not opened the code, and bottom sections (`Implementation`, `Verification`) as a **cold-start LLM** checking for unpinned choices, missing callers, or mock-only verification traps.

## Output contract

- Every generated plan starts with a concise `## Overview` section before `## Change` or `## Phases`. Its text is 1–3 plain sentences covering the problem or goal, what changes, and the intended outcome; the diagram, when there is one, comes right after. Keep detailed scope, implementation decisions, and verification commands in the sections that follow.
- Write for two readers, following `references/PLAN_WRITING_GUIDE.md`: plain words, short sentences, one idea per bullet, and project-specific terms explained once in `Overview` and `Change` for the approver; exact paths, symbols, decisions, and commands in `Implementation` and `Verification` for the cold-start implementer.
- Include one small Mermaid diagram in the Overview unless the change is trivial, such as a one-line fix. When phases run in parallel, also draw the phase order under `## Parallelization`. Diagrams illustrate the text and never add scope.
- Scope, out-of-scope, `Implementation`, `Verification`, and `Execution rules` are always present. Size them to the change: for a trivial or docs-only change one line per section is enough, and a sub-bullet that does not apply says `N/A` with a short reason, such as `Commands: N/A, docs only`.
- `Implementation` and `Verification` follow checklist sections 2 and 3. Do not omit discovered paths, patterns to mirror, callers, or settled edge-case rules as "obvious"; do not paste pre-written code, line numbers, or mechanical edit lists.
- `Execution rules` is the template's three-line block, copied unchanged. It is how the hierarchy of truth in checklist section 2 reaches an implementer who never loaded this skill.
- Phase identifiers, `Depends on`, `Produces`, handoffs, waves, and join gates appear **only** in genuinely multi-phase plans. Never write `Depends on: none` for a single-unit plan.
- Each phase in a multi-phase plan carries a one-line `Why separate:` reason that states, in plain words, which checklist phase test (a–d) it meets, for example "runs in parallel with P2; they share no files". A bare letter is not a reason.
- A `Parallelization` line is required only when there is more than one phase; state which phases run concurrently, or that execution is sequential and why.
- The plan ends with an `Execution checklist` (or clearly equivalent heading), one checkbox per phase. Each checkbox states the phase's outcome in one short plain line; the details stay in `Implementation` and `Verification`. Do not create checkboxes for individual work items inside a phase, and do not copy the canonical checklist into the plan.

Default shape — use this unless the justification test forces more:

````md
## Overview
<1–3 plain sentences: the problem or goal, what changes, and the outcome>

```mermaid
flowchart LR
    A[Step that stays the same] --> B[New or changed step] --> C[Result the reader cares about]
    classDef changed fill:#fff4cc,stroke:#d97706,color:#111
    class B changed
```

_Highlighted: <what is new or changed>._

## Change
- Scope: <the one change, in plain words, and where it stops>
- Not changing: <what must stay exactly as it is, user-visible behavior first>
- Out of scope: <explicit follow-up or non-goal the approver should not expect>
- Done when: <plain-language summary of observable proof for the approver>

## Implementation
- Targets: <exact files/modules/entry points to change, files to create marked `(new)`, and existing repo pattern to mirror>
- Decisions: <settled behavior, edge-case rules, and contracts so the implementer never guesses>
- Guardrails: <affected callers, invariants, or repo rules to preserve; no pre-written code dumps>

## Verification
- Tests: <target test file/suite and behavioral cases to assert; for bug fixes, fail-before-fix proof>
- Commands: <exact focused test + build/typecheck/lint commands; mark any not confirmed to work here `(unverified)`>
- Runtime check: <live CLI/API/browser/read-back check, or `Manual check:` if environment-blocked or risky to live systems; `N/A` with reason when tests already run the real entry point>

## Blockers and assumptions
<only when there are any: decisions needed before execution, then assumptions; otherwise omit this section>

## Execution rules
- If live code differs from `Targets`, helper names, or commands, follow the code and list each difference in your final report.
- If a `Scope`, `Not changing`, or `Decisions` item cannot hold, stop and ask before changing behavior.
- Report a check as passed only if you ran it; hand `Manual check:` items to a human.

## Execution checklist
- [ ] <the outcome in one short line>, and all `Verification` checks pass.
````

Multi-phase shape — only when each phase passes the test. Keep it this terse:

````md
## Overview
<1–3 plain sentences: the problem or goal, what changes, and the outcome>

<diagram of the change, as in the default shape>

## Change
- Scope: <the combined change, in plain words, and where it stops>
- Not changing: <what must stay exactly as it is across all phases, user-visible behavior first>
- Out of scope: <explicit follow-up or non-goal across all phases>
- Done when: <plain-language summary of the combined outcome for the approver>

## Phases

### P1: <goal>
- Why separate: runs in parallel with P2; they share no files.
- Implementation: <exact target files/pattern to mirror, pinned decisions, and guardrails>
- Produces: <the file, interface, or result P3 uses>
- Verification: <tests to add/update, exact commands, and runtime check proving P1 works>

### P2: <goal>
- Why separate: runs in parallel with P1; they share no files.
- Implementation: <other target files/pattern to mirror, pinned decisions, and guardrails>
- Verification: <tests to add/update, exact commands, and runtime check proving P2 works>

### P3: <integration goal>
- Depends on: P1, P2
- Why separate: the combined result must pass end-to-end verification before release.
- Implementation: <how P1 and P2 wire together, and integration guardrails>
- Verification: <combined integration tests, full build/test commands, and end-to-end runtime check>

## Parallelization
- P1 and P2 run in parallel because they share no files; P3 starts after both pass their `Verification` checks.

```mermaid
flowchart LR
    P1["P1: short goal"] --> P3["P3: combine and run final checks"]
    P2["P2: short goal"] --> P3
```

## Blockers and assumptions
<only when there are any: decisions needed before execution, then assumptions; otherwise omit this section>

## Execution rules
<the same three lines as in the default shape, unchanged>

## Execution checklist
- [ ] P1: <outcome in one short line>, verified.
- [ ] P2: <outcome in one short line>, verified.
- [ ] P3: <combined outcome>, and all final `Verification` checks pass.
````

## Plan review output

When reviewing a plan, lead with what to cut, then what would cause a cold-start implementer to drift:

- Phases that fail the justification test, and the merge target for each
- Sections that are boilerplate, pre-written code dumps, or micro-step edit scripts rather than task-specific decisions
- Scope that should be cut because it was never requested or approved, versus scope that must stay because it was explicitly requested or previously approved
- Unverified or guessed file paths, commands, or patterns, including new files not marked `(new)` and unconfirmed commands not marked `(unverified)`
- Cold-start gaps where an LLM would have to guess edge-case behavior, miss an affected caller, or violate repo standards
- Weak verification against checklist section 3: mock-only or tautological tests, no fail-before-fix proof, missing commands, or a missing runtime check silently omitted instead of `N/A` or `Manual check:`
- Ceremony on trivial changes: sub-bullets padded where `N/A` with a reason would do
- Missing overview, scope boundaries, `Execution rules`, or real dependencies
- Unsafe parallelization assumptions
- Whether the execution checklist is followable without inventing decisions
- For plans adding or altering an external contract or changing data: check implicit contracts, durable-state shape, data classification, and read-back evidence
- Readability problems the approver would trip on: jargon, run-on bullets or checkboxes, implementer detail ahead of the summary, or a missing or confusing diagram (see `references/PLAN_WRITING_GUIDE.md`)
- Open questions needing user/product judgment, and items safe to defer

Prefer short, task-specific bullets. Do not add sections the approver or a competent implementer would not need.

## Post-execution improvement feedback

When execution, review, debugging, or user feedback reveals a planning gap, add:

```md
## Plan quality improvement suggestions

- Classification: shared-skill candidate | repo-specific guidance | task-specific note only
- Checklist area: scope | implementation | verification | prerequisites | isolation | validation | phase split | parallelization | readability | post-execution learning
- Suggested addition: <concise checklist wording>
- Why it generalizes: <one sentence>
```

Only include suggestions that would have materially improved this plan. Do not invent process changes to fill the section.

## Updating the skill

Do not assume the skill repository is writable; it is often installed from a shared source.

If the user asks to improve the skill and the repo is writable, edit the matching reference, `references/PLAN_QUALITY_CHECKLIST.md` for what a plan covers or `references/PLAN_WRITING_GUIDE.md` for how it reads, and keep `SKILL.md` focused on workflow. Otherwise offer PR-ready wording, an issue draft, or repo-specific guidance instead.

Prefer shared-reference changes only for broadly reusable lessons. Keep repo-specific rules in that repo's docs and one-off notes in the plan. When adding to either reference, consider what to delete: growth is the main failure mode of this skill.

---
name: subagent-review-loop
description: "Run an iterative subagent code-review loop: launch one or more read-only reviewer subagents (optionally a panel with different models/thinking levels), triage their verdicts, fix blocking findings in the parent session, verify build/tests, push, and re-review until all reviewers return APPROVED. Use when the user asks for a review loop, reviewer-driven polish, \"review until approved\", a second-model review pass, or multi-reviewer/multi-model review on a branch or PR."
---

# Subagent Review Loop

Orchestrate a bounded fix/re-review cycle between the parent session (the only
writer) and a read-only reviewer subagent. The reviewer never edits files; the
parent never reviews its own work as a substitute for the reviewer.

## When to use

- The user asks for a subagent review loop, a second-model review, or "review
  until approved".
- A feature branch or PR needs independent review before merge.

Do not use it as a general code-quality gate when the user asked for a single
review; one reviewer pass is then enough.

## Protocol

### Phase 0 — Prepare (parent)

1. Confirm the work is committed on a review branch (not the default branch),
   with build and tests green: run the repo's test command yourself.
   Reviewer subagents usually have **no shell tool** and cannot run builds.
2. Open or identify the PR. GitHub rejects empty PRs: the branch needs at
   least one commit that differs from the base.
3. Read the repo's own standards first if present (`AGENTS.md`,
   `docs/principles.md`). Builtin reviewer agents inherit `AGENTS.md`
   automatically via project context; pass the principles path in the task if
   the repo keeps standards elsewhere.

### Phase 1 — Launch the reviewer (per round)

Use the `subagent` tool with a **builtin read-only agent** (e.g. `reviewer`)
and, if the user named a model, that exact provider/model id. **Default the
thinking level to medium**: always pass an explicit `:thinking` suffix, with
one exception — the user named neither model nor thinking and a builtin agent
whose spec's `thinking:` field (in the agent definition file, e.g.
`~/.pi/agent/npm/node_modules/pi-subagents/agents/reviewer.md`; note levels
vary per agent, `reviewer` is `high`, `researcher` is `medium`) already
equals the level the loop would request, so it may launch without a model
override. Otherwise the user's choice wins; absent a choice, use the
session's default model at `:medium` (e.g. `model:
"provider/model-id:medium"`).

Before launching, validate against the configured model list (first check
`~/.pi/agent/models.json`): the model id exists, the agent name is a valid
builtin, **and the model supports the requested thinking level** (check that
model's `thinkingLevelMap`; a `null` entry means unsupported). If the
requested level is unsupported, use the nearest supported level (typically
`:high`).

The task prompt must state:

- **Scope**: exact files/commit range and what changed. Note: `watchdog_diff`
  cannot inspect committed ranges; either supply a diff artifact or tell the
  reviewer to review the current committed state of the named files.
- **Round context**: which findings from prior rounds were fixed and how, plus
  the specific questions to verify (e.g. "does the guard break the retry
  path?").
- **Verdict contract** (require verbatim):
  - Findings classified `BLOCKING` (cite file:line + concrete failure scenario
    + why tests/docs don't already cover it) vs `NON-BLOCKING`.
  - No `BLOCKING` findings → `VERDICT: APPROVED`; otherwise
    `VERDICT: CHANGES_REQUESTED`.
  - Output must end with **exactly one** `VERDICT:` line.

Launches run detached/async; do not poll or `bg_wait` — the session is woken
on completion. Use a one-shot `status` check only if the user asks.

#### Multi-reviewer panel (optional)

When the user asks for multiple reviewers (different models or thinking
levels), launch them as **independent parallel async `subagent` calls in one
reply**, each with the same task template but its own `model` override (e.g.
`provider/a:high`, `provider/b:minimal`). Validate every model id **and its
thinking level** (per Phase 1) before launching. Keep the panel small (2–3); more
reviewers cost tokens without proportionally better signal.

Panel triage rules (in addition to Phase 2):

- **Deduplicate** findings across outputs by file:line/root cause before
  acting; one fix should close all duplicates.
- A deduplicated finding is **accepted as blocking if at least one reviewer
  flagged it BLOCKING and parent verification confirms it**; reviewer
  disagreements are noted, not auto-resolved by vote.
- The round passes only when **every** panel member's verdict is APPROVED or
  has had all of its blocking findings rejected in triage; one
  CHANGES_REQUESTED with a confirmed blocking finding keeps the loop going.
- Give each reviewer the identical scope and verdict contract so outputs are
  comparable.

### Phase 2 — Triage (parent)

- Read each reviewer's output file. **Do not trust the verdict label**: verify
  each blocking claim against the code before accepting it; reject findings
  that are speculative, out of scope, or already covered.
- Fix all accepted blocking findings. Cheap, high-value non-blocking items may
  be fixed in the same pass; list the rest as deferred notes.
- Every bug fix ships a regression test that fails without the fix (see the
  repo's principles if defined).

### Phase 3 — Verify and repeat (parent)

1. Run build + full test suite yourself; fix fallout.
2. Rebuild/relaunch the app or run the repo's smoke check if the change is
   user-visible.
3. Commit and push (updates the PR).
4. Launch the next round with the round-N fixes summarized as verification
   questions.

### Loop guardrails

- Default cap: **3 rounds**. At the cap with findings still open, stop and
  present the remaining findings to the user rather than looping forever.
- Each round's fixes should shrink the finding set; if a round introduces as
  many findings as it fixes, stop and reassess scope with the user.
- Ask the user before adopting new product/scope decisions the findings imply.
- After APPROVED, offer to merge the PR and clean up the branch; do not merge
  without being asked.

## Final report format

Summarize per round: verdict, findings fixed (with commits), findings deferred,
and final test/build evidence. End with the merge/cleanup offer.
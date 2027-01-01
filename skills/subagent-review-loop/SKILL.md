---
name: subagent-review-loop
description: "Run an iterative subagent code-review loop: launch one or more clean-context read-only reviewer subagents (optionally a panel with different models/thinking levels), triage their verdicts, fix blocking findings in the parent session, verify build/tests, push, and re-review until all reviewers return APPROVED. Use when the user asks for a review loop, reviewer-driven polish, \"review until approved\", a second-model review pass, or multi-reviewer/multi-model review on a branch or PR."
---

# Subagent Review Loop

Orchestrate a bounded fix/re-review cycle between the parent session (the only
writer) and clean-context read-only reviewer subagents. The reviewer never
edits files; the parent never reviews its own work as a substitute for the
reviewer.

This protocol is agent-agnostic: use whatever subagent/delegation mechanism
your harness provides (e.g. a `subagent`/task tool, workflow runner, or CLI
spawn). "Clean subagent" means a fresh child with no inherited conversation
history.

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
   Reviewer subagents may have **no shell tool** and cannot run builds; if
   they lack shell access, supply a diff artifact or tell them to review the
   committed state of the named files.
2. Open or identify the PR. Most forges reject empty PRs/MRs: the branch needs
   at least one commit that differs from the base.
3. Read the repo's own standards first if present (`AGENTS.md`,
   `docs/principles.md`). Reviewer subagents do not necessarily inherit project
   instructions automatically — pass the relevant standards paths in the task
   when the repo keeps them outside the agent's default context.

### Phase 1 — Launch the reviewer (per round)

Launch a **clean-context, read-only reviewer subagent** through your harness's
subagent/delegation mechanism. Use a reviewer role/toolset with no file-edit
tools when the harness provides one; otherwise state explicitly in the task
that the child is read-only and must not edit, commit, or push.

Model/effort selection: the user's choice wins when named. Absent a choice,
use the session's default model with medium reasoning/thinking effort when the
harness exposes effort levels. Validate model ids (and effort levels, if the
harness supports them) against the harness's configured models before
launching; if a requested effort is unsupported, use the nearest supported
level. Note that named agent roles can carry their own default effort — do not
override unnecessarily if it already matches the loop's intent.

The task prompt must state:

- **Direct inspection**: the reviewer must inspect the repository, relevant
  standards, and the current diff directly from files, or from commands when
  the reviewer has a shell tool (or a supplied diff artifact otherwise) — not
  rely on the parent's conversation history or claims. It must not edit files.
- **Scope**: exact files/commit range and what changed. If the reviewer cannot
  inspect a committed range in your harness, either supply a diff artifact or
  tell the reviewer to review the current committed state of the named files.
- **Round context**: which findings from prior rounds were fixed and how, plus
  the specific questions to verify (e.g. "does the guard break the retry
  path?").
- **Verdict contract** (require verbatim):
  - Findings classified `BLOCKING` (cite file:line + concrete failure scenario
    + why tests/docs don't already cover it) vs `NON-BLOCKING`.
  - No `BLOCKING` findings → `VERDICT: APPROVED`; otherwise
    `VERDICT: CHANGES_REQUESTED`.
  - Output must end with **exactly one** `VERDICT:` line.

Launch reviews in the background / detached when the harness supports it and
rely on the completion notification; do not poll. Use a one-shot status check
only if the user asks.

#### Multi-reviewer panel (optional)

When the user asks for multiple reviewers (different models or thinking
levels), launch them as **independent parallel clean-context reviewer
subagents** in one step/reply, each with the same task template and verdict
contract. If the harness supports per-launch model/effort overrides, give each
its own; otherwise diversify by review angle. Validate every model id (and
effort level, per Phase 1) before launching. Keep the panel small (2–3); more
reviewers cost tokens without proportionally better signal.

Panel triage rules (in addition to Phase 2):

- **Deduplicate** findings across outputs by file:line/root cause before
  acting; one fix should close all duplicates.
- A deduplicated finding is **accepted as blocking if at least one reviewer
  flagged it BLOCKING and parent verification confirms it**; reviewer
  disagreements are noted, not auto-resolved by vote.
- The round passes only when **every** panel member has no confirmed blocking
  findings (APPROVED, or CHANGES_REQUESTED with only NON-BLOCKING findings
  after triage); one CHANGES_REQUESTED with a confirmed blocking finding keeps
  the loop going.
- Give each reviewer the identical scope and verdict contract so outputs are
  comparable.

### Phase 2 — Triage (parent)

- Read each reviewer's output. **Do not trust the verdict label**: verify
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
3. Commit and push to the review branch (never the default branch; updates
   the PR).
4. Launch the next round with the round-N fixes summarized as verification
   questions.

## Harness automation

A repository may include an automated workflow script that implements this
protocol (for example, a harness workflow that fans out the reviewers and
applies fixes via a writer subagent). Look for one in the repo's
workflow/automation directory (e.g. `workflows/` or `scripts/`), or ask the
user. If such a script exists and your harness supports it, you may delegate
the loop to it; this skill remains the protocol source of truth, and the
parent session keeps final triage, commit, push, and merge authority.

## Loop guardrails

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

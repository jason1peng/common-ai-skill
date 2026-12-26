# Plan Writing Guide

`PLAN_QUALITY_CHECKLIST.md` decides what a plan covers. This guide decides how it reads, and it applies to every plan. The goal is a plan that is quick to read, not one free of technical words. Plain writing should make a plan shorter, not longer.

## Write for two readers

- **The approver** is an engineer who knows the product and the goal, but not this code. They read the top of the plan (`Overview`, diagram, and `Change`) to decide whether to go ahead.
- **The implementer** — often an LLM in a **fresh session** with no memory of the planning conversation — reads `Implementation` and `Verification` to make the right change and prove it works without guessing.

Keep `Overview`, the diagram, and `Change` free of low-level clutter so the approver can scan them in seconds. Put exact file paths, symbol names, settled design decisions, and commands in `Implementation` and `Verification` (or inside each phase's `Implementation` and `Verification` bullets in a multi-phase plan).

### Guide the implementer with decisions, not pre-written code

- **Do not omit findings as "obvious".** Context you just discovered while exploring the repo — target files, an existing helper or test to mirror, callers that rely on an error type, or a non-obvious repo rule — is invisible to a cold-start LLM session unless you write it down.
- **Pin behavioral choices and boundaries.** State concrete rules for edge cases and failure modes (for example, which status codes retry and which fail immediately) so the implementer never invents product behavior.
- **Do not paste pre-written implementation code or micro-step scripts.** Uncompiled multi-line code blocks, line numbers, and mechanical edit lists ("1. Open X, 2. Import Y, 3. Paste Z") go stale and anchor LLMs on broken snippets instead of the live file. Small type, CLI, or payload shapes are fine when defining a contract, and so is a suggested helper signature marked "for example". Locate an edit by section, function, or a short quote of nearby text.
- **Mark what you did not check.** Label files to create `(new)` and commands not confirmed to work in this repo `(unverified)`, so the implementer knows what to double-check.
- **Say in the plan what binds and what bends.** The implementer may not have this skill loaded, so every plan carries the `Execution rules` block: `Scope`, `Not changing`, and `Decisions` bind; `Targets`, helper names, and commands yield to live code, with each deviation reported.

## Use plain words

- Start with what a user or operator will notice, then explain how it works.
- Put one idea in each bullet. Keep sentences short: about 25 words at most. A list of test cases or decisions goes in a short nested list, not one long bullet.
- Common engineering terms are fine: API, retry, timeout, cache, HTTP 429, idempotent, migration. Explain project-specific names and uncommon acronyms in a few words the first time.
- Describe a concrete case instead of a category: "if the export command crashes after writing its file", not "on post-export rendering failure".
- Avoid slash chains such as `auth/permission/usage` and long comma lists. Name the few items at real risk, or group the rest in plain words.
- For what must not change, start with the user's view when there is one ("links, logins, and error messages work as today"), then name the specific items at risk.
- When an abstract process term hides the actual change, name the concrete thing instead. Common cases:

| Instead of | Write |
| --- | --- |
| gate, completion gate | a check that must pass before … |
| evidence, observable verification | how we will know it works: what to run or look at |
| contract | what other code or people rely on, named: the API fields, the file format |
| owner of a behavior | the one place in the code that handles it |
| consumer, consumer path | who uses it and how: the page, the caller, the command |
| artifact, handoff | the file or result the next step uses |
| boundary, surface | the files, pages, or APIs affected |
| durable, read-back | saved; read the saved data back |
| bounded | the actual limit: at most N tries, or N seconds |

## Add a diagram

Include one small Mermaid diagram in the Overview, right after its sentences. GitHub and GitLab render Mermaid, and the source still reads well as plain text. Skip the diagram only for a trivial change, such as a one-line fix or a wording change, where a picture would repeat the Overview. Skip it silently; no note is needed.

Pick the diagram that fits the change:

| If the plan… | Draw | Mermaid type |
| --- | --- | --- |
| adds steps or branches to a process, such as a retry, a fallback, or an error path | the flow, highlighting new steps where helpful | `flowchart` |
| changes how parts call each other | the calls, in order | `sequenceDiagram` |
| moves code or responsibility between parts | before and after, side by side | `flowchart` with two `subgraph` blocks |
| changes the states something moves through | the states and the moves between them | `stateDiagram-v2` |
| has phases that run in parallel | the phase order: what runs together and where it joins | `flowchart` |

Keep it easy to read:

- Show only the few steps or parts needed to explain the change, about 10 at most, not the whole system.
- Use short, plain labels such as "Fetch orders", not function signatures. Use a code name only when the reader will search for it.
- Mark new or changed steps where that helps, and explain the marking in a one-line caption.
- One diagram is usual. Use two at most, for example the change plus the phase order.
- The diagram illustrates the text. Everything it shows must also be in the text, and it must not add scope.
- Keep the syntax simple so it renders: quote labels that contain punctuation, as in `A["Retry (max 3)"]`; indent each line; never name a box `end`; avoid HTML. Preview the diagram when a renderer is available.

## Example

Dense, hard to follow:

> Make partner ingestion resilient to transient upstream failures via bounded retries in the fetch owner, preserving truthful job status on exhaustion.
>
> - [ ] Implement bounded fetch retry in the ingestion owner, prove exhaustion semantics and status truthfulness, and pass regression gates.

Plain, with a diagram:

````md
## Overview

The nightly order import fails whenever the partner API has a brief hiccup, so orders show up a day late. For a timeout or a temporary server error (502, 503, or 504), this change makes at most 3 attempts in total, waiting a few seconds between them. If every attempt fails, the import is marked failed with the reason, as it is today.

```mermaid
flowchart LR
    start([Nightly import]) --> fetch[Fetch orders from partner]
    fetch -->|ok| save[Save orders]
    fetch -->|"timeout or 502/503/504"| tries{"3 attempts made?"}
    tries -->|no| wait[Wait a few seconds] --> fetch
    tries -->|yes| failed[Mark import failed with reason]
    classDef changed fill:#fff4cc,stroke:#d97706,color:#111
    class tries,wait changed
```

_Highlighted: the new retry steps._

## Change
- Scope: for a timeout or a 502, 503, or 504 error, make at most 3 attempts in total, waiting a few seconds between them.
- Not changing: which orders are saved, the import schedule, and how a failed import is reported.
- Out of scope: retrying other partner endpoints or changing how job failures are alerted.
- Done when: a partner that fails twice recovers and saves every order, while a partner that always fails marks the import failed after 3 attempts.

## Implementation
- Targets: add retry handling in `src/partners/PartnerClient.ts` (`fetchOrders`), mirroring the backoff helper in `src/common/retry.ts`.
- Decisions: retry only network timeouts and HTTP 502/503/504, at most 3 attempts in total, waiting 2s then 4s. Fail immediately on any other status, including 500 and 4xx, and on malformed payloads, so bad requests and bad credentials are not retried.
- Guardrails: preserve `PartnerClient.fetchOrders` return type and thrown `PartnerFetchError` so `src/jobs/nightlyOrderImport.ts` records failure reasons unchanged; reuse the existing per-attempt request timeout.

## Verification
- Tests: in `src/partners/__tests__/PartnerClient.test.ts` and `src/jobs/__tests__/nightlyOrderImport.int.test.ts` (calling `runNightlyOrderImport()` against a local stub HTTP server rather than mocking `PartnerClient`):
  - Two 503s followed by 200 saves every order.
  - Three 503s marks the import failed after exactly 3 attempts.
  - A 401 or a 500 fails on attempt 1 without retry.
- Commands: `pnpm test -- PartnerClient nightlyOrderImport && pnpm typecheck && pnpm lint`
- Runtime check: the tests skip the job's command-line wiring, so start `pnpm stub:partner --fail-times 2` (unverified), then run `PARTNER_API_URL=http://localhost:4010 pnpm job:run nightly-order-import` (unverified); expect two retry log lines, saved orders, and exit code 0.

## Execution rules
- If live code differs from `Targets`, helper names, or commands, follow the code and list each difference in your final report.
- If a `Scope`, `Not changing`, or `Decisions` item cannot hold, stop and ask before changing behavior.
- Report a check as passed only if you ran it; hand `Manual check:` items to a human.

## Execution checklist
- [ ] The import makes up to 3 attempts on partner timeouts and 502/503/504 errors, and all `Verification` checks pass.
````

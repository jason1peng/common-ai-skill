# Common AI Skills

Shared source-of-truth repository for reusable AI agent skills (loaded in pi via `Local pi Setup` below).

## Skills

- `skills/repo-documentation-harness/` - reusable documentation harness skill for creating `docs/index.md`, `docs/principles.md`, and root AI instruction links.
- `skills/plan-quality/` - plan creation/review guidance balancing human readability (plain-language overview and Mermaid diagram) with cold-start LLM execution (grounded `Implementation` decisions, surface-matched `Verification` tests/commands/runtime checks, scope and phase discipline, and an execution checklist).
- `skills/worktree-branch-cleanup/` - read-only audit of git worktrees and local branches producing a DELETE / KEEP / REVIEW report with evidence and suggested cleanup commands.
- `skills/meeting-transcript-to-slack/` - transcript-first meeting summaries with a user review/approval gate before Slack posting.
- `skills/share-doc/` - share generated docs (HTML, Markdown, PDF, images) so the user can open them locally or remotely: private-first channel choice (Tailscale, LAN, existing PR/repo, public only with approval), single-file serving, link verification, and cleanup.
- `skills/subagent-review-loop/` - agent-agnostic iterative reviewer-subagent fix/re-review loop with optional multi-model reviewer panels, verdict triage, parent-side verification, and round guardrails.

## Local pi Setup

Pi can load this shared skill library from settings. Point Pi at the repo's `skills/` directory, not the repo root, so non-skill docs such as `README.md` are not parsed as skills:

```json
{
  "skills": ["~/ai/common-ai-skill/skills"]
}
```

With this setup, every skill directory under `skills/` that contains `SKILL.md` is discovered automatically. Do not create per-skill copies; `~/ai/common-ai-skill` remains the single source of truth.

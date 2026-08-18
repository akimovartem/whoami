# Plan: agent factory bootstrap (blog project)

## Purpose

Stand up a small blog site (Astro + TypeScript) built and maintained by an
autonomous Claude Code agent loop, using spec-driven development, a Trello
board for task intake, and a quality harness enforced through GitHub Actions.
This plan is the "how" — implementation order and concrete deliverables.
The "what" for each feature lives in `specs/<feature>/spec.md`, written later,
per feature, by the spec agent.

This is a bootstrap plan, run once by a human (or Claude Code under human
supervision) to build the factory itself. Once complete, the factory runs
itself against new specs.

Do not implement all phases in one pass. Each phase ends in a merged PR you
can inspect before moving to the next. If a phase turns out to need a design
decision not covered here, stop and ask rather than guessing.

---

## Phase 0 — repo skeleton

Goal: an empty but valid Astro site that builds and deploys.

- `npm create astro@latest` — TypeScript strict template, no starter content
- Confirm `astro build` produces `dist/` with no errors
- Add `.gitignore` (`node_modules`, `dist`, `.env`)
- Push to a new public GitHub repo
- Connect to GitHub Pages (Settings → Pages → GitHub Actions source) —
  don't write the deploy workflow yet, just confirm the repo is eligible

**Acceptance:** `astro build` succeeds locally; repo exists on GitHub with
a single commit.

## Phase 1 — harness (build this before any content or agents)

Goal: every mechanical quality gate wired into `.github/workflows/ci.yml`,
running against the empty skeleton, all green.

Order matters — add and verify one gate at a time, don't write the whole
workflow file in one shot:

1. Install and configure Biome (lint + format) — `biome.json`, `npm run lint`
2. `astro check` for template type-checking — `npm run typecheck`
3. Vitest, empty test file, `npm run test` — confirms the runner works
   before there's anything real to test
4. Playwright, installed with `npx playwright install --with-deps chromium`,
   one smoke test asserting the homepage returns 200 and has an `<h1>`
5. lychee for internal link checking, run against the built `dist/`
6. `@axe-core/playwright` wired into the Playwright config, zero violations
   allowed on any tested page
7. Lighthouse CI (`@lhci/cli`) with a budgets file — start with generous
   thresholds (performance ≥ 80, accessibility ≥ 95, SEO ≥ 90) and tighten
   later once real content exists
8. Combine all of the above into `ci.yml` as separate jobs (not one script)
   so failures are individually attributable in the PR checks list
9. Add branch protection on `main`: all jobs above required, no direct pushes

**Acceptance:** opening a throwaway PR that adds a broken link, a lint error,
and a missing alt tag produces three distinct red checks, not one opaque
failure.

## Phase 2 — spec-driven scaffolding

Goal: the repo enforces spec-before-code structurally, not just by
convention.

- `specs/TEMPLATE/spec.md` — sections: Goal, Non-goals, Acceptance criteria
  (numbered AC-01, AC-02...), Open questions (must be empty before
  implementation starts)
- `specs/TEMPLATE/tasks.md` — numbered checklist, one entry per
  implementation PR
- `.claude/commands/specify.md` — prompt: read an idea/card, produce a
  draft `spec.md` from the template, do not write code, leave Open
  questions filled in if anything is ambiguous
- `.claude/commands/tasks.md` — prompt: read an approved `spec.md`, split
  into merge-sized tasks in `tasks.md`
- `.claude/commands/implement.md` — prompt: read spec + one task, implement
  only that task, write tests tagged with the AC-xx IDs they cover, open
  a PR referencing the spec path
- `CODEOWNERS` — `specs/** @<your-username>`, requires human approval on
  any spec change
- `scripts/check_traceability.py` (or `.ts`) — parses `spec.md` for `AC-\d+`
  IDs, parses the test suite for matching tags/comments, exits non-zero if
  any ID is uncovered, or if a PR touches `src/` without referencing a
  merged `specs/*/spec.md` in its description
- Add traceability check as a required job in `ci.yml`

**Acceptance:** a hand-written dummy spec with 3 acceptance criteria and only
2 covered tests fails the traceability check; adding the third test passes it.

## Phase 3 — CLAUDE.md

Goal: the operating rules the agent reads on every run, not
implementation instructions — those live in specs.

Must state explicitly:

- Never write to `src/` or `tests/` without an approved spec under `specs/`
- Never edit `specs/**` except when the task is explicitly "revise spec X"
- Every acceptance criterion needs at least one test carrying its ID
- If an open question exists, stop and report it — do not guess
- Stay inside the current task's file scope; do not refactor unrelated code
- Non-goals in the spec are binding, not suggestions
- Stack reference: Astro, TypeScript strict, content collections with Zod
  schemas, Biome, Vitest, Playwright

**Acceptance:** a human reading CLAUDE.md cold can predict what the agent
will refuse to do without checking the code.

## Phase 4 — Trello board and dispatcher

Goal: a card can trigger the loop without a human clicking anything on
GitHub.

- Trello board, lists: Needs spec, Spec review, Ready for agent,
  In progress, Done, Blocked
- Trello API key + token stored as GitHub Actions secrets
- `.github/workflows/dispatch-spec.yml` — scheduled (every 15 min), lists
  Needs spec cards, claims the first one (move to Spec review + comment
  run URL), runs `claude -p` with `/specify`, opens a spec-only PR
- `.github/workflows/dispatch-implement.yml` — same pattern against
  Ready for agent, runs `/implement` against one task, opens an
  implementation PR, moves card to In progress
- On PR merge (via `on: pull_request: types: [closed]` + merged check):
  move the corresponding card to Done
- On repeated CI failure for the same card (track via a retry counter in
  a PR label or comment), move card to Blocked and stop retrying —
  do not loop indefinitely
- Concurrency: `concurrency: group: agent-factory` on both dispatch
  workflows so only one agent run is active at a time

**Acceptance:** creating a Trello card in Needs spec results in an open spec
PR within one scheduled run, with no manual GitHub action taken.

## Phase 5 — auto-merge

Goal: implementation PRs that pass every required check merge without
a human clicking merge; spec PRs never do.

- `.github/workflows/automerge.yml` — triggers on check-suite completion,
  merges only if: all required checks green, PR is not touching `specs/**`,
  PR body contains a reference to a merged spec path
- Confirm branch protection still blocks merge if any single check is red
  or pending

**Acceptance:** a passing implementation PR merges unattended; a passing PR
that touches `specs/**` does not.

## Phase 6 — first real feature, run by hand

Goal: validate phases 1–5 against real content before trusting the
scheduled loop.

- Manually create one Trello card: "Add post listing page at /blog"
- Manually trigger `/specify` locally, review the resulting spec yourself,
  merge the spec PR
- Manually trigger `/tasks`, then `/implement` on the first task
- Watch the PR go through CI, note which gate fires first on a real diff
- Fix any harness false positives found here before enabling the scheduled
  dispatcher

**Acceptance:** one full spec → tasks → implementation → merge cycle completed
with no manual code edits, only spec approval.

## Phase 7 — enable the scheduled loop, then test the factory itself

Goal: the dispatcher workflows run unattended; verify the factory's own
failure modes before relying on it.

- Enable the schedule triggers on both dispatch workflows
- Add a recurring factory-smoke Trello card (e.g. weekly, via a separate
  scheduled workflow) with a trivial, known-answerable task — confirms the
  loop still lands changes unattended
- Add one deliberately impossible card (e.g. acceptance criteria that
  contradict each other) — confirms the agent escalates to Blocked
  instead of merging something wrong
- Add one card requiring a `specs/**` edit — confirms CODEOWNERS blocks
  auto-merge and routes to human review
- Log per-run metrics back to the Trello card comment: run duration, retry
  count, checks failed — this is your visibility into factory health over
  time

**Acceptance:** all three test cards behave as designed (merged, blocked,
routed to human) with no manual intervention beyond the human-approval
steps that are supposed to require it.

---

## Explicit non-goals for this bootstrap

- Multiple concurrent agents — concurrency is capped at 1 until Phase 7 is
  stable for at least 20 real tasks
- Visual regression testing — skipped, flake risk outweighs value at this
  scale
- Custom domain / Cloudflare migration — GitHub Pages is sufficient for
  this project's size; revisit only if private-repo or preview-per-branch
  needs arise
- Content authoring UI — posts are markdown files in the repo, edited by
  the agent or by hand

## Open questions to resolve before Phase 4

- Trello API auth: personal token (simplest, tied to your account) vs.
  a dedicated service account — pick one before wiring secrets
- Retry ceiling: how many failed CI runs on one card before it moves to
  Blocked — suggest 3
- Who gets notified when a card reaches Blocked — Trello notification
  is probably sufficient at this scale, no need for Slack/email yet

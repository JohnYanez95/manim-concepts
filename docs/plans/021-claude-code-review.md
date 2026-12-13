# Plan 021: review by Claude Code — CodeRabbit leaves the loop

Branch: `chore/claude-code-review`, cut from fetched `main` (fdf2672,
the plan-019 merge). Started: 2026-12-12. PR #22 (plan 020) was still
open that day; the two share only the root `README.md`, in separate
hunks.

The maintainer's word (2026-12-12): CodeRabbit has been removed from
the loop; replace it with a Claude Code review. No scene, README table
or wiki edge is touched; this is a process change, so phases 1–3 of the
series table collapse, as in plan 018.

**Pre-phase commit** (328af65, approved the same day): the
`pedagogy-researcher` brief asks for the opening question, marks each
visual device as a change or an arrangement, and states what the series
adds. It rides here, not in a PR of its own.

## What the repo does today (read, 2026-12-12)

CodeRabbit is named in `CLAUDE.md` (phase rows 4–5, the workflow
paragraph, the whole "Review budget" section), `README.md` (the
diagram's alt text, "Working on a scene" steps 3–5), `.coderabbit.yaml`,
ADR 009 and its index row, `docs/workflow.mmd` and its PNG, and one
docstring in `tests/test_topic_contract.py`. Plans 001–020 and
`docs/wiki/log.md` name it as history; they stand unedited.

Two passes share one engine: the local CLI before the PR, the GitHub
app on it. ADR 009 made them a budget because the app's allowance is a
rolling per-developer window shared across the maintainer's repos.

`.coderabbit.yaml` is also the only home of some review guidance. Most
of its path instructions restate `CLAUDE.md`; these do not appear
there:

- a constructor in `utils/mobjects.py` returns mobjects and never
  animates or plays;
- `utils/` behaviour must not depend on the working directory (renders
  are pinned through `media_root()`);
- a test must not render real video (the render path is mocked);
- the review posture toward the repo's records: ADRs are settled and
  are read before anything is raised; plans are point-in-time history;
  the wiki is reviewed only for a cited edge that does not exist, and
  its log not at all; `media/` is never reviewed, `uv.lock` is;
- the reference-tick protocol's review half (ADR 006): an unticked box
  is never a finding; a tick whose commit states the maintainer
  verified it is legitimate; a new entry arriving already ticked with
  no such statement is a finding;
- style is ruff's and markdownlint's, never the reviewer's.

## What Claude Code review offers (docs read 2026-12-12, v2.1.346)

Sources: code.claude.com/docs/en — `code-review-local`,
`code-review-customize`, `code-review`, `code-review-setup`,
`github-actions`, `ultrareview`. Read through a docs agent; nothing
below has been run in this repo yet.

1. **`/code-review` is local and runs in the session.** Default target:
   the branch's commits ahead of its upstream plus uncommitted changes;
   with no upstream it compares against `main`. It also takes a PR
   number, a branch or a range. Effort `low` reports only the most
   confident findings; `medium` to `max` widen coverage. `--comment`
   posts findings as inline PR comments; `--fix` applies them. It draws
   on plan usage — no per-review allowance, no rate-limit window.
2. **It is steered by `CLAUDE.md` and a root `REVIEW.md`.** `REVIEW.md`
   is read **from the default branch, never from the change under
   review** — so the file steers nothing until it is merged. `@file`
   lines in it include other *root-level* files only: `docs/adr/*.md`
   cannot be included that way.
3. **A managed review on the PR is not available here.** The managed
   Code Review product is Team and Enterprise only; the maintainer's
   plan is Max. The `claude-code-action` GitHub Action can run on a
   subscription token, but needs a workflow file, a repository secret
   and the Claude GitHub App installed — the repo has no `.github/`
   today.
4. **`/code-review ultra` is the maintainer's to start**, never the
   loop's: a cloud multi-agent review, three free runs and then billed
   per review.

## Decisions

Adopt:

- **A1. The local pass is `/code-review`**, in ADR 009's position:
  once, last in phase 4, on the committed branch against `main`, after
  the `connection-auditor`'s findings are applied and the self-check is
  done. Rerun only when code changed after it.
- **A2. A second pass on the PR, run from the session** (open call
  1): when the PR is open, one
  `/code-review high --include-nits <PR#> --comment`, so the findings
  land on the PR as its record. It replaces the bot's
  automatic review. The case for keeping a second pass is measured: on
  PR #22 the PR-side review found seven valid findings after a clean
  local pass by the same engine, one of them a picture contradicting
  its equation. Fixes are batched into one push; one further pass only
  if a finding required a change; a third is the maintainer's call.
  The 1080p render still waits until the round is closed.
- **A3. Effort level `high`** for both passes (open call 2). `max`
  and `ultra` are the maintainer's to ask for.
- **A4. `REVIEW.md` at the root** takes over the guidance listed above
  that lives nowhere else. Where it repeats a `CLAUDE.md` rule it is for
  the review-side half — what is and is not a finding. It tells the
  reviewer to read `docs/adr/README.md` before raising anything — an
  instruction, not a documented include, so phase 3 records whether it
  was honoured.
- **A5. The same-spot stop rule stands** unchanged, as do "a finding is
  fixed, or declined with a reason as an ADR" and the phase-4 sequence.
- **A6. `.coderabbit.yaml` is deleted** and ADR 011 records the change;
  ADR 009 is edited to say it is reversed, not removed (the ADR
  README's own rule).

Drop, with the reason gone:

- **The review budget.** The rolling allowance, the pause, the
  rate-limit window and `@coderabbitai review` were CodeRabbit's. What
  is left of "budget" is plain economy: one pass per stage, rerun on a
  changed diff only.

Decline:

- **D1. A GitHub Action reviewing every PR.** It would add a workflow,
  a secret and an app install to a repo with no CI, to automate a step
  the session already performs at the PR. Revisit if PRs start being
  opened outside a session.
- **D2. Subdirectory `REVIEW.md` files.** Path-specific rules are
  documented for protected branches; one root file with headed
  sections is enough for the handful of paths that need a note.

## For the maintainer, outside the repo

- **Uninstall the CodeRabbit GitHub app from this repository.** With
  `.coderabbit.yaml` deleted the app runs on its defaults. Asked for
  before the PR opened; the PR opened with the app still installed —
  it posted one comment and a skipped check run on PR #23, and no
  review. It must be gone before the merge: on defaults there is no
  pause, no path instruction and no ADR in front of it.
- **Run `git remote set-head origin --auto` once in this clone**, in
  your own terminal with no Claude command running. Until
  `refs/remotes/origin/HEAD` exists, every review here skips `REVIEW.md`
  (phase 3's first finding).
- The `coderabbit` plugin stays enabled in the user settings unless
  another repo has also dropped it — not this plan's call.

## Phases

| Phase | Work | Commit gate |
| --- | --- | --- |
| 0 | Branch; the reading above pinned | **John approves A1–A6 / D1–D2 and the two open calls** |
| 1 | `REVIEW.md`; `.coderabbit.yaml` deleted; ADR 011, ADR 009's status line, the index rows; `CLAUDE.md` (phase rows 4–5, the workflow paragraph, "Review budget" → "Review loop"); README steps 3–5 and the diagram's alt text; the test docstring | `make check`; every unique instruction in the deleted config found in `REVIEW.md` or `CLAUDE.md` by a scripted read, the check itself checked against a copy with one line removed |
| 2 | `docs/workflow.mmd` — phase 4's last step and phase 5 redrawn for A1–A2; `docs/workflow.png` re-rendered | Diagram renders; PNG opened and read against the `CLAUDE.md` text — every arrow cites a rule that exists |
| 3 | One `/code-review high` pass on this branch (the new loop, used on itself); no auditor — no topic or wiki edge is touched | Review clean; recorded here that `REVIEW.md` could not steer this run (it is not on `main` yet) |
| 4 | PR; one `/code-review high --include-nits <PR#> --comment` pass; batched fixes in one push; one further pass only if a finding required a change | Round closed; passes spent recorded here |

After the merge: the first run that `REVIEW.md` can steer is the next
series' phase 4. Its plan records whether the reviewer honoured the
ADR instruction; if it re-raises a declined finding, A4 is revisited.

## Open calls

Both settled by the maintainer, 2026-12-12, as recommended:

1. **A second pass on the PR (A2):** kept. The alternatives were the
   local pass alone, or a GitHub Action on every PR (D1).
2. **Effort level (A3):** `high`.

## Checklist

- [x] Phase 0: the maintainer asked for the change and settled both
  open calls as recommended, 2026-12-12
- [x] Phase 1: `REVIEW.md` written; `.coderabbit.yaml` deleted; ADR 011
  recorded, ADR 009 marked reversed, both index rows; `CLAUDE.md`'s phase
  rows 4–5, workflow paragraph and "Review loop" section (the local pass
  names its range, `main...HEAD` — the default target is "ahead of
  upstream", empty once a branch is pushed); README steps 3–5, the
  workflow sentence and the alt text; the test docstring. Scripted read:
  24 of 24 instructions unique to the old config found in `REVIEW.md` or
  `CLAUDE.md` — and the check checked: a copy of `REVIEW.md` without the
  "renders real video" line fails it, 23 of 24. `make check` green (299)
- [x] Phase 2: `docs/workflow.mmd` — the two CodeRabbit participants
  become one `/code-review`; phase 4's last arrow names `main...HEAD`
  and its reply names `CLAUDE.md` and `REVIEW.md`; phase 5 is pass 1 on
  the PR, then the optional batched push and pass 2. PNG re-rendered at
  `-s 2` (1568 × 1938) and read against `CLAUDE.md`: 27 numbered arrows,
  no CodeRabbit, bot or pause left, each phase-4 and phase-5 arrow
  matching a sentence of "Review loop"
- [x] Phase 3: one `/code-review high main...HEAD` pass, three findings,
  all fixed. (1) **The pass ran without `REVIEW.md`** — not because the
  file is off `main`, as this plan predicted, but because the clone has
  no `refs/remotes/origin/HEAD` (confirmed: `git symbolic-ref` fails);
  the fix is the maintainer's one command above, and `CLAUDE.md` now
  makes that notice a failed gate. (2) `REVIEW.md` flagged every
  pre-ticked new reference, dropping the old config's "with no
  verification statement" — the unconditional form ADR 006 declined;
  the scripted read had passed it, because it matched the phrase and
  not the condition. (3) Below `max` the skill omits nits, and a broken
  `CLAUDE.md` rule may be graded as one: both commands now carry
  `--include-nits` (the grading is the reviewer's report, not confirmed
  against the docs — ADR 011 says so). No rerun: the next pass is the
  PR's
- [x] Phase 4: PR #23 opened 2026-12-12. **Pass 1 of 2**
  (`/code-review high --include-nits 23 --comment`): eleven findings —
  one important, ten nits — all posted on the PR, all valid, all fixed
  in one push. The important one: phase 3's new gate named one cause
  for "REVIEW.md wasn't followed" and its own PR could never meet it;
  the notice has two causes (the unset `origin/HEAD`, fixed by the
  maintainer that day; and the file not yet on the default branch,
  true of this PR alone) and `CLAUDE.md` now names both. The rest:
  ADR 009's three declines carried into ADR 011 with reasons that hold
  without CodeRabbit; `--include-pre-existing` declined there on
  purpose; the brief's two promised uses bound by one sentence in
  `CLAUDE.md` Step 0; `REVIEW.md` no longer claims to restate nothing,
  and cites ADR 005 for pixel tests and ADR 011 for coverage; the
  range's stated reason corrected (phase 1's entry above gives the old
  one — the installed skill defaults to the whole branch against
  origin's default branch); this plan's PR command, path count and
  PR #22 sentence trued. Pass 1 also printed the notice, second cause
  — as predicted for this PR.
  **Pass 2 was started and the maintainer stopped it** (2026-12-12):
  the repo does not need a rigorous structure of code reviews. The
  pass-1 fixes therefore went unreviewed, and the loop itself was cut
  down in the same PR: one local pass before the PR and nothing more —
  A2 (the PR pass), the count and the same-spot stop rule withdrawn;
  `CLAUDE.md` "Review", README steps 4–5, the diagram and ADR 011's
  amendment say so. Decisions A2 and A5 above stand as written, as the
  record of what was first built

# ADR 011: Review is Claude Code's `/code-review` — CodeRabbit leaves the loop

Status: accepted (2026-12-12) — reverses
[ADR 009](009-coderabbit-reviews-are-a-budget.md). **Amended the same
day**: the pass on the PR and the same-spot stop rule are dropped — see
"Amendment" at the end, which wins wherever the text above it differs.

## Context

The maintainer removed CodeRabbit from the loop and asked for a Claude
Code review in its place (plan 021). ADR 009's rules were shaped by
CodeRabbit's allowance — a rolling per-developer window shared across
repos — and most of them lose their reason without it.

What the replacement offers, from the Claude Code docs as read on
2026-12-12 (v2.1.346): `/code-review` runs in the session against a
range or a PR number, at an effort level, and can post its findings as
PR comments. It reads `CLAUDE.md` and a root `REVIEW.md`, the latter
from the default branch only. It draws on plan usage, with no
per-review allowance. The managed review that runs on GitHub by itself
is a Team and Enterprise product; the maintainer's plan is Max.

One measurement carried over: on PR #22 the PR-side review found seven
valid findings after a clean local pass by the same engine — one of
them a picture contradicting its own equation. A second pass on the
diff the PR actually carries has paid for itself here.

## Decision

- **Both reviews are `/code-review` at effort `high`**, with
  `--include-nits`, run from the session. `max` and `ultra` are the
  maintainer's to ask for.
- **The local pass keeps ADR 009's position**: once, last in phase 4,
  on the committed branch against `main` (`main...HEAD`, named
  explicitly), after the `connection-auditor`'s findings are applied
  and the self-check is done. It reruns only when code changed after
  it.
- **The PR gets one pass with `--comment`** once it is open, so the
  findings are on the PR. Fixes are batched into one push; one further
  pass only if a finding required a change; a third is the
  maintainer's call. The 1080p render waits until the round is closed.
- **`REVIEW.md` replaces `.coderabbit.yaml`** as the home of review
  guidance that `CLAUDE.md` does not carry: the posture (lax on style,
  strict on structure and claims), the per-path notes, and how the
  repo's records — ADRs, plans, the wiki — are to be read.
- **The same-spot stop rule stands**, as does "a finding is fixed, or
  declined with a reason as an ADR".

Dropped with CodeRabbit: the pause, the rate-limit window, the
`@coderabbitai review` request, and the word "budget". What remains is
economy — one pass per stage, a rerun only on a changed diff.

Declined:

- **A GitHub Action reviewing every PR** (`claude-code-action`). It
  would add a workflow file, a repository secret and an app install to
  a repo that has no CI, to automate a step the session already
  performs when it opens the PR.
- **Subdirectory `REVIEW.md` files.** One root file with a section per
  path is enough for the handful of paths that need a note.
- **`--include-pre-existing`.** Below `max` the skill also leaves out
  bugs that predate the change. That is kept: a series PR answers for
  the diff it carries, and a bug in an untouched line belongs to an
  audit of that module, not to whichever PR happens to open the file.
  The maintainer can ask for the flag on any pass.

Still declined, carried from ADR 009 with reasons that hold without
CodeRabbit:

- **Draft-first PRs.** There is no automatic review for a draft to hold
  back — the PR pass runs when the session starts it — and no CI to
  wait on.
- **A separate recurring-findings checklist.** `CLAUDE.md` is that
  list, most of it mechanised. `REVIEW.md` is not a second one: it
  holds the reviewer's posture, not a history of past findings.
- **Squash merges and the builder / reviewer / critic split.** Not
  review questions; this repo's merge commits and phase gates stand.

Carried from `.coderabbit.yaml`, which had no ADR for it:

- **No coverage of the animation code is asked for.** Scene code is
  verified by the layout linter, the render and the eyes; a unit test
  of it would pin geometry that is meant to be tuned, and fail on a
  manim or font update with nothing wrong — ADR 005's reasoning, one
  step out.

## Consequences

A plan's phase-5 entry records the PR passes spent (one or two).

`REVIEW.md` cannot include `docs/adr/` — its `@` lines reach root-level
files only — so the declined record reaches the reviewer through an
instruction to read the ADR index first, not through a documented
include. If a review re-raises a declined finding, that instruction
has failed: fix the mechanism (an index of decisions at the root, for
one) before declining the finding again.

`REVIEW.md` is read from origin's default branch, so a change to it is
never tested by the PR that makes it; the next series' phase 4 is its
first run. The clone must also know which branch that is
(`refs/remotes/origin/HEAD`): without it the review skips `REVIEW.md` and
says so in one line. Plan 021's passes printed that line for both causes
in turn — the unset ref locally, then the unmerged file on the PR. A
review carrying it has not passed the gate, except on the PR that adds
the file.

Both commands carry `--include-nits`. Below `max` the skill omits nits
from its report, and by its own description a broken `CLAUDE.md` rule can
be graded as one — which would leave the colour and structure checks out
of a "clean" review. That grading was reported by the plan-021 pass and
not confirmed against the docs; the flag is the safe side of the doubt.

If PRs start being opened outside a session, the declined Action earns
a second look — edit this entry to say so.

## Amendment (2026-12-12): one pass, no structure around it

The loop above was built and used on its own PR (#23). The local pass
found three things and the PR pass eleven, all valid; the second PR
pass was started and the maintainer stopped it: the repo does not need
a rigorous structure of code reviews.

So the loop is **one `/code-review high --include-nits main...HEAD`
pass before the PR opens**, and nothing more. Dropped: the pass on the
PR with `--comment`, the "at most two" count and its record in the
plan, the same-spot stop rule (there is no second pass for it to
stop), and the rule that the 1080p render waits on a review round.
More review happens when the maintainer asks for it.

What stands: `REVIEW.md`, the phase-4 position of the pass, "a finding
is fixed, or declined with a reason as an ADR", and everything under
Declined.

The cost is known: on PR #22 and on PR #23 the PR-side pass found
valid things the local pass had not. If a shipped series carries an
error a second pass would plausibly have caught, edit this entry — the
second pass is the lever.

# REVIEW.md

How a code review of this repo spends its attention. [`CLAUDE.md`](CLAUDE.md)
holds the rules a change must follow and is read alongside this file. A
few of its rules reappear below, where a reviewer needs the other half —
what is, and is not, a finding; if the two ever differ, `CLAUDE.md` wins.
This file is read from origin's default branch, so an edit to it steers
reviews only once it has merged.

## Posture

Lax on style, strict on structure and on claims. Be terse, and cite the
`CLAUDE.md` section a finding rests on.

- **Style is settled by machines that run before the review.** Ruff decides
  formatting, line length, import order and naming; markdownlint decides
  prose layout. None of it is a finding. Never comment on prose style or on
  the record-keeping conventions in `docs/`.
- **What tooling cannot check is whether the repo still hangs together**:
  whether a number on screen is right, whether the picture agrees with the
  equation beside it, whether a README cell describes a beat the scene
  actually contains, whether a scene reuses the shared layer, whether a
  colour was used for its meaning. Spend the review there.
- A wall of nitpicks on a visualisation costs more than it catches. One
  finding that changes what a viewer learns outranks ten that do not.

## Settled decisions

Read [`docs/adr/README.md`](docs/adr/README.md) before raising anything. A
decision recorded in `docs/adr/` is settled — that includes review findings
that were considered and declined. Re-raising one needs new evidence, and
the finding says what the new evidence is.

## By path

### `*/*_manim.py` — concept modules

- Geometry magic numbers (coordinates, buffs, run_times) and the
  `from manim import *` star import are how these files are written. Not
  findings.
- A module whose scenes never reach "when is it useful" is a finding: it is
  the standing failure mode.
- A colour from `PALETTE` used for a semantic role, or a semantic colour
  used for an arbitrary category, is a finding even though it renders the
  same.

### `*/README.md` — topic READMEs

- A Scope that says only what *is* covered is a finding. The "deliberately
  not covered" half is what keeps a topic from becoming a junk drawer.
- A concepts-table row with a blank level is a gap in the teaching, not a
  formatting nit. "When is it useful" is the one that gets skipped.
- **Reference ticks are human-gated** (ADR 006). An unticked `- [ ]` is a
  to-do, never a finding: do not ask for one to be resolved, justified or
  removed. A tick in a commit whose message states the maintainer verified
  the sources is legitimate, and an AI co-author trailer on that commit is
  expected. A tick with no such statement is a finding, and so is a new
  reference that arrives already ticked with no such statement.

### `utils/**` — the shared layer

Held to a higher bar than concept modules: every topic inherits what lands
here.

- A constructor in `mobjects.py` returns mobjects. One that animates or
  plays is a finding — composition and timing belong to the scene.
- Behaviour that depends on the current working directory is a finding.
  Render output is pinned through `media_root()` so a module renders the
  same from anywhere.

### `tests/**`

- A test that renders real video is a finding. The render path is mocked on
  purpose; a real render makes the suite take minutes and depend on ffmpeg
  and LaTeX.
- Do not ask for pixel or frame-comparison tests of rendered output
  (ADR 005), or for coverage of the animation code itself (ADR 011).

### `docs/adr/**`

Records of decisions already made. Review an ADR only for a factual
contradiction inside it. Do not propose reversing, restyling or updating a
recorded decision.

### `docs/plans/**`

Point-in-time records, kept as history. Review only newly added material,
and only for factual errors. Do not ask for full research transcripts
(ADR 007), and do not flag an old checklist or phase table for drifting
from later process.

### `docs/wiki/**`

The connection graph, maintained by the `connection-auditor`. Review
`INDEX.md` only for a newly added edge whose citation plainly does not
exist. `log.md` is append-only history: never review it.

### `.claude/agents/**`

Operational prompts, not documentation. Review for a contradiction with
`CLAUDE.md` or an unsafe tool grant. Prose style inside the prompt body is
not a finding.

### `media/**` and `uv.lock`

`media/` is render output: never review it. `uv.lock` is generated, but a
lockfile diff is where a dependency change becomes visible, so it is worth
a look.

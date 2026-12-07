# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` `v0.13.5` on 2026-12-06 as a library, `Matrix`, on Ernest's 0.13.0, over tonyrog/matrix under `erl/matrix`, pinned at `49bf2ce`. Milestone 1 is done, the same day: the module, design §1 to §7 with a test for each section, the XOR example, the 3D demo and the pictures, all pushed. The step back changed the design in nine decisions with the user, and 0.1.0 is released, 2026-12-07: the tag `v0.1.0`, signed, and the archive with its checksum on GitHub. Milestone 3's first item is built on 0.13.0, and the rest waits for Ernest 0.14.0, with which the milestone is released.

## Milestone 3: Ernest 0.14.0

**Left.**

1. **A matrix's `Dim`s and kind read**: `dimensions(matrix)` and `kind(matrix)`, design §1, §4 and §7, with their tests, and the tests' three helpers of `+`, `-` and `*` made lambdas (*Dims and kind read from a matrix*).
2. **The floor raised**, once Ernest 0.14.0 is published: `package.conf` names it, design §4's sentence on an unannotated top-level `Dim` says it is refused (Ernest's 66), and the lines of 66 to 70 in `docs/language_feedback.md` go, the log citing each (*A Dim keeps its integer*, *The design read*).

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| 1 | The library `Matrix` over tonyrog/matrix, the XOR example, the 3D demo and the pictures | 2026-12-06 | the log, *Begun from the template* to *The pictures* |
| 2 | The first release, 0.1.0, after the step back and the release review | 2026-12-07 | the log, *Milestone 1 done* to *The release 0.1.0* |

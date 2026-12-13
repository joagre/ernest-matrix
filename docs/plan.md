# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` `v0.13.5` on 2026-12-06 as a library, `Matrix`, on Ernest's 0.13.0, over tonyrog/matrix under `erl/matrix`, pinned at `49bf2ce`. Milestone 1 is done, the same day: the module, design §1 to §7 with a test for each section, the XOR example, the 3D demo and the pictures, all pushed. The step back changed the design in nine decisions with the user, and 0.1.0 is released, 2026-12-07: the tag `v0.1.0`, signed, and the archive with its checksum on GitHub. Milestone 3's first two items, `dimensions` and `kind` and a dimension named by a value, are built on 0.13.0. Ernest 0.14.0 is released, 2026-12-13, and the library builds on it from `ernest-template` `v0.14.1` on, which raised `package.conf`'s floor to it. The rest of the milestone is this repository's issue #1, and the milestone is released with it.

## Milestone 3: Ernest 0.14.0

**Left**, in this order.

1. **The tree written with the three new forms**, as issue #1's first part says: each type the tree declares read for `derives equality`, for a type with no constructor and for an alias.
2. **The rest of issue #1**, with Ernest's comment on it, which with Ernest's `CHANGES.md` under 0.14.0 is the whole list. The lines of 66 to 70 in `docs/language_feedback.md` go with it, since 0.14.0 closed each, the log citing each (*A Dim keeps its integer*, *The design read*).
3. **The release 0.2.0** on Ernest 0.14.0, as `docs/release.md` says.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| 1 | The library `Matrix` over tonyrog/matrix, the XOR example, the 3D demo and the pictures | 2026-12-06 | the log, *Begun from the template* to *The pictures* |
| 2 | The first release, 0.1.0, after the step back and the release review | 2026-12-07 | the log, *Milestone 1 done* to *The release 0.1.0* |

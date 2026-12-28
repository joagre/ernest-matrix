# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` `v0.13.5` on 2026-12-06 as a library, `Matrix`, on Ernest's 0.13.0, over tonyrog/matrix under `erl/matrix`, pinned at `49bf2ce`. Milestone 1 is done, the same day: the module, design §1 to §7 with a test for each section, the XOR example, the 3D demo and the pictures, all pushed. The step back changed the design in nine decisions with the user, and 0.1.0 is released, 2026-12-07: the tag `v0.1.0`, signed, and the archive with its checksum on GitHub. Milestone 3's first two items, `dimensions` and `kind` and a dimension named by a value, are built on 0.13.0.

0.2.0 is released, 2026-12-13, on Ernest 0.14.0, and this repository's issue #1 is done and closed. Ernest 0.15.0 is released, 2026-12-20, and the library builds on it from `ernest-template` `v0.15.0` on, which raised `package.conf`'s floor to it; `v0.15.2` is taken, and the tree needed no change. 0.3.0, its release on 0.15.0, is released, 2026-12-20: the tag `v0.3.0`, signed, and the archive with its checksum on GitHub. Milestone 3 is done, and no milestone follows yet.

Ernest 0.16.0 is released, 2026-12-23, and the library builds on it from `ernest-template` `v0.16.0` on, which raised `package.conf`'s floor to it; `v0.16.2` is taken (the log, *Ernest 0.16.0*). 0.4.0, its release on 0.16.0, is released, 2026-12-23: the tag `v0.4.0`, signed, and the archive with its checksum on GitHub. `v0.16.9` is taken, 2026-12-27 (the log, *The template's 0.16.9*). Ernest 0.16.1, a patch, is released, 2026-12-25, and the library passes on it with its floor still 0.16.0 (the log, *Ernest 0.16.1*).

Ernest 0.17.0 and its patch 0.17.1 are released, 2026-12-27, and the library builds on both from `ernest-template` `v0.17.2` on, which raised `package.conf`'s floor to 0.17.0 (the log, *Ernest 0.17.0, and the template's 0.17.0 to 0.17.2*). 0.5.0 will be the first release on 0.17.0. The commit that takes the template is pushed only with it, since it names what the fix in it closes.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| 1 | The library `Matrix` over tonyrog/matrix, the XOR example, the 3D demo and the pictures | 2026-12-06 | the log, *Begun from the template* to *The pictures* |
| 2 | The first release, 0.1.0, after the step back and the release review | 2026-12-07 | the log, *Milestone 1 done* to *The release 0.1.0* |
| 3 | Ernest 0.14.0: `dimensions` and `kind`, a dimension named by a value, the tree in 0.14.0's forms, and the release 0.2.0 | 2026-12-13 | the log, *Dims and kind read from a matrix* to *The release 0.2.0* |

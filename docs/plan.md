# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` `v0.13.5` on 2026-12-06 as a library, `Matrix`, on Ernest's 0.13.0, over tonyrog/matrix under `erl/matrix`, pinned at `49bf2ce`. Milestone 1 is done, the same day: the module, design §1 to §7 with a test for each section, the XOR example, the 3D demo and the pictures, all pushed. The step back before the first release changed the design in nine decisions with the user and is built, 2026-12-07. Next is the release, whose timing is the user's (Milestone 2); Milestone 3 waits for Ernest 0.14.0.

## Milestone 2: the first release

**Left.**

1. **The release 0.1.0 published**: the signed tag `v0.1.0` pushed, and the archive and its checksum published beside it on GitHub, on the user's word (`docs/release.md`, step 7).

**Decided.**

- 0.1.0 is released now, on Ernest 0.13.0, and Milestone 3 follows Ernest 0.14.0. 2026-12-07 (*The release 0.1.0*).
- A `Matrix` is abstract and holds tonyrog/matrix's matrix and its kind: `toList(matrix)` takes no kind, and `==` on a matrix is a type error. 2026-12-06 (*The step back*).
- No line asks Ernest for type aliases (principle 2); the matrix product as `*` was asked of Ernest as its 70, not taken, and the verdict is agreed. 2026-12-07 (*The step back*).
- `*` on two matrices is `Matrix.*`, the product element by element, in place of `multiplyElementwise`; the matrix product stays `multiply`. 2026-12-07 (*The step back*).
- A tag, a kind's or a dimension's, is a type over `Never`, `type Hidden = Hidden(Never)`, not a `foreign type`. 2026-12-06 (*The step back*).
- `scale(matrix, factor)` over tonyrog/matrix's `scale/2`, its factor at the matrix's scalar and checked by its kind, in place of the known issue. 2026-12-07 (*The step back*).
- The activations `relu`, `leakyRelu`, `tanh` and `softplus` with their derivatives, and the reductions `sum`, `maximum`, `minimum`, `argmax`, `argmin` and `argmaxByColumn`; tonyrog/matrix's other families are known issues, and its defects met on the way `matrix_bugs.md` 9 to 11. 2026-12-07 (*The step back*).

**Done.**

- 2026-12-07: the release review, K alone, its 21 findings sorted and the round's four made; `CHANGES.md` dated, `VERSION` 0.1.0, the tag and the archive made (*The release 0.1.0*).
- 2026-12-07: the step back built, the module, its tests, the XOR example, the demo and the README brought to the design; `softplus`'s overflow written as `matrix_bugs.md` 12 (*The step back built*).

## Milestone 3: Ernest 0.14.0

**Left.**

1. **The floor raised**, once Ernest 0.14.0 is published: `package.conf` names it, design §4's sentence on an unannotated top-level `Dim` says it is refused (Ernest's 66), and the lines of 66 to 70 in `docs/language_feedback.md` go, the log citing each (*A Dim keeps its integer*, *The design read*).

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| 1 | The library `Matrix` over tonyrog/matrix, the XOR example, the 3D demo and the pictures | 2026-12-06 | the log, *Begun from the template* to *The pictures* |

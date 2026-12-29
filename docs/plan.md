# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

0.5.0 is the newest release ([`CHANGES.md`](../CHANGES.md)). It carries the fixes of the library's first full review (the log, *The full review of `b4780b3`*). The library stands on tonyrog/matrix at `49bf2ce`, on `ernest-template` `v0.17.3` and on Ernest 0.17.0, its floor, and passes on 0.17.1 and 0.17.2. The next release goes out once Ernest 0.18.0 is out. Milestone 4 is next.

## Milestone 4: dead matrices freed

The next release's first item. A loop of calls holds its dead matrices, since the host frees one only once its process has been collected and has then given up its scheduler, and a call brings neither nearer (the log, *Why dead matrices pile up*). A loop that holds one matrix of 8 MB at a time peaks at 1,255 MB after 150 steps, and at 91 where each step collects and yields.

1. **The design**: after which calls the library has its process collected and yield, by what bound on the bytes made, and what the page then promises. The user decides which collection it runs. A minor one costs almost nothing and passes over a matrix that has lived through two. A full one frees every dead matrix, and takes a time that grows with what the process holds.
2. **The build**, with a test that a loop's memory stays under a bound, and the times of small matrices and of a process with a large heap, before and after.

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| 1 | The library `Matrix` over tonyrog/matrix, the XOR example, the 3D demo and the pictures | 2026-12-06 | the log, *Begun from the template* to *The pictures* |
| 2 | The first release, 0.1.0, after the step back and the release review | 2026-12-07 | the log, *Milestone 1 done* to *The release 0.1.0* |
| 3 | Ernest 0.14.0: `dimensions` and `kind`, a dimension named by a value, the tree in 0.14.0's forms, and the release 0.2.0 | 2026-12-13 | the log, *Dims and kind read from a matrix* to *The release 0.2.0* |

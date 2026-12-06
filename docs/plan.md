# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first, then the milestones to come, in order; the table of milestones done closes the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

Begun from `ernest-template` `v0.13.5` on 2026-12-06 as a library, `Matrix`, on Ernest's 0.13.0. The design states the library as decided with the user, and tonyrog/matrix stands under `erl/matrix`, pinned at `49bf2ce` and built by `make lib`. Nothing of the module is built yet: the first milestone is below.

## Milestone 1: the library and its two examples

**Left.**

1. **The module `Matrix`**, design §1 to §7: the types, the kinds and their tags, `dim`, the four functions that make a matrix, the arithmetic and the two that read one, each section cited by a test that runs it, the placeholder test gone, and its lines in `CHANGES.md` under `## 0.1.0, unreleased`. Each function is tried over a matrix of each function that makes one, `constant`'s view among them, and each edge of the log's *What tonyrog/matrix does at its edges* that the design states has its test.
2. **The XOR example**, under `examples/`: a two-layer network that learns XOR by backpropagation over `multiply`, `transpose`, `sigmoid` and `sigmoidPrime`, its weights begun from fixed values so that a run writes the same outputs each time. The README quotes its central lines and shows the refusal of a transpose in the wrong place, with the compiler's words.
3. **The 3D example**, under `examples/`: a port of `start()` in tonyrog/epx_demo's `epx_random_3d_plot.erl`, 4096 random points in a cube, rotated a little each frame and pulsing, drawn with Epx, ernest-epx's 0.4.0, installed beside the library by `ern install`. It reads no window event, since Epx's window reads none. The points are a `Matrix(Four, Points, F32, Float)`, the transforms `Matrix(Four, Four, F32, Float)` and the camera `Matrix(Four, One, F32, Float)`; its rows are read once a frame by `toList`, not an element at a time for each point. With `make examples`'s one argument it writes a frame; with `show` it draws in a window. The camera beside every point is the product of the camera and a row of ones made by `constant`.
4. **The pictures and the social preview**: `assets/icon.png` and `assets/social.png` made from the 3D example's frame, in place of the template's; and the social preview uploaded in the repository's settings on GitHub, the user's.

**Decided.**

- The seven decisions of the log's *The design decided*, and the design's choices where they were silent, each the user's to overturn. 2026-12-06 (*The design decided*).
- tonyrog/matrix as a read-only submodule under `erl/matrix`, pinned at `49bf2ce`. 2026-12-06 (*tonyrog/matrix as a submodule*).
- A `Dim` holds its size as an `Int`, and design §4 states that an unannotated top-level `Dim` checks nothing. Ernest takes 66 for 0.14.0; the floor stays 0.13.0, and the first release after 0.14.0 is published raises it and changes §4's sentence to the refusal. A development archive of Ernest's checks the verdict, and no test holds the refusal before then. 2026-12-06 (*A Dim keeps its integer*, *The design read*).
- One name may hold two sizes: design §4 states it, and §6's functions of two matrices compare sizes before the call, with the library's own causes; `dim(size)` stays, the witness left. 2026-12-06 (*One name, two sizes*).
- The four unsigned kinds are left out until tonyrog/matrix fixes `multiply/2` on them (`matrix_bugs.md` 5), and come back then, one line each. 2026-12-06 (*The unsigned kinds left out*).
- The element-wise product is `multiplyElementwise`, over tonyrog/matrix's `times/2`. 2026-12-06 (*The element-wise product's name*).
- `+` and `-` on two matrices are `Matrix`'s members, in place of `add` and `subtract`; the two products stay functions. 2026-12-06 (*Operators*).
- A matrix is read by `toList`, every row as a list, in place of `row` and its index. 2026-12-06 (*Reading rows*).

**Done.**

- 2026-12-06: begun from the template, its steps done but the pictures and the social preview; the design written from the decisions; tonyrog/matrix under `erl/matrix` and built; its edges tried from an Erlang shell (*Begun from the template*, *Why a typed matrix library*, *The design decided*, *tonyrog/matrix as a submodule*, *What tonyrog/matrix does at its edges*).
- 2026-12-06: the defects of tonyrog/matrix written as reports in `docs/matrix_bugs.md`, not filed; `transpose` over `transpose_data/1`, since `copy/1` of a view stays column-major (*The transpose corrected*).
- 2026-12-06: the design read, R's 32 findings sorted; the design changed by sentences, reports 5 to 8 written, three lines for Ernest (*The design read*).
- 2026-12-06: the design read's four decisions made with the user, the unsigned kinds left out, `multiplyElementwise`, `+` and `-` as members, and `toList`; Ernest's 67, 68 and 69 filed (*The unsigned kinds left out*, *The element-wise product's name*, *Operators*, *Reading rows*).
- 2026-12-06: private vulnerability reporting turned on by the user, where `SECURITY.md` sends a reporter, read back as enabled (*Begun from the template*).

## Milestones

| | What | Done | Where its reasons are |
|---|---|---|---|

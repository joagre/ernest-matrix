# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads the lines against the code, as [`release.md`](release.md)'s *The readers* says.

## What `make release` carries

- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds may name the checkout's paths, and `release` refuses a path that is left once it has stripped the file.
- **A checkout at a short path, such as `/src` or `/code` in a container, may be refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data. A clone at a longer path does not meet it.

## A checkout's path

- **Some target fails where the path of a checkout or of an unpacked archive holds a `'`, a `"`, a backtick or a `$`.** The recipes write the path between quotes, so the shell stops with a syntax error or reads another path.
- **A checkout whose path holds a space does not build.** tonyrog/matrix's own make takes the application's name from the path of its directory, which it cuts at the space, and `make lib` stops with `No rule to make target`. An unpacked archive builds nothing under `erl/` and does not meet it.

## A run by hand

- **`make format` under an `ern` before 0.16.0 is not refused, and may lay the modules out in that `ern`'s own layout.** Such an `ern` lays out each module it can read, and ends with an error where it cannot read one. Where the two layouts differ, `make test` under the release `package.conf` names refuses the modules, with the command that lays them out again.
- **A run at the checkout's top without `--libs-dir erl` finds no `priv/` of tonyrog/matrix, which looks for it by name alone, in a checkout whose name up to its first `-` is not `matrix`.** The host takes the root package's directory's name, up to its first `-`, for the application's (report §11.9), so in a clone named `ernest-matrix` tonyrog/matrix's on_load fails, and the run faults after the host's warning. Every target that runs at the checkout's top passes `--libs-dir erl`, and the README's line run by hand does too. Ernest keeps the host's rule, by which `erl -pa ebin` fails the same way (its 143), and the line stays until tonyrog/matrix falls back to the `priv/` beside its beam.

## Left out while tonyrog/matrix is wrong

- **The unsigned kinds are missing.** `uint8` to `uint64` wait for tonyrog/matrix to fix `multiply/2` on them (`matrix_bugs.md` 5, design §3); the six signed and float kinds hold every example.
- **No `softmax`.** tonyrog/matrix's normalizes over the whole matrix, where a batch wants each column, and its derivative raises (`matrix_bugs.md` 10).
- **No sum, greatest or least element along an axis.** tonyrog/matrix reads them from the wrong memory (`matrix_bugs.md` 9); a bias's gradient over a batch is a product with a column of ones made by `constant`.
- **No `topk`.** tonyrog/matrix's raises on a row (`matrix_bugs.md` 11).
- **No element, row, column or submatrix, read or set.** tonyrog/matrix makes them as views, which its arithmetic reads wrong (`matrix_bugs.md` 1, 2, 6).

## Left out by the library's size

- **What neither example nor a network over them uses is not offered.** Of one matrix, no `negate`, `abs`, `sqrt`, `exp`, `square`, `reciprocal` or `pow`; no element-wise division, remainder, greatest, least, comparison or bitwise operation of two matrices; no determinant or inverse, no convolution or pooling, no normal distribution, and no fold; no two matrices joined, no column added to every column but by a product with a row of ones, no mean, no `argminByColumn`, and no conversion between kinds; no `sort`, and no `linear`, which is the identity. `uniform` takes no seed and no range: its elements differ from run to run, from 0 up to 1, and another range is a `scale` and a `+` of a `constant`.

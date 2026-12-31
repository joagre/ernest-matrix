# Findings

The release review of 0.6.0, on `dad70ce`: K, the cold reader, over the README, the module page, `examples/` and the release's section of `CHANGES.md`, and C, the code reader, over what changed since `b4780b3`. A line each until it is done, dropped or planned. Each reader's list stands below the lines, with the place of each finding and what shows it.

## The lines

- C1. The test of `fromList`'s long row passes with the guard gone. The guard's condition is named as a function of the two counts and tested by a table, and the row is one of 1,000,000 `int8`.
- C2. No test holds `multiply`'s bound of 65,536. The third inner dimension is 140,000 in place of 200,000.
- C3. A case that cites design §5 tests a helper of the tests alone. It goes: `drawsFromZeroToOne` holds what §5 says of a draw.
- C4. `matrix_bugs.md` 2 says that the library makes no column-major matrix, and `multiply` makes one. The report says so.
- C5. Six strings of tests run past 100 columns. Each is split as `guide/style.md` has it.
- C6. `transposed` can be half as long. Rewritten as C has it.
- C7. `checkElements` no longer reads within its line. A function `checkElement` takes the inner part.
- C8. `multiply` names a fault outside *Errors*. Moved there.
- C9. Ernest's: two rules of the style guide's split of a string. Dropped: that no string holds holes alone is a limit on the split, and we read it so.
- C10. Ernest's: `Test` joins no results, and the module writes `passedAll`, at 44 sites. A line of `language_feedback.md`.
- C11. Ernest's: a fold's step written element first is refused as `infinite-type`, with no help. A line of `language_feedback.md`.
- K1. A checkout whose path holds a space does not build, and the message names no cause. A known issue, and *Building* now says it.
- K2. Nothing says that a project's own `ernest` rises to 1.0.0. The note, the README's sentence on `ernest` and, at the release, its sample say it.
- K3. What a build needs stands in two places. *Building* opens with all of it.
- K4. The README's paragraph on machines is read twice. Rewritten by the machine.
- K5. "take them by `--libs-dir erl`" has no noun, and the sentence on `lib/` says nothing to a user. Rewritten, and dropped.
- K6. The page's paragraph on dead matrices is read three times. It opens with what to do.
- K7. The page does not say how long a long call is. It gives one measured time.
- K8. The README never says to run `ern unpack`. It says so.
- K9. `float32`'s page leads a reader to expect 3.4028235e38 to be held. It says that a greater `Float` faults, whatever its nearest binary32.
- K10. `make demo` says `make install ERN=ern`. It writes `make install` alone where `ERN` is `ern`.
- K11. Ernest's: the refusal of a manifest's `ernest` lacks a verb. Dropped: it says what to write.
- K12. Ernest's: the host's raw warning where a NIF does not load. Dropped: Ernest's 113, whose verdict is agreed with.
- K13. Ernest's: the command that a refusal gives for `demo/plot.ern` cannot build it. A line of `language_feedback.md`.
- K14. Ernest's: `Float` has no `tanh`, `sinh` or `cosh`. Dropped: each is a composition of `Float.exp`, which report E.0's rule 4 does not add.
- K15. Six sentences read twice. Those of the README's opening, *Using the library* and *Points in a cube*, of `fromList`'s *Errors* and of the note are rewritten. "use it once a release of the library names it" is the template's, and K understood it: dropped.

## C's list

No hole. The paths of the C code behind every function the library calls were read, and both guards of 0.5.0 are right. "Broken" means edited in a clone, built and tested, 93 cases with none failed when whole.

- **C1**, `src/matrix.ern:2106`, `makesEachShape`. The row is 1 by 200,000 `float64`. With the condition at line 362 never true, the case passed 10 of 10 alone and in 4 of 4 full runs. The node ended in all 5 full runs, but later, in `multiply`'s test. An `int8` row reads 15 bytes too many for each given: with the guard gone, 200,000 `int8` ended 8 of 10 runs and 1,000,000 ended 5 of 6.
- **C2**, `src/matrix.ern:2284`, `[65536, 65537, 200000]`. With `largestInnerOnStack` 199,999 or 150,000, all 93 pass, though a `float64` column of 135,000 ends the node (`matrix_bugs.md` 16). With 140,000 in the list, a bound of 199,999 ended 2 of 2 runs.
- **C3**, `src/matrix.ern:2241`, `drawsOneInFloat32`. It calls `isDrawn` and never `uniform`, and passes where `uniform` answers the constant 0.75.
- **C4**, `docs/matrix_bugs.md:33`, against `src/matrix.ern:568` and `587` and design §1.
- **C5**, `src/matrix.ern:1720`, `1722`, `2074`, `2178`, `2194` and `2196`, of 101 to 110 columns. `ern format --check` leaves a string as written.
- **C6**, `src/matrix.ern:383`. `List.foldRight` over the rows from `List.repeat([], columnCount)`, each step a `List.map` of `List.zip(row, columns)`. 93 cases pass, and 1000 by 1008 takes the same time.
- **C7**, `src/matrix.ern:418`. Three lambdas, one in the other, push the fault to column 41 and its text into three pieces.
- **C8**, `src/matrix.ern:547`, against report E.0's shape rule 6.
- **C9**, `guide/style.md`, at `src/matrix.ern:571`: "split after the last space that fits" and "No string holds holes alone".
- **C10**, `src/matrix.ern:2566`. `Test.equal` over a tuple joins equalities, and nothing joins two `Test.faults`.
- **C11**, `List.foldRight(rows, columns, fn(row, columns) = ...)`: `[infinite-type]`, "a type that would contain itself".

## K's list

Almost every claim of the documents held. K built by every target, installed, used the library as an installed one and as a project's package, ran the demo, made a trial archive of 0.6.0, and compared every function with sums over lists, in six kinds at nine sizes.

- **K1**, `Makefile:198` and *Building*. `make` in `work/with space/matrix` ends in `No rule to make target 'with.app.src', needed by '../ebin/with.app'`.
- **K2**, `CHANGES.md`, 0.6.0, and `README.md:105`. A project of `"ernest": "0.17.0"` with an archive of 0.6.0 is refused: `package.conf: written for ern from 0.17.0, and matrix 0.6.0 from 1.0.0; write "ernest": "1.0.0"`.
- **K3**, `README.md:186` and `217`. The C compiler and the Erlang headers come 30 lines after git, `sha256sum` and `strip`.
- **K4**, `README.md:111`. "On any other machine": other than which? Whether x86-64 without Linux is meant to work stays open.
- **K5**, `README.md:217`. "the tests and the examples take them", and "The library loads no other package, so nothing fills `lib/`".
- **K6**, the page's head, from "Once no process holds the matrix". The guide teaches neither a collection nor a scheduler given up. The remedy holds: 300 steps of an 800 KB matrix peaked at 218 MB in one process, and at 109 with a `Process.run` a step.
- **K7**, the page's head, "Until a long one returns, a large `multiply` say".
- **K8**, `README.md:107`. "`ern unpack` reads no network" says what it does, beside two commands given as commands.
- **K9**, the page of `float32`. `Matrix.constant(3.4028235e38, ...)` faults, though the greatest binary32 is nearest to it.
- **K10**, `make demo` with no `ERN`: "make install ERN=ern enters it".
- **K11**, the refusal under K2, "and matrix 0.6.0 from 1.0.0".
- **K12**, `=WARNING REPORT====`, `on_load` and `{error,{load_failed,...}}` where `priv/matrix_nif.so` does not load.
- **K13**, `ern build plot.ern` in `demo/` without `--source-root .`: the refusal ends in a command that fails with `no module Epx.Window`, since a package reads only what its `package.conf` names.
- **K14**, `man Ernest.Float`.
- **K15**, `README.md:23`, `87`, `182` and `186`, `fromList`'s *Errors*, and the note's "`make` names the same range, where it said `or later`".

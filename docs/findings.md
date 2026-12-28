# Findings

The full review of `b4780b3`, run on 2026-12-28 on Ernest 0.17.1: K the cold reader, D the documents' and C the code's, each by its own numbers. The lines are what is still open. Each reader's whole list stands below them, and the log's *The full review of `b4780b3`* says what was decided for each.

## Open

- **C6**: the module page gains `Examples`, `Errors` and `See also`, as Appendix E.0's rule 6 has a library's page.
- **C7**: a doc example ending `// refused: type-mismatch` for each promise of the types that no test held.
- **C9**: the arithmetic of each kind on a pair wide enough for the NIF's vectors.
- **C10, C12**: `uniform`'s test asks for elements on both sides of one half, and takes 1.0 for `float32`.
- **C11**: the order of a row's elements in `fromList`'s refusal.
- **C13**: `<abstract>`, and `softplus` infinite above 709.78.
- **C16 to C19**: names that say what the value is, the unused `type Four`, the tests' shared dimensions, and `List.maximumBy`.
- **C20**: `examples/xor.ern`'s sentence on swapped dimensions, and `demo/plot.ern`'s `name`, a path.

## The cold reader's list

K, cold reader, on b4780b3 with ern 0.17.1. No security hole found; I did not probe sizes near the library's bound. My programs are under /tmp/claude-1000/s/112275737587/scratchpad/review/K/tmp/ (named per finding as `tmp/...`). "Page" means build/doc/matrix.md.

### 1. Defects

**K1. On `int64`, `sum`, `maximum`, `minimum`, `argmax`, `argmin` and `argmaxByColumn` are wrong beyond 2^53.**
- Place: page lines 144-150 ("Signed integers of 64 bits, from -2^63 to 2^63 - 1"), 386-441 ("On an integer kind it wraps", "The matrix's greatest element").
- They behave as if computed in binary64 (inferred from the values). `+`, `-`, `*`, `scale`, `multiply`, `toList` and `toString` are exact on the same matrices.
- The published 0.4.0 archive, installed by `ern install`, gives the same answers.
- Programs: `tmp/p9/wide.ern`, `tmp/p9/sums.ern`, `tmp/p11/text.ern`. Output:

| Matrix (`int64`) | Call | Answered | True |
|---|---|---|---|
| `[[1000000000000000001, 1000000000000000002, 1000000000000000003]]` | `maximum` | 1000000000000000000 (in no element) | 1000000000000000003 |
| same | `argmax` | `#(0, 0)` | `#(0, 2)` |
| `[[9223372036854775806, 9223372036854775807, 5]]` | `maximum` | -9223372036854775808 | 9223372036854775807 |
| `[[9007199254740993, 9007199254740993]]` | `sum` | 18014398509481984 | 18014398509481986 (no overflow) |
| six elements of 9223372036854775807 | `sum` | -9223372036854775808 | -6 if it wrapped |
| two elements of -9223372036854775808 | `sum` | -9223372036854775808 | 0 if it wrapped |
| `[[2^53, 2^53+1, -(2^53+1)], [2^53+1, 2^53, -2^53]]` | `argmaxByColumn` | `[0, 0, 0]` | `[1, 0, 1]` |

- `int8`, `int16` and `int32` sums wrap as the page says.
- Fix: reduce `int64` over integers, or say on the page that these six are exact only to 2^53.

**K2. `VERSION` says 0.4.0 at a commit that is not 0.4.0.**
- Place: VERSION; README line 207, "From the release 0.5.0 on, `VERSION` in a checkout between releases names the release the checkout works toward".
- `make install` printed `ern install stage/matrix-0.4.0`.
- `make release` exited 0 and wrote `build/matrix-0.4.0.tar.gz`, digest `5184bd3c…4805f6`. The published `matrix-0.4.0.tar.gz` is `cb3f9326…fed6d`. So there are two archives of one name and version.
- `ern install` of the made archive over the published one said nothing; `ern install` then said `epx 0.7.0 and matrix 0.4.0 are installed`.
- Fix: the release sets VERSION to 0.5.0. Until then `make release` could refuse where HEAD is not the tag of VERSION.

**K3. `make demo` with no display says "press Enter to close" and exits 0.**
- Place: README lines 174-177, "builds demo/plot.ern and runs it in a window", "Epx's NIF needs X11 at run time".
- Run with `DISPLAY` and `WAYLAND_DISPLAY` unset, stdin `/dev/null` and then `(sleep 2; echo) |`. Output was `ern format --check demo` and `press Enter to close`, stderr empty, status 0, `build/demo/plot.ppm` written.
- I infer no window opened; I could not look. This may be Epx's.
- Fix: the demo says it has no window, or the README says what a machine without X gets.

### 2. Clarity

**K4. Float arithmetic past a kind's range makes an infinite element without a fault, and the page says so only for `softplus`.**
- Place: page `+`, `-`, `*`, `scale`, `multiply`, `sum`.
- Program `tmp/p10/inf.ern`, with `big32 = constant(3.0e38, …, float32)` and `big64 = constant(1.0e308, …, float64)`:
```
float32 + made: no fault
float32 + read: FAULT foreign function matrix:to_list/1 raised error:badarg
float32 sum of finite elements: FAULT foreign function matrix:sum/1 raised error:badarg
float64 argmax after +: #(0, 0)
float64 sigmoid of infinite: [[1.0, 1.0, 1.0], [1.0, 1.0, 1.0]]
Ernest's own 1.0e308 + 1.0e308: FAULT float arithmetic error
```
- An overflow can pass through `sigmoid` or `relu` and come out as ordinary numbers.
- A `sum` of six finite `float32` elements faults, though 1.8e39 is a `Float`. I had to infer that from "read by its kind as `toList` reads an element".
- Fix: one sentence each at `+`, `scale`, `multiply` and `sum`, as `softplus` has.

**K5. The cause of a read of an infinite element does not say what is wrong.**
- `foreign function matrix:to_list/1 raised error:badarg`, with `matrix:'-to_list/1-lc$^0/1-0-'/2:241` in the trace.
- The page says "the cause naming tonyrog/matrix's function and `badarg`" but, unlike every other fault, does not quote the text.
- Fix: quote the whole cause on the page, or check on read and say `an element is infinite`.

**K6. The `package.conf` entry (README lines 90-104) left three things to guess.**
- `"ernest": "0.16.0"` and `0.4.0` stand beside *Building*'s "`ern 0.17.0`, or a later one". Copied as written with ern 0.17.1 it built and ran (`tmp/p2`). I had to guess whether 0.16.0 is mine to change.
- The digest is a placeholder; I took the first word of the `.sha256` file. Ernest's guide §9.6 says a README gives the entry "for a reader to copy". The README could say "the first word of that file".
- `lib/` does not exist before the download, and the README never gives `ern unpack`, `ern build src`, `ern run build/main.erc`. I took them from the guide.

**K7. What Matrix lacks is said nowhere.** I looked for each of these on the page and found none:
- an element, row or column read (`get`), and a slice of samples for a batch;
- a map over elements, a number added to a matrix, negation, division element by element;
- sums or means by row or column, and a bias column added to every sample;
- a seed for `uniform`, a normal draw, an inverse or a solve;
- a precision for `toString`.
`/` and unary `-` are refused clearly (`[undefined-operator]`). Fix: a sentence in the README after line 80.

**K8. `toString` writes any small negative as `-0.00`.**
- Page line 381: "A zero the host holds negative is written `-0.00`".
- `tmp/p8/more.ern wide`: `-1.0e-9` and `-0.001` print `-0.00`, `0.004` prints `0.00`, `1.0e30` prints `1000000000000000019880000000000.00`.
- Fix: say that two decimals round, so a small negative also reads `-0.00`.

**K9. `fromList`'s messages mix a count and a place from 0.** `the list has 1 row where its Dim is 2`, then `row 1 has 2 elements where its Dim is 3` for the second row. The page says "counted from 0"; the README does not.

**K10. `3.4028235e38`, the usual literal for the greatest binary32, is refused.** `3.4028235e38 is outside float32's range` (`tmp/p8/more.ern edge32`). The page is exact ("to 3.4028234663852886e38") and also says "held as the nearest binary32", which this literal's nearest is.

**K11. `make` with no `ern` on `PATH` says only `make: ern: No such file or directory`.** README line 205 promises a line for an older `ern`, and nothing for none.

**K12. CHANGES, 0.5.0.**
- It has no opening paragraph as 0.4.0 has, so a user of 0.4.0 is not told whether any call changes.
- "Remove such a directory." I read three times: which directory, and does it concern someone who only used `ern unpack`? The last sentence answers, late.
- The owners claim held: the published archive lists `jocke/jocke` and `-rw-rw-r--`, the made one `0/0` and `-rw-r--r--`.

**K13. Sentences I read twice.**
- README 9: "The type names both, since Ernest cannot derive one from the other."
- README 15: "A program declares each dimension as a type of its own with one value, by custom of the same name, `type Hidden = Hidden`."
- README 7: "The page names its release, and `make doc` writes this checkout's under `build/doc/`." (The web page names it only in its foot: "src/matrix.ern of ernest-matrix v0.4.0".)
- README 86: "enters Matrix and its manual page into the installation of the `ern` that installs it", and "finds Matrix there".
- README 108: "Where the C builds, a checkout of the release's tag serves that machine."
- README 142: "Moving the transpose that carries the output's error back through its weights, … makes a `Matrix(Sample, Hidden, ...)` where a `Matrix(Hidden, Sample, ...)` belongs."
- README 179: "`--source-root .` says that the program is not one of the package Matrix, in whose checkout `demo/` stands."
- README 207: "`make release` refuses there, since a `package.conf` can name only a release."
- README 211: "so that the checkout, once built, loads them when linked as `lib/matrix` in another program."
- README 213: "`package.conf` names no package, so `lib/` stays empty." The clone has no `lib/` at all, before or after `make`.
- Page 25: "At others, the call that makes such a matrix answers one the host never allocated, whose `sum`, `maximum` and `minimum` run without end."
- Page 368: "A zero the host holds negative reads as 0.0."
- Page 401: "It may pass over an element that is no number in the host."

### 3. Of Ernest's, not the library's

**K14. Two messages send a user in a circle, and the help line is wrong.**
- In the checkout, `ern build examples/first.ern` says: `no module Matrix under the source root or on the load path; matrix 0.4.0 is installed, and a package reads only what package.conf names`, with `= help: write `use Src.Matrix`, and `Matrix` then names it`.
- Following the help gives `ern build: no module Src.Matrix, which Examples.First names: src/matrix.erc: no such file or directory`.
- From `examples/`, `ern build first.ern` says `start it in <checkout>: ern build examples/first.ern`, which is the command that just failed.
- What works is the Makefile's `--source-root examples --build-root examples/build --load-path build`.

**K15. A type mismatch between a list's literals and a kind blames the kind and offers no help.**
- `Matrix.fromList([[1, 2, 3], [4, 5, 6]], row, column, Matrix.float32)` underlines `Matrix.float32`: `expected Matrix.Kind(elem, Int), found Matrix.Kind(Matrix.F32, Float)`.
- `Matrix.scale(m, 2)` on a float matrix gets `= help: write `2.0``.

**K16. An abstract type cannot give its own text.** `Io.show(matrix)`, `Io.debug` and the shell's prompt write `<abstract>`, also for a `Dim` and a `Kind`. Every look at a matrix is a `Matrix.toString` call.

**K17. The type carries `elem` and `scalar` both, and a signature may pair them wrongly.** `fn takes(matrix : Matrix.Matrix(Row, Column, Matrix.F32, Int))` compiles; only a call is refused. Each of my signatures repeated four arguments until I wrote `type alias Layer(to, from) = Matrix.Matrix(to, from, Matrix.F32, Float)`, which worked.

**K18. A foreign fault shows the host's internals.** The cause form `foreign function matrix:to_list/1 raised error:badarg` and frames such as `matrix:foldr_row_/5:537` are Ernest's. Where the NIF is missing, the warning is a raw `=WARNING REPORT====` block holding `{error,{load_failed,"Failed to load NIF library: …"}}`; the fault after it is clear (`matrix's on_load function failed`).

**K19. `ern install` said nothing when an archive of the same version and other contents replaced the installed one** (K2). I did not check that the files changed.

**K20. I guessed `List.sum` and it does not exist** (`[unknown-name] unknown name List.sum`); `List.foldLeft` served.

Nothing in the guide I used (§0-§3, §6.3, §9) was opaque. §9.6 carried me through the project without the README's help.

### What I ran and what I did not

I ran every `make` target of the README in the clone (`make`, `lib`, `test`, `examples`, `doc`, `format`, `install`, `uninstall`, `clean`, `release`, and `demo` with no display), the by-hand lines for `xor.erc` and the one-frame demo, `ERN=`, and the `PREFIX`/`DESTDIR` refusals. I also ran `make`, `examples`, `test`, `doc`, `demo` and `release` in the unpacked archive, and made the swapped transpose, which gave the README's message to the character. I downloaded and checked the 0.4.0 and Epx 0.7.0 archives, and installed both into my own Ernest.

I wrote eleven programs: a copy of `first.ern` against the installation, a project on 0.4.0 by `package.conf`, a regression, a batch through two layers, a project on the made archive, 26 run-time and 20 compile-time mistakes, and the page's claims one by one. Apart from K1 and K4, every claim of the page I tried held, and every size, range and type message was clear.

I did not run: anything under `sudo`; the refusal under an older `ern` (none in my directory); a machine without SSE3, x86-64 or glibc 2.14 (I simulated a missing NIF, and `objdump` shows the NIF needs at most GLIBC_2.14); the demo in a window; any matrix above 2000 by 2000; `make test`'s refusals of tracked links and odd file names. I opened nothing under `docs/` or `src/`, nor the Makefile, `demo/plot.ern` or SECURITY.md. CLAUDE.md's text was put in my context by the harness; I did not open the file or work from it.

I edited `examples/xor.ern` and `examples/first.ern` to try two claims and restored both; `git status` in the clone is clean.

## The documents' reader's list

**D, the documents reader: Matrix at b4780b3, Ernest 0.17.1. No SECURITY finding.**

### First: I ran commands in the user's own checkout by mistake

At about 11:35 a `cd` into my directory failed, and the loop after it ran in `/home/jocke/src/ernest-matrix`. For each `ern` under `~/opt` it ran `ern format src`, `git checkout -q -- src` and `make`. That broke your limit on where I write.

- **What I checked afterwards:** `git status` is clean, HEAD is b4780b3, and `src/matrix.ern` is byte-identical to my clone's.
- **Was anything discarded?** No. `git diff -- src` was empty before the first `git checkout` ran, and staged or untracked files are not touched by that command.
- **What remains:** the ignored `build/matrix.erc` there was rewritten at 11:35:32, and the last build that passed was `~/opt/ernest-0.17.1`'s. The next `make` replaces it. I left it alone.
- **`~/opt`:** I ran the `ern`s there but installed nothing. I saw no file there changed at the time of the loop, in a listing I cut to ten lines.

Please tell the user. Every later step ran under my directory.

### 1. False or stale

**D1. README.md:227**, "tonyrog/matrix … has no license yet".
- The repository has no license file, but 14 files of `erl/matrix/c_src/*.i` say otherwise, `mt_mulop.i` among them, which the NIF includes. Each says "This software is licensed as described in the file COPYRIGHT, which you should have received as part of this distribution".
- No COPYRIGHT file is there, and the URL they give, `http://www.rogvall.se/docs/copyright.txt`, answers 404.
- Shown by `grep -rl COPYRIGHT erl/matrix`.
- Fix: say the repository holds no license file, that some sources name a COPYRIGHT file it lacks, and that the author gave permission. The wording is the user's to decide.

**D2. docs/design.md:11**, "Where one does a function's work exactly, the function is a `foreign fn` over it".
- No exported function is one: `grep -c 'export foreign' src/matrix.ern` gives 0. Each is an Ernest function around a private `foreign fn`, since a `Matrix` holds its kind too.
- Fix: "Each function is Ernest's, over private `foreign fn`s."

**D3. docs/design.md:11 with :37**, "Each function calls the tonyrog/matrix functions its table names".
- `argmaxByColumn`'s row names `argmax/2` alone. The code (src/matrix.ern:557) also calls `to_list/1`, through `integers`.
- Fix: add `to_list/1` to the row.

**D4. docs/design.md:11**, "The differences closed are: …".
- The list is closed but leaves out three that the code closes:
  - places counted from 1 are made to count from 0 (src:550, 558)
  - `scale/2` takes the factor first (src:393)
  - each derivative is given its activation's answer as second argument (src:411 and on)
- Fix: add them, or drop the list.

**D5. docs/design.md:7**, "applies the logistic sigmoid and its derivative … and reads a matrix as the lists of its rows and as text".
- This is the first design's list. It lacks `scale`, four activations with their derivatives, `sum`, `maximum`, `minimum`, the three `argmax`/`argmin` functions, `size`, `dimensions` and `kind`, all in the table below it.
- Fix: name the families and leave the list to the table.

**D6. docs/design.md:114**, "from 0 up to 1, 1 left out … A `float32` element … may be 1".
- The paragraph contradicts itself. The test comment at src:1353 repeats "1 left out", and `isFromZeroToOne` (src:1768) requires `< 1.0` of `float32` draws too. So a test holds what the design denies, and can fail by chance, very rarely.
- 80 `float32` matrices of 4000 by 4000 held 43 elements of 1.0.
- Fix: "1 left out in `float64`", and let the test allow 1.0 in `float32`.

**D7. docs/plan.md:9–13**, sentences in the present tense that no longer hold.
- "the library builds on it [0.15.0]", "builds on it [0.16.0]" and "passes on [0.16.1] with its floor still 0.16.0". With 0.15.0 and with 0.16.1, `make` now stops: `ern unpack: package.conf: written for ern from 0.17.0, and this is ern 0.16.1`.
- Line 9's "Milestone 3's first two items … are built on 0.13.0" is stale too.
- Fix: cut *Where we are* to 0.4.0 published, 0.17.0 the floor, 0.5.0 next.

**D8. docs/matrix_bugs.md:39 (report 14)**, "about one in 16 million".
- That is one small sample. I measured 43 in 1.28 billion, one in 30 million. Rounding predicts 2^-25, one in 33.5 million.
- Fix: "about one in 33 million". This one goes to Tony.

**D9. docs/matrix_bugs.md:5**, "meets none but 8, 12, 13 and 14".
- Report 4's second half is met too: an arithmetic result that overflows raises `badarg` when read. `maximum(big + big)` faulted with `foreign function matrix:max/1 raised error:badarg`.
- Fix: add "and 4's arithmetic case, which the design states".

**D10. docs/matrix_bugs.md:13 (report 8)**, "one beyond 2^32 − 1 rows or columns raises `badarg` in `create_/5`".
- True of `uniform/3`. `identity/3` raises in `identity_/3`, and `constant/4` does not raise at all: it answers size `{1,2}`, as report 7 says.
- Fix: name `uniform/3` and `identity/3`.

**D11. README.md:183**, "`make test`, `make install` and `make release` need git too".
- `make format` needs it in a checkout as well. `make format GIT=false` gives `make format in a checkout asks git which files it tracks, and git did not answer`.
- Fix: add `make format`.

**D12. docs/known_issues.md:9 and :11**, lines that this library does not meet.
- Line 11's example is libsodium's NIF. In the archive I built, no file of `ebin/` or `priv/` holds `/src` or `/code`.
- Line 9 is about a port program under `priv/`, and `ERL_PRIV` names `matrix_nif.so` alone.
- Fix: drop both, or say they are the Makefile's in general.

**D13. docs/known_issues.md:40**, "No function of one matrix beside the activations, `negate`, `abs`, …".
- Read as written it is false: `transpose`, `scale`, `sum` and `toList` are functions of one matrix. It also reads as if `negate` were offered.
- Fix: "Not offered of one matrix: `negate`, `abs`, …".

**D14. docs/known_issues.md:20**, "`make format` under an `ern` before 0.16.0 does not stop".
- True of 0.14.0 and 0.15.0: exit 0, `src/matrix.ern` changed by 4 lines added and 3 removed. 0.13.0 does stop: ``src/matrix.ern:66:1: expected `=` instead of a doc block``.
- Fix: "under `ern` 0.14.0 to 0.15.0".

**Due at the release, not wrong today:** README.md:92–104 names matrix 0.4.0 and `"ernest": "0.16.0"`. Both change with 0.5.0.

### 2. Restated, unowned, or in two places

**D15. docs/known_issues.md:25–28.** The lines on 2^61 bytes, `softplus`, `uniform` and a long call stand also in matrix_bugs.md 8, 12, 14 and 13, in design §5, §6 and §1, and in the module page.
- The sizes 536,870,912 and 759,250,125 and "ten matrices of 4000 by 4000" are written out in both files.
- By the file's own rule at line 5, a line leaves once the design states what the code does, and it does.
- Fix: drop the four, or cut each to a pointer.

**D16. docs/plan.md:9–13** retells release dates, tags and archives that CHANGES.md and the log own. Same fix as D7.

**D17. docs/design.md says these more than once:**
- a dimension named by a type of one value: §2, Glossary
- no view is made: §1, the `transpose` row, §6, Glossary
- `scalar` as the type an element reads as: §2, §3, Glossary
- an index counted from 0: §7 three times, Glossary
- a call runs on its caller's scheduler: §1 twice

Fix: keep each in its section, and let the Glossary point there.

**D18. docs/language_feedback.md** holds a title and no line. CLAUDE.md and docs/README.md say it stands "from its first line".
- Fix: remove it until there is a line, or say it may stand empty.

### 3. Clarity

**D19. docs/design.md:92**, "`argmax`, `argmin` and `argmaxByColumn` answer a place where one is, which no rule chooses".
- It reads as "they answer the NaN's place". They may not: for [1, NaN, 2] `argmax` answered `#(0, 2)`, for [NaN, 1, 2] `#(0, 0)`.
- Fix: "where an element is NaN, they answer some place of the matrix, by no rule".

**D20. README.md:108**, "Where the C builds, a checkout of the release's tag serves that machine".
- It follows "The C builds on x86-64 alone", so "that machine" is hard to place.
- Fix: "On an x86-64 system the archive's NIF does not load on, such as one with an older glibc, build from a checkout of the tag."

**D21. docs/design.md:3, :13, :86, :116** point to `CLAUDE.md` and `matrix_bugs.md`. The archive carries the design and neither of those.
- Fix: say "in the repository", as README and CHANGES do.

**D22. docs/design.md gives reasons where it is for rules:** §1 "since its NIFs are not dirty", §3 "since its `multiply/2` on one crashes the VM", §3 "since the atom it holds is a foreign term".
- Fix: move them to the log, or keep only the pointer.

**D23. docs/design.md:156 and :168.** "The names that recur across modules … in every module" describes a library of one module. "Which the library never makes", of a view, is not exact: `constant` calls `constant/4`, whose answer is a view, and copies it.
- Fix: "which no function answers".

### 4. Of Ernest's

**D24. Report §12.3 (`report/runtime.md:157`)** says a failing `on_load` runs at the unit's load "and again at each call, and the host warns of each".
- On 0.17.1, a NIF that did not load gave one warning and then the fault, in three runs. README.md:108 describes one warning, and CHANGES 0.4.0 says once. The report looks stale.

**D25. `ern build plot.ern` in `demo/`** is refused with "start it in …/ernest-matrix: ern build demo/plot.ern".
- Followed, that is refused too: `no module Epx.Window … a package reads only what package.conf names`. The refusal never names `--source-root .`, which works.
- By its title, Ernest's issue 159 is about this.

### docs/known_issues.md, line by line

| Line | Verdict |
|---|---|
| 9, port program | true by the Makefile, not met here (D12) |
| 10, `CC` on the command line | true: no prefix map in the compile line; `release`'s refusal not tried |
| 11, short path | not tried; its example is not this library's (D12) |
| 15, `'` `"` backtick `$` | true: the first three stop `make`; with `$`, `make` passes and `make test` fails |
| 16, a space | true, and an unpacked archive does build there |
| 20, `make format` | false for 0.13.0, true for 0.14.0 and 0.15.0 (D14) |
| 21, no `--libs-dir erl` | true: faults in `ernest-matrix`, runs in a clone named `matrix` |
| 25, 2^61 bytes | not tried, as you asked |
| 26, `softplus` | true: 709.78 finite, 709.79 not |
| 27, `uniform` | true |
| 28, long call | true for SIGTERM, answered 4.5 s late; no stall of other processes seen in one run |
| 32, unsigned kinds | true |
| 33, `softmax` | true |
| 34, along an axis | true |
| 35, `topk` | true |
| 36, views | true for `row` and `submatrix`; the rest by reports 1, 2 and 6 |
| 40, left out by size | false as worded (D13) |

### docs/matrix_bugs.md, report by report

- **True, by a run:** 1, 2, 3, 4, 5 (all four unsigned kinds, exit 139), 6 (109, 248 and 255 wrong of 400, and none with `copy/1`), 7, 9, 10, 11, 12.
- **8:** not tried; one clause is inexact (D10).
- **13:** true. No function uses the dirty macro. A 2500 by 2500 product took 5.8 s, and SIGTERM waited for it. The silent ticking process was not reproduced.
- **14:** true, but its rate is wrong (D8).
- "None is filed yet" is true: the tracker is empty.
- tonyrog/matrix's master is 3 commits ahead of the pin (2026-12-22, "working on multiplatform support"). I did not test whether it fixes any of these.

### What I checked, and how

**By running:**
- `make`, `make test` (54 and 61 cases, 0 failed), `make examples`, `make doc`, and `make install` into my copy of Ernest, with its refusals of `PREFIX` and `DESTDIR`
- `make release` in a clone: every member is 0/0 and writable by its owner alone
- a `-dev` `VERSION`: refused by `release`, installed by `install`
- the README's two programs and their outputs, its type error, its `package.conf` project with the published 0.4.0, its by-hand lines and `man`
- the demo's one-frame form with Epx 0.7.0
- the design's fault texts for a missing `ebin` and a NIF that does not load
- the owners and modes in the archives of 0.1.0 to 0.4.0, which are as CHANGES says
- the NIF's glibc floor, 2.14; the release dates; the signed tags; the picture sizes; the public pages the README links

**By reading:** the design's other rules against `src/matrix.ern` and its tests, the Makefile, the port's Erlang source, the cited report sections (most by heading only), and everything from 2^61 bytes on.

**Not checked:** `make demo`'s window, anything under `sudo`, a machine without SSE3 or of another processor (I only damaged the NIF file), GitHub's download of a tag, CHANGES' older notes beyond dates and archives, and the log beyond its headings.

## The code reader's list

Review C of Matrix at b4780b3, tonyrog/matrix at 49bf2ce, Ernest 0.17.1, x86-64. `make test` passes as cloned (54 cases of Matrix, both examples). My programs are under /tmp/claude-1000/s/112275737587/scratchpad/review/C/tmp. "Seen" means I ran it; "inferred" means I only read it.

### 1. Defects, and design the code does not keep

**C1. SECURITY. `multiply` ends the node in a segmentation fault once the inner dimension passes about 1 MiB of elements.**
- Place: src/matrix.ern:315-329; cause at erl/matrix/c_src/mtv_mulop.i:35.
- Quote: `VTYPE col[(bn+VELEMS(TYPE)-1)/VELEMS(TYPE)];`
- Wrong: the right matrix's column is copied to a variable-length array on the scheduler's stack. The module page (19-22), `constant`'s doc block and design §5 promise a segmentation fault only "from 2^61 bytes on".
- Program (tmp/p1/dot.ern): `Matrix.multiply(row, column)`, with `row` a `constant(1.0, one, many, float64)` and `column` its 1-wide counterpart.
- Output: 128,000 gives `128000.0`; 130,000 (1 MB a matrix) exits with status 139. float32 passes at 250,000 and crashes at 270,000. int8 passes at 900,000 and crashes at 1,100,000.
- It is the stack: under plain `erl +sss 8192` the 900,000 product answers. `ern` clears `ERL_FLAGS`, so a user cannot raise the stack that way.
- Security: anyone who can choose a vector's length ends the node. Inferred: the compiled code moves the stack pointer with no probe (`sub %rax,%rsp`; gcc's stack-clash protection is disabled here). A longer column could therefore step over the guard page and write matrix contents into other memory.
- Fix: allocate `col` on the heap in mtv_mulop.i (mtv_kmulop.i:40 has the same line). Until then, state the bound and fault past it.

**C2. On `int64`, `sum`, `maximum`, `minimum`, `argmax`, `argmin` and `argmaxByColumn` answer wrongly beyond 2^53.**
- Place: src/matrix.ern:151-164, 516-565; design §3 ("wrap modulo 2 to the power of the kind's bits") and §7.
- Cause: matrix_nif.c:693, `return (type >= FLOAT32) && (type <= FLOAT64);`. INT64's code is 13, between FLOAT32's 11 and FLOAT64's 15, so these reductions run through doubles.
- Output (tmp/p1/big.ern):
  - `maximum [2^63-1, 1]`: -9223372036854775808
  - `minimum [2^63-1, 2^63-1]`: -9223372036854775808
  - `sum [2^53+1, 2]`: 9007199254740994 (should end in 5)
  - `sum [2^63-1, 2^63-1]`: -9223372036854775808 (should be -2)
  - `argmax [2^53, 2^53+1]`: #(0, 0) (should be #(0, 1)); `argmin` and `argmaxByColumn` fail alike
- A random comparison with a plain Erlang reference (150 shapes to 40 by 40 for each kind, all operations) found no other mismatch. `argmax` and `argmin` used small values there.
- Fix: make `is_float` test the base type. Until then, §3, §7 and the doc blocks must say so.

**C3. `uniform` can crash far below 2^61 bytes (inferred, not run: it is a 16 GiB matrix).**
- Place: matrix_nif.c, `matrix_create`: `if (binary.size == n*m*element_size(type))`.
- Wrong: `n*m` is 32-bit. For 65536 by 65536 float32 the product is 0, which equals the empty data `uniform/3` passes, so `memcpy` reads 16 GiB from an empty binary. I ran only the expression: `n*m*element_size = 0`, allocation asked 17179869184.
- Also inferred: strides pass as `int`, and `argmax_0` casts counts to `int32_t`, so a row of 2^31 bytes or a dimension past 2^31 - 1 is misread.
- Fix: cast to `size_t` there; correct the "2^61" sentence.

**C4. Design §1 does not describe the code.**
- Its first paragraph names only "the logistic sigmoid and its derivative" and reading "as the lists of its rows and as text". It leaves out `scale`, eight other activations and every reduction.
- "the function is a `foreign fn` over it": no exported function is one.
- "The differences closed are" omits the places counted from 1, `argmax/2`'s one-row matrix read as a list, `scale/2`'s argument order and the derivatives' second argument.
- The table's row for `argmaxByColumn` omits `to_list/1`, which src/matrix.ern:557 calls.
- Fix: rewrite the paragraph and complete the list and the row.

**C5. Design §5 contradicts itself on `uniform`.** "from 0 up to 1, 1 left out", then "A `float32` element … may be 1". The second is true: 128 of the generator's 2^32 states round to 1.0. Fix: "A `float64` element is below 1".

**C6. The module page breaks Appendix E.0 shape rule 6, which binds every library.**
- src/matrix.ern has no `Examples`, `Errors` or `See also` section. The rule asks that each exported function but an operator be called by an example (none of 29 is), and for an `Errors` section on each declaration that faults.
- Fix: add them; `ern test` then runs them (see C7).

### 2. Tests that pass with what they test broken

**C7. Nothing tests that a program whose dimension names or kinds do not fit is refused, the library's main promise (design §1, §2, §4, §6).** Each break below left all 54 cases green:
- `multiply`: inner names free (line 316); result names free; result names swapped.
- `fromList`, `constant`, `identity`, `uniform`, `transpose`, `sigmoid`: result names free.
- `dimensions`: names free, and names swapped.
- `uniform` and eight activations tried: any kind accepted in place of a float kind.
- `int8` tagged `I16`, `int32` tagged `I64`, `float64` tagged `F32`.
- `Dim` made not abstract; `Dim` made `derives equality`.
- Fix: doc examples ending `// refused: type-mismatch`. I tried one on `multiply` in a copy: `refused` as the code stands, and with the inner names freed `failed: expected the refusal type-mismatch, and it compiled`.

**C8. The int64 `sum` test passes by accident.** Lines 974-975 expect -2^63 for `[2^63-1, 1]`, which is also what the double overflow of C2 gives on x86. No test takes an int64 `maximum`, `minimum` or place past 2^53. Fix: use `[2^63-1, 2^63-1]` = -2, plus values around 2^53.

**C9. No test reaches the SIMD path of `int8`, `int16`, `int32` or `float32` arithmetic.** The matrices are too narrow (2 to 5 columns) or their values are not checked. Breaks in the NIF, all green:
- vector add made to subtract for kinds under 8 bytes
- vector multiply made to add for the same kinds
- whole vectors dropped from the dot product (`examples/xor` does catch this for float32)

Control: subtracting in all kinds fails 3 cases. Fix: run `computesInEachKind` on one 17 by 17 pair too.

**C10. `uniform`'s range is untested.** Scaling its answer by 0.5 or by 0.001, or squaring it, stays green (lines 1353-1365). Fix: also ask for an element below 0.5 and one above.

**C11. The order of elements within a row is untested, and design §5 is silent on it.** Reversing `List.indexed(row)` at line 244 stays green. Fix: test `[[300, 400], …]`, and add "each from its first column" to §5.

**C12. Two tests refuse a correct `float32` draw.** `isFromZeroToOne` (1768) asks `element < 1.0`, used at 769 and 1362; the comment at 1353 says "1 left out". Inferred chance: 2^-25 an element, about 1 run in 130,000. Fix: allow 1.0 for `float32`.

**C13. Design sentences with no test.** I ran the first three and they hold:
- §1's two causes, without the `ebin` and without the NIF
- §2's `<abstract>`
- §6's softplus infinite above 709.78
- not run: §2's refusal of `==` and of a matrix on its way to another node

### 3. Clarity

**C14. Three derivatives compute an activation the host ignores.**
- Lines 430, 447, 481, as the comment at 413-415 admits. `relu_prime/2` answers the same given the matrix twice.
- Five runs at 2000 by 2000 float32: `relu` 34 ms and `reluPrime` 95; `leakyRelu` 67 and `leakyReluPrime` 141; `sigmoid` 87 and `softplusPrime` 355.
- `softplusPrime` equalled `sigmoid` exactly on 500 by 500 random elements of both float kinds.
- Fix: pass `matrix.host` twice, and make `softplusPrime` call `rawSigmoid`, which drops a `foreign fn`.

**C15. The page does not warn that dead matrices pile up.** Design §2 says it obliquely. A loop holding one 8 MB matrix stood at 1.28 GB after 150 steps; with 1 MB matrices it levels off near 350 dead ones. Fix: a paragraph in the module's doc block.

**C16. Names that do not say what the value is.**
- `rows`, `elements`, `columns`, `rows` at 224, 238, 322, 323 hold texts such as "3 rows". Fix: `rowsText` and so on.
- `kind : Foreign.Term` at 213, 272, 289, 302 is the atom, where the glossary's kind is a `Kind`. Fix: `atom`.
- `near` (1689) answers a `Bool`. Fix: `isNear`.
- Test locals `transposed` (612) and `integers` (1136, 1472, 1530) shadow top-level functions of other meaning.
- `cols` and `elem` stand beside `columnCount` and `element`, and the design's glossary defines neither.

**C17. Dead code.** `type Four = Four` (600) is used nowhere. Fix: delete it.

**C18. Repetition in the tests.** `let two = dim(2, Two)` stands 38 times, `three` 15 and `one` 11. Fix: top-level `let`s, as examples/first.ern has.

**C19. Values given to cases that cannot come, which style.md refuses.** Lines 739, 740 and 746 default to `0.0` and `-1`. Fix: `List.maximumBy(List.indexed(column), …)`, which also removes `greatestOf`.

**C20. Smaller points.**
- The fault text at 559 is in no design section; the case cannot come.
- examples/xor.ern:6, "a matrix whose two dimensions are swapped fits every size", is true only of a Hidden by Sample matrix.
- demo/plot.ern calls its path `name`, where the examples say `path`.
- The page does not say that `uniform`'s generator holds 32 bits of state, so it suits no secret.
- .github's defect form asks for no processor, which a SIMD defect needs.

### 4. Of Ernest's

**C21.** A foreign result at a type variable is not checked (§8.4). So `to_list/1`, `sum/1`, `max/1` and `min/1` are each declared twice (142-164), and `Kind` carries four function fields to choose between them.

**C22.** A foreign value's memory outside the heap brings no collection nearer, and I found nothing in the report by which a program asks for one (C15).

**C23.** I found no function in the library pages that makes a `String` of the host's character data, so `toString` binds `unicode:characters_to_binary/1`; nor one that writes a `Float` to fixed decimals, so the tests write `twoDecimals` by hand.

**C24.** Phantom parameters fail silently: a result type whose variables nothing binds, `Matrix(a, b, …)`, compiles with no word (C7). Neither is an unused private type reported (C17).

**C25.** One form repeats: `Matrix(host = …, kind = …)` at 20 sites, 12 of them ending `kind = matrix.kind)`.

### What was tried, and what was not

I tried 157 breaks of src/matrix.ern. Five did not compile, 109 went red and 43 stayed green. Of the 43, 11 change nothing a caller can see (such as swapping `add`'s arguments), one alters C20's unreachable text, and two were contrived size checks lenient only past 3. The other 29 are C7 (25), C10 (3) and C11 (1). I also made four breaks in the NIF: three green (C9) and the control red. Not among the breaks: the signatures of `leakyReluPrime` and `softplusPrime`. Every design section has a citing test, with the gaps above.

The page's claim about timers and SIGTERM holds: during a 4 s multiply a 100 ms tick came about 4 s late, and SIGTERM was answered only at its end. `make demo` stops at `no module Epx.Window`, since Epx is not installed here. With a stub of Epx, plot.ern built, wrote its one frame and ran `show` for 3 s with no window; the real Epx was not tried. I read of erl/matrix only what the library reaches, and ran nothing on another processor. I did not read the log, plan, proposals, known issues or `matrix_bugs.md`, so some of C1 to C3 may already be recorded there.

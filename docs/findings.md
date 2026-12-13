# Findings

The release review of 0.2.0, on `5d37d52`: K, the cold reader, alone, as `full_review.md` has it for a release before the library is recommended to others. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- K1. Sizes within `dim`'s bound whose byte count overflows crash the VM or make a matrix no read ends. Dropped: the known issue, kept so in *The release 0.1.0* (its K3).
- K2. A long call stalls more than the module page's "that scheduler" says, and holds a termination. Design §1, the module page, the known issue and report 13 say that a long call may hold other processes of its node.
- K3. `uniform` in `float32` draws 1.0, about once in 16 million, where the page leaves 1 out. tonyrog/matrix draws a `float64` and rounds it: design §5 and the page state it, with report 14 and a known issue.
- K4. An infinite or NaN element, and a matrix the host cannot allocate, fault with the host's `badarg` and no cause in words. Dropped for the cause: the library cannot catch a host's raise, which report §12.3 words (*The release 0.1.0*, its K15). The page gains design §5's sentence on allocation.
- K5. `VERSION` is 0.1.0, and the page's `since 0.1.0` stands over `dim(size, name)`. Dropped: the release sets `VERSION`, and a changed type keeps its name's `since` (report Appendix E.0).
- K6. `argmax` and `argmin` answer a place where every element is NaN, where `maximum` faults, and the page is silent. The page states design §3's sentence.
- K7. The page gives no fault's cause but `dim`'s. The page gives each, as design §5 and §6 state them.
- K8. The README shows no `package.conf` entry. It shows one.
- K9. No smallest complete program between `Matrix.dim` and the XOR example. The user's decision.
- K10. The README's frame "as the program writes it when given only a file's name" gives no command. It gives one.
- K11. The README's by-hand line fails in the archive, which has no `erl/`. It says the line is a checkout's, and gives the archive's.
- K12. `man Ernest.Matrix` finds the page only with that `ern`'s `bin` on `PATH`. The README says so.
- K13. A `Dim` and a `Kind` cannot be read back. Dropped: `size` answers the counts (*The release 0.1.0*), and nothing a user does needs a kind's name.
- K14. Wants: an element, a row or column, a join, a number added to every element, negation, division, sums by column, `softmax`, a seed, and whether a matrix goes to a peer. Dropped as the known issues' lines; the page states design §2's binding to the node.
- K15. Sentences of the README read twice. The library's own are rewritten. Lines 102, 108 to 114 and 132 are the template's, and go to its tracker. Line 136's license is stated, and stays.
- K16. Sentences of the module page read twice. Rewritten. The causes' "where its Dim is" is the user's decision.
- K17. Ernest's: `ern run` does not end at SIGTERM during a foreign call. Dropped, as *The release 0.1.0*'s K20: tonyrog/matrix's call holds the scheduler (report 13).
- K18. Ernest's: `-a` on a matrix is refused as "`-` is not defined", where `a - b` is defined, naming neither negation nor `negate`. A line of `language_feedback.md`.
- K19. Ernest's: `ern install: matrix 0.1.0 does not build, and matrix 0.1.0 stays` reads as a contradiction where the installed version is the one refused. A line of `language_feedback.md`.
- K20. Ernest's: `ern format --check` prints only the file's name. Dropped: guide §9.1 says what it prints.
- K21. Ernest's: guide §6.3 has running out of memory end the program, where a foreign allocation faults. Dropped: the guide speaks of the runtime's memory, and a foreign function that fails raises, which report §12.3 words; the scheduler is K17's.
- K22. Ernest's: what the language made harder. Dropped, each a decision: the kind's two parameters (*The step back*), a dimension's two declarations (*A dimension named by a value*), the kind as a value (*A read the boundary checks*), no operator for the product (Ernest's 70, *The step back*), no equality (*The tree in 0.14.0's forms*), and a hole that holds a name (report §2.5).

## K's list

Cold read of Matrix at 5d37d52, with `ern` 0.14.0 from `/home/jocke/opt/ernest-0.14.0-matrix`, in a clone of its own, with programs of its own and a project naming the archive.

**What ran as the page says.** `make`, `make doc`, `make examples`, `make test` (54 + 55 cases), `make release`, `make install`, `make uninstall`, `make format`, `make clean` and `make demo` all did what the README says; the demo opened a 1280 by 960 window and wrote `build/demo/plot.ppm` at Enter and at end of input.

All three ways of taking the library worked: `make install`, `ern install build/matrix-0.1.0.tar.gz`, and a project whose `package.conf` names the archive. The README's refused transpose reproduces character for character, and the by-hand `ern run --load-path build --libs-dir erl ...` line works in a checkout. `ERN=` alone, an `ern` 0.13.0 (`written for ern from 0.14.0, and this is ern 0.13.0`), a clone without `--recursive`, and `make release` with an uncommitted file each stop as the README says. The README's outside links answer 200, and `sha256sum -c epx-0.5.0.tar.gz.sha256` passes.

Arithmetic is right: 3000 random `int32` trials of 31 checks each, transposed, constant and identity operands among them, and 150 trials over all six kinds, wrapping and every activation, found 0 differences against list arithmetic; a planted difference was reported. Not tested: an `ern` before 0.11.0, the `sudo` lines, and status 1 from the XOR example.

### Defects of the library

1. **Sizes inside the promised range crash the node or give a matrix that cannot be read.** Module page, `Matrix.dim`: "A size is from 1 to 4,294,967,295". `Matrix.uniform(Matrix.dim(2147483648, Row), Matrix.dim(1073741824, Col), Matrix.float64)` ends `ern run` with `Segmentation fault`, status 139, and no fault line, with or without a memory limit. `Matrix.identity(Matrix.dim(4294967295, Row), Matrix.int8)` does the same. `Matrix.constant(1.0, ...)` at 2147483648 by 1073741824 in float64 returns, `Matrix.size` answers, and `Matrix.maximum` of it then ran at 100% CPU for three minutes until killed; `constant` in int8 at 4294967295 squared with `sum` behaves the same. Sizes that merely exceed memory fault properly: 100000 by 100000 float64 gives `foreign function matrix:uniform/3 raised error:badarg`. Fix: every function that makes a matrix faults where rows times columns times the element's bytes passes what the host can hold, with a cause in words.
2. **A long call stops the whole program, not "that scheduler", and holds a termination.** Module page: "holds that scheduler from the other processes it would run". A process prints a tick every 100 ms, and a worker process multiplies two 2500 by 2500 float64 matrices (6 s). On this 24-scheduler machine, three runs of three: `tick 0 tick 1 tick 2 tick 3 made tick 4 multiplied`; no tick in six seconds, though the product ran in another process and `main` waited in `receive`. `timeout -s TERM 3 ern run long.erc 4000`: the program ended 22 s after the signal, when the product did. The stuck program of finding 1 ignored SIGTERM altogether. Fix: say on the page that a long call can hold every process of the program and its termination until it returns, or run the long kernels where the host does not stall.
3. **`uniform` with `float32` draws 1.0.** Module page, `Matrix.uniform`: "drawn uniformly from 0 up to 1, 1 left out". Counting draws equal to 1.0 in ten 4000 by 4000 float32 matrices: `[1, 2, 1, 0, 1, 0, 2, 2, 1, 0]`, about one in 16 million; float64 gave none. Over 320 million draws, `greatest 1.0`, twice. Fix: draw float32 so that 1.0 cannot come, or say "1 left out for `float64`; a `float32` draw may round to 1.0".
4. **The fault a first user is likeliest to meet has no cause in words.** Every size and range fault reads well. An infinite or not-a-number element does not: `Io.print(Matrix.toString(big + big))` of two `float32` matrices of 3.0e38 prints `Inf.main faulted: foreign function matrix:format/1 raised error:badarg` and five host frames; `toList`, `sum` and `maximum` give the same `badarg` under their own host names, and a network that diverges gets this line. Out of memory reads the same, `foreign function matrix:copy/1 raised error:badarg`, and the page nowhere says a matrix too large for memory faults. Fix: check before the host does and fault with, say, `the element at row 0, column 0 is infinite`, and give memory a sentence and a cause.
5. **`VERSION` is 0.1.0, the published release, whose interface differs.** `make release` writes `matrix-0.1.0.tar.gz`, beside a published `matrix-0.1.0.tar.gz` whose page says `let feature : Matrix.Dim(Feature) = Matrix.dim(100)`. README line 29 sends a user to "an archive from the releases"; the only one there, under `ern` 0.14.0, gives 22 errors and `ern install: matrix 0.1.0 does not build, and matrix 0.1.0 stays`. The module page says "*Since 0.1.0.*" over a `dim(size, name)` that 0.1.0 lacks. Fix: raise `VERSION` before the archive is cut.
6. **`argmax` and `argmin` answer `#(0, 0)` on a matrix of not-a-numbers where `maximum` faults** (`inf - inf` in `float32`). The page is silent. Fix: one sentence on `argmax`, or the same fault.

### Clarity of the library's pages

7. **The causes of faults are not on the page**, except `dim`'s two. `fromList`, `constant`, `scale`, `multiply`, `+`, `-`, `*` say only "faults". Found by `Test.faults(run, "?")`: "the list has 1 row where its Dim is 2", "row 1 has 2 elements where its Dim is 3", "the element at row 1, column 2, 128, is outside int8's range", "-129 is outside int8's range", "the matrices are 2 by 3 and 3 by 3". A test needs the text. Fix: give each cause as `dim` does.
8. **No `package.conf` entry is shown** (README line 29); the URL was guessed. Fix: show the entry.
9. **No smallest complete program.** The README goes from `Matrix.dim` straight to 108 lines of XOR; one was assembled from the module page's signatures. Fix: ten lines with `fromList`, `multiply`, `toString` and their output.
10. **README line 85, "One frame, as the program writes it when given only a file's name"**, gives no command, and `make demo` always passes `show`. `cd demo && ern build --build-root DIR plot.ern && ern run DIR/plot.erc one.ppm` works. Fix: show it.
11. **README line 124's by-hand line fails in the archive**, which carries this README: `ern run: erl: no such file or directory, which --libs-dir names`. There `ern run --load-path build examples/build/xor.erc out.txt` works. Fix: say "in a checkout".
12. **`man Ernest.Matrix` finds the page only when the `ern`'s `bin` is on `PATH`.** After `ERN=path/to/ern make install` alone: `No manual entry for Ernest.Matrix`. Fix: a clause on line 29.
13. **A `Dim` and a `Kind` cannot be read back.** `Io.show` of each is `<abstract>`, and no function gives a `Dim`'s size or a kind's name. Fix: say so, or add them.
14. **Wanted and not found.** An element read, a row or a column, a join of two matrices (a bias row is written by hand); a number added to every element (a `constant` subtracted twice to center `uniform`); negation (`-a` is refused), division, a sum or a maximum by column, and softmax, which "Each activation a network takes" (README line 23) leads one to expect; a seed for `uniform`; whether a matrix may be sent to a peer or written to a file.
15. **Sentences read twice, README.**
    - Line 7: "`F32` is the element kind's tag, and `Float` the type an element reads as", which does not say why the type carries both.
    - Line 21: "Every function that makes a matrix checks it against those sizes where it runs."
    - Line 23: "A matrix reads back as its rows, by `Matrix.toList`, as text, and as its size, its `Dim`s, its kind, its sum, its greatest and least elements and their places."
    - Line 29: "A project names it in its `package.conf` instead, by the archive's URL and the digest its `.sha256` holds, and `ern unpack` puts it under `lib/` from the archive saved there as ...".
    - Line 89: "It runs in a directory with no `package.conf`, so that Ernest builds it against the installation's packages, into which you enter both libraries."
    - Line 102: "A test or an example that runs `ern` by its name then runs that one, if the file is called `ern`."
    - Lines 108 to 114, the comment on `make test`, above all "any command whose description stands without its #" and "any Ernest block of the README that no module holds".
    - Line 124: "`lib/` holds the packages `package.conf` names, and it names none."
    - Line 126: "leaves the archives, a link under `lib/` and what tonyrog/matrix's own `make` built".
    - Line 132: "`tools/` holds the checker of the documents, and `make test` runs both." Both what?
    - Line 136: "has no license yet"; the archive carries compiled code under no license text.
16. **Sentences read twice, module page.** "A run puts tonyrog/matrix's `ebin` on the load path": is that done for me, or must I? `dim`: "named by the type of `name`, the dimension name", and "A program gives each dimension name one size: two `Dim`s of one name may hold different sizes", whose first half reads as a fact the second denies. `constant`: "a matrix of its own". `softplus`: "so that reading the answer faults, as `toList` says". The fault "row 1 has 2 elements where its Dim is 3": whose Dim?

### Ernest's, not the library's

17. **`ern run` does not end at a termination while a foreign call runs**, and other processes stop with it (finding 2: 22 s late, or never; 24 schedulers idle). Guide §9.2 says "`ern run` ends by the signal". Ask: the guide's §8 says what a long foreign call holds, or the runtime keeps the signal and the other schedulers alive.
18. **`-a` on a matrix says "`-` is not defined on Matrix.Matrix(Row, Col, Matrix.I8, Int)"**, while `a - b` is defined on that very type. Ask: name negation and the `negate` member.
19. **`ern install: matrix 0.1.0 does not build, and matrix 0.1.0 stays`** reads as a contradiction when both versions are equal. Ask: "the installed matrix 0.1.0 stays".
20. **`ern format --check classify.ern` prints only `classify.ern`**, understood from guide §9.1 alone. Ask: a word such as "not laid out".
21. **Silent page:** guide §6.3 says "Running out of memory is no fault: the host ends the whole program", yet a foreign function's failed allocation arrives as a fault `badarg`. In §0 to §3, §6.1 to §6.3, §7 and §9, nothing says a package's foreign call may hold the scheduler.
22. **Where the language made the programs harder, with counts.**
    - The fourth type parameter repeats the third: `Matrix.F32, Float` at every annotation, 5 in `examples/xor.ern`, 3 and an alias in `demo/plot.ern`; a parameterized alias cured it, `type alias M(rows, cols) = Matrix.Matrix(rows, cols, Matrix.F64, Float)`.
    - A dimension is two declarations and three names: 4 pairs in xor, 3 in the demo, 4 in a classifier; the size is not in the type.
    - The kind is a value at every making call as well as a type: `Matrix.float32` at 4 sites in xor, `Matrix.float64` at 6 in the classifier.
    - Six operators, none for the matrix product: xor has 6 `multiply` and 3 `transpose` calls.
    - A library cannot give its abstract type a `show` or an equality short of deriving: 52 comparisons through `Matrix.toList` in two test programs.
    - A string hole takes a name only, so `Io.show(x)` is bound first: 4 bindings, 1 in xor; the compiler's help for a matrix in a hole names `Matrix.toString`, which was welcome.

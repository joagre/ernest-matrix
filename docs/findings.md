# Findings

The release review of 0.4.0, on `a4a7dc5`: K, the cold reader, alone, over the README, the module page, `examples/` and the release's section of `CHANGES.md`, as for a minor release before the library is recommended to others. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- K1. `VERSION` says 0.3.0 beside the note's 0.4.0, and the README's `package.conf` example names 0.3.0 and `"ernest": "0.15.0"`. The release sets `VERSION` and writes the example for 0.4.0, its URL and `"ernest": "0.16.0"`.
- K2. The page promises a fault or a segmentation fault for a matrix too large for the host, where `constant` of 1,073,741,824 squared in `int64`, 2^63 bytes, answers at once a matrix the host never allocated, whose `maximum` runs without end. Design §5 and the page narrow their promise to it; the known issue and `matrix_bugs.md` 8 gain the case.
- K3. `make format` under an older `ern` lays the modules out in its own layout and passes. The template's Makefile: sent to the template's session.
- K4. The README's `ern install matrix-<version>.tar.gz` gives no `sha256sum -c`, where Epx's has one. Matrix's sentence: it checks the archive first.
- K5. The demo's command block runs in two directories without saying so. Matrix's block: each comment says where its line runs.
- K6. The note never says whether a program of 0.3.0 changes. The release's opening paragraph says it.
- K7. `CHANGES.md`'s opening paragraph is written for the repository. Dropped: the release on GitHub carries the release's section alone.
- K8. The README writes `multiply`'s type with type variables of its own, where the page writes `rows`, `inner`, `cols`, `elem` and `scalar`. Matrix's line: it quotes the page's.
- K9. Wants: a `Dim`'s size, a seed for `uniform`, and an element, row or column read. A `Dim`'s size is dropped as at 0.2.0, since `size` answers the counts; the seed and the reads are known issues. "which no program seeds" is reworded in design §5 and the page.
- K10. A run at a checkout's top without `--libs-dir erl` meets an opaque report of `bad_name`. Dropped: the known issue *A run by hand* states it, and the README's line run by hand names `--libs-dir erl`.
- K11. The README's table does not mark `make release` "in a checkout". The template's line: sent to the template's session.
- K12. The first `make` prints two `export_all` warnings from tonyrog/matrix. Matrix's sentence: *Building* says they are tonyrog/matrix's own.
- K13. Read twice: "for the release the page names". The template's sentence: sent to the template's session.
- K14. Read twice: "names each dimension as a type of its own of one value". Rewritten.
- K15. Read twice: "each function that makes a matrix checks the matrix against the `Dim`s it is given". Rewritten.
- K16. Read twice: "enters Matrix into the installation of the `ern` that runs, where a program started outside a package finds it". Rewritten, with K4.
- K17. Read twice: the NIF paragraph's "unpacks and builds without a word" beside "The host warns". The template's paragraph: sent to the template's session.
- K18. Read twice: "and both libraries are entered there first". Rewritten.
- K19. Read twice: "reads no event, its close button among them, so it closes when the program ends". Rewritten.
- K20. Read twice: "An older `ern` from 0.14.0 on stops at `ern unpack`". The template's sentence: sent to the template's session.
- K21. Read twice: "its NIF among it". Rewritten.
- K22. Read twice, the page: "other processes of the node may stall, one waiting on a timer among them". Rewritten.
- K23. Read twice, the page: "`size` answers a matrix's counts, which compare". Rewritten.
- K24. Read twice, the page: "Two `Dim`s of one name that hold different sizes let that happen". Rewritten.
- K25. Read twice, the page: "which no program seeds". Rewritten, with K9.
- K26. Read twice, the note: "A checkout that 0.3.0's `make install` under `sudo` left with root's `ebin/` and `priv/` is mended once by removing both as root". Rewritten.
- K27. Ernest's: the host's raw warning where a NIF does not load. Dropped: Ernest's 113, whose verdict is agreed with.
- K28. Ernest's: `List.flatten` and `List.concat` are refused as unknown names with no help, and `List`'s page does not say that `flatMap` with the identity joins a list of lists. A line of `language_feedback.md`.
- K29. Ernest's: a call in a string's hole is refused. Dropped: report §2.5 decides it.
- K30. Ernest's: `ern` 0.16.0 builds a root package whose manifest names an earlier release than a package it names is written for, without a word. A line of `language_feedback.md`.
- K31. Ernest's: the refusal of a `Kind` sent to a peer names `Foreign.Term`, where a matrix's names a type Matrix keeps private. Dropped: design §3 and the page say that a kind holds a foreign term.
- K32. Ernest's: an older `ern` refuses `use` in the demo as a token it does not expect. Dropped: a release cannot know a later one's syntax, and the README says where an older `ern` stops `make demo`.

## K's list

K's report as handed back, on `a4a7dc5`, with its own numbering: its defects 1 to 3 are K1 to K3 above, its clarity 4 to 12 are K4 to K12, its sentences read twice are K13 to K26 in its order, and its Ernest's E1 to E6 are K27 to K32.

### Defects of the library

1. **The version does not follow the note, and the README's `package.conf` example names the old release.** `VERSION` says `0.3.0`; CHANGES.md line 5 says `## 0.4.0, unreleased`; README.md lines 92–98 say `"ernest": "0.15.0"`, `"version": "0.3.0"`, `.../v0.3.0/matrix-0.3.0.tar.gz`. At this commit, `make release` writes `build/matrix-0.3.0.tar.gz`, with digest `b21b9a68…`, and `make install` reports `ern install stage/matrix-0.3.0`. The published v0.3.0 archive, downloaded and checked against its `.sha256`, has digest `cb15e5e7…`: two different archives carry one name, which the guide's §9.6 forbids. The README's example names the published 0.3.0, which builds and runs on ern 0.16.0, so a reader of the 0.4.0 README who copies it gets 0.3.0, and its `"ernest": "0.15.0"` stands on the page that says Matrix needs 0.16.0. Shown by: `make release; cat build/*.sha256`. Fix: move `VERSION` to 0.4.0 and the example to 0.4.0, v0.4.0 and `"ernest": "0.16.0"`, unless the release step already does both.
2. **Very large matrices neither fault nor crash, as the page says they do.** The module page's intro ("A matrix the host cannot allocate faults … At some sizes from 2^61 bytes on, the node ends in a segmentation fault instead") and `constant` ("A matrix too large for the host faults"). The promise holds at 10 GB: `constant` and `uniform` of 100000 by 100000 fault with `matrix:copy/1 raised error:badarg`.
   - `Matrix.constant(1, Matrix.dim(1073741824, N), Matrix.dim(1073741824, M), Matrix.int64)`, 2^63 bytes, never returns, spinning at 100% CPU with about 100 MB resident and ignoring SIGTERM, until `kill -9`.
   - `Matrix.constant(1, Matrix.dim(4294967295, N), Matrix.dim(4294967295, M), Matrix.int64)` answers at once, with or without a memory cap; `Matrix.size` reads `#(4294967295, 4294967295)`, and `Matrix.sum` of it spins for over 3 minutes and ignores SIGTERM.
   - No first user meets this. Fix: fault where rows × columns × element size passes a bound, or narrow the page to say the call may hang or answer a matrix it cannot hold.
3. **`make format` with an older ern rewrites the checkout and passes.** README line 185. With ern 0.15.0 or 0.14.0 first on `PATH`, `make format` exits 0 and rewrites `src/matrix.ern` in the older layout, a lambda's indentation near line 1771, and `make test` on 0.16.0 then fails its layout check, where every other target refuses such an ern with a line naming both releases. The README describes it, so the claim holds; the behavior is still one a user does not want. Shown by: `PATH=…/ernest-0.15.0-matrix/bin:$PATH make format; git diff --stat`. Fix: `make format` checks the release first, as the build targets do.

### Clarity

4. README line 86 says to `ern install matrix-<version>.tar.gz` "with an archive from the releases" and never says to check it against its `.sha256`, where line 168 tells the reader to check Epx's "since `ern install` checks no digest". Fix: give Matrix's own archive the same `sha256sum -c` step.
5. README lines 170–175: the demo's command block mixes two directories. `make install` and `make demo` run in the checkout, `sha256sum -c` and `ern install epx-0.7.0.tar.gz` where the files were saved; copied as written in the checkout, the second line fails. Fix: write the download path, or add a `cd`.
6. CHANGES.md 0.4.0 never says whether a 0.3.0 program changes, where 0.3.0's note did ("a program of 0.2.0 that moves to 0.3.0 names its archive and changes nothing else"). The module pages of 0.3.0 and of this commit differ only in "Generated by ern 0.15.0/0.16.0". Fix: add that line for 0.3.0 to 0.4.0, and that the project's `ern` must be 0.16.0.
7. CHANGES.md line 3 is written for maintainers, the release step and `docs/release.md`, yet it is the first thing a user reads. Fix: a user-facing sentence, the process left to `docs/release.md`.
8. README line 12: `Matrix.multiply : (Matrix(m, k, e, s), …)` uses other type variables than the module page and the compiler's messages, `(Matrix.Matrix(rows, inner, elem, scalar), Matrix.Matrix(inner, cols, elem, scalar)) -> …`. Fix: quote the compiler's signature.
9. Wanted and could not find: a way to read a `Dim`'s size, since `size` takes a matrix and the `Dim` page only points to it; a way to seed `uniform`, which differs on every run (`|0.20 0.85 0.23 0.02|` and `|0.97 0.75 0.84 0.24|`), and whose page's "which no program seeds" reads as "deterministic" or as "cannot be seeded" (fix: "differs from run to run; no program can seed it"); and reading one element, a row or a column without `toList`.
10. A run without `--libs-dir erl` in a checkout gets an opaque OTP report, `The on_load function for module matrix returned: {function_clause,[{filename,join,[{error,bad_name},"matrix_nif"]…`, then `matrix's on_load function failed`. README line 206 gives the right command, but the failure does not point back to it. Fix: a line in the README saying what that message means.
11. README line 197: `make release` is not marked "in a checkout", though `make test` and `make demo` are; in an unpacked archive it refuses with a clear line. Fix: add "in a checkout:".
12. The first `make` prints two `export_all flag enabled` warnings from tonyrog/matrix, which the README does not mention. Fix: one clause saying they are expected.

### Sentences read twice

- README L7: "for the release the page names".
- README L15: "names each dimension as a type of its own of one value".
- README L23: "each function that makes a matrix checks the matrix against the `Dim`s it is given".
- README L86: "enters Matrix into the installation of the `ern` that runs, where a program started outside a package finds it".
- README L108: "On any other machine the archive unpacks and builds without a word. The host warns that the NIF did not load", which on first read contradict each other.
- README L168: "and both libraries are entered there first".
- README L177: "reads no event, its close button among them, so it closes when the program ends".
- README L185: "An older `ern` from 0.14.0 on stops at `ern unpack`".
- README L206: "its NIF among it".
- Module page, intro: "other processes of the node may stall, one waiting on a timer among them".
- Module page, `Dim`: "`size` answers a matrix's counts, which compare".
- Module page, `multiply`: "Two `Dim`s of one name that hold different sizes let that happen".
- Module page, `uniform`: "which no program seeds".
- CHANGES item 3: "A checkout that 0.3.0's `make install` under `sudo` left with root's `ebin/` and `priv/` is mended once by removing both as root".

### Ernest's, not the library's

- E1. When a NIF fails to load, the host passes OTP's raw `=WARNING REPORT====` with Erlang terms. Guide §9.6 says "the host says why it could not load the C", and the `{error,bad_name}` case says nothing a user can act on. Ask: an Ernest-worded line naming the library and the reason.
- E2. `List` has no `flatten` or `concat`. Both guesses were refused with `unknown name`, and K wrote `List.flatMap(rows, fn(r) = r)`.
- E3. `"\{Matrix.size(p)}"` is refused, `[malformed-hole]`, so a call is bound before it is interpolated. The help is clear; it is friction.
- E4. ern 0.16.0 accepts without a word a root manifest saying `"ernest": "0.15.0"` that names a package written for 0.16.0. Only an older ern catches it, at `ern build`, with a clear line.
- E5. The node-bound message for `Matrix.Kind` names `Foreign.Term` with no "which Matrix keeps private", which the message for `Matrix.Matrix` (`Matrix.HostMatrix`) has. That leaks the representation.
- E6. An ern before 0.16.0 meets `use` in `demo/plot.ern` as a parse error that does not hint at a release. The README covers it.

### Tried and held

- `make`, `make test` (54 and 58 cases) and `make examples`, whose `first.txt` and `xor.txt` match the README; the README's quote of `first.ern`, byte for byte, the XOR quote, and the swapped transpose's refusal, exactly.
- `make doc` and `man -M build/man`; `make install`, `make uninstall`, and `man Ernest.Matrix` with ern's `bin` on `PATH`.
- A copy of `first.ern` built and run outside the checkout, its usage line (status 2) and a write failure (status 1) among it; `ern install` from the archive; a project naming the archive, whose `ern unpack` names the URL and the place, then checks the digest, unpacks, builds and runs; the checkout linked as `lib/matrix`.
- The unpacked archive's `make`, `make examples`, line run by hand without `--libs-dir`, `make format` and `man -M docs/man`, and its `make test`, `make release` and `make demo` refusing with clear lines; the line run by hand with `--libs-dir erl` in a checkout.
- Older erns: 0.15.0 and 0.14.0 stopping at `ern unpack` and 0.13.0 at `ern build`, each naming both releases; `make demo` stopping at the check of the layout on `use`; `ERN=` over `PATH`.
- The note's items 1 to 7: the third where it could be tried, the fourth in a `git archive` copy and a clone without `--recursive`, the fifth with a git that fails, and the sixth and seventh with Epx 0.7.0 checked, installed, and the demo's frame of 1280 by 960 written.
- `make release` refusing an uncommitted change, `make clean` as the README says, and the NIF needing at most `GLIBC_2.14`.
- Every quoted fault cause of `dim`, `fromList`, `constant`, `scale`, `multiply` and `+`; `int8` wrapping; `float32`'s 0.1; `toString`'s `-0.00`; the reads of a matrix; `Io.show`, `==` and the compile-time refusals.
- A matrix sent within the node, `Peer.compute` refusing a matrix and a kind and taking a `Dim`; `softplus` of 800 read; SIGTERM during a product of 3000 squared ending the node once the call returned; and a linear regression of K's own.

Not tried: the `sudo` steps, the demo's window and its Enter, other machines, an ern before 0.11.0, the refusal of an ern not released, and the site's link.

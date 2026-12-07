# Findings

The release review of 0.1.0, on `6f9a289`: K, the cold reader, alone, as `full_review.md` has it for a release before the library is recommended to others. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- K1. An unannotated `Dim` lets a product that does not fit build and fault at run time, where the README promises it is refused.
- K2. A long host call holds its scheduler: other processes stall and the run answers no SIGTERM until it ends.
- K3. Sizes whose byte count reaches 2^63 crash the VM or make a false matrix, below the known issue's bound of 2^64.
- K4. `softplus` of an element from 710 up is infinite, and the module page does not say so.
- K5. The module page's `toString` does not say it faults on an infinite element.
- K6. `VERSION` is 0.0.0 on the commit that decides the release.
- K7. The archive carries `ebin/.gitignore`, and its README links `demo/plot.ern`, which it does not carry.
- K8. The README never says how a program of one's own takes the library.
- K9. The README sends a user to the design for the functions, not to the module page.
- K10. The README writes `Matrix.F32, Float` without saying why a kind is written twice.
- K11. The README says a program names each dimension once and shows only the type, not the annotated `let`.
- K12. The README gives `--libs-dir erl` but not the whole line that runs an example by hand.
- K13. The README does not say what a machine other than x86-64 meets, or that the archive's NIF is a Linux x86-64 binary.
- K14. The README's paragraph on what `make test` refuses in comments is the maintainer's, in the user's page.
- K15. A host's `badarg` on an infinite element or a matrix it cannot allocate reads as Erlang to a user of Ernest.
- K16. The module page is silent on `multiply` wrapping, `toString`'s `-0.00`, `Io.show`'s `<abstract>` and how to compare two matrices; and wants: a `Dim`'s size, an element, a row or column, broadcasting a column, joining, `-a`, a seed, and more.
- K17. Ernest's: a module's top-level `let` of a `Dim` builds polymorphic where the shell refuses it.
- K18. Ernest's: no type alias; the whole matrix type is written 5 to 10 times a program.
- K19. Ernest's: a name with no value takes a constructor over `Never` and an annotated `let`.
- K20. Ernest's: `ern run` writes nothing when the VM dies of a signal, and does not end on SIGTERM during a foreign call.
- K21. Ernest's: a fault's trace shows the host's frames as Erlang names them, and a foreign raise reads `raised error:badarg`.

## K's list

K built and ran every README target from a clone of 6f9a289 with the project's ern 0.13.0, all exit 0, and used the library installed, as a named package with the archive's digest, and installed from the archive; its own programs include every function once, twelve the compiler refuses with clear messages, the page's faults and edges, and a three-class network with biases of 114 lines that built on the first try and learned. Not run: Enter in the demo's window, an earlier ern, the sudo installs, another machine, any network link.

1. Defect. README lines 5 and 13 promise that a product of matrices that do not fit is refused before it runs. With `let two = Matrix.dim(2)` and `let three = Matrix.dim(3)` unannotated, `Matrix.multiply(a, a)` of a 2 by 3 builds with status 0 and faults at run time, `the left matrix has 3 columns where the right has 2 rows`; Dims made in place, or by one `fn size(count) : Matrix.Dim(n)`, do the same. The README never shows the annotated `let`; only the module page does, and neither says what its absence costs. Fix: narrow the promise to programs whose every `Dim` is annotated with its name, and show that line.

2. Defect. The module page's `multiply` and the README are silent on a long call. A process ticking every 500 ms went silent for 5.8 s while the entry process multiplied two 2500 by 2500 `float64` matrices, and `timeout -k 60 2 ern run ... large.erc 3000` was not answered at 2 s; the run ended at 10.0 s with its result. Fix: say a call runs to its end on its caller's scheduler, or run the host calls on a dirty scheduler.

3. Defect. `dim` bounds a size to 4,294,967,295 and nothing bounds the product. `uniform` of 1073741824 by 1073741824, of 2147483648 by 536870912, `float32` of 2147483648 by 2147483648, `transpose` in `int8` of 4294967295 by 4294967295, and `identity` of a huge Dim in `int8` end with status 139, a segmentation fault; `constant` of 2147483648 by 1073741824 and in `int8` of 4294967295 by 4294967295 print `made`, status 0. `Matrix.sum` of the latter ran at full CPU over three minutes and ignored SIGTERM. Smaller requests fault with `badarg`. Fix: refuse before the call a matrix whose rows times columns times element bytes pass a stated bound, stated at `dim`.

4. Defect. The module page says `softplus` is ln(1 + e^x). Of 709.0 in `float64` it gives 709.0; of 710.0, in either float kind, reading it faults, `foreign function matrix:to_list/1 raised error:badarg`, where the true value is 710. Fix: x + ln(1 + e^-x) for large x, or the limit on the page.

5. Defect. The module page's `toList`, `sum`, `maximum` and `minimum` say they fault on an infinite element and `toString` does not; two `float32` constants of 3.0e38 added and written give `foreign function matrix:format/1 raised error:badarg`. Fix: the sentence `toList` has.

6. Defect. `VERSION` is 0.0.0: `make install` installs matrix 0.0.0 and `make release` writes `build/matrix-0.0.0.tar.gz` on the commit whose message says 0.1.0 is released now; a dependent asking for 0.1.0 would be refused. If the release step sets it later, no finding.

7. Defect. `tar tzf` of the archive lists `ebin/.gitignore`, and the archive's README links `demo/plot.ern`, which it does not carry. Fix: leave `.gitignore` out of the stage, and word the demo's link for the archive.

8. Clarity. No section says how a program of one's own takes the library: no link to Matrix's own release page, as Epx's has one, and no `ern install matrix-<version>.tar.gz` line; K took the routes from Ernest's guide §9.6. Fix: a short section with the installed route, the named-package route with the archive's URL and digest, and the least program.

9. Clarity. README line 17, "The module is built, and `docs/design.md` says what it is, function by function", sends a user to the design, while the pages a user reads appear only under *Building*; "The module is built" reads as project state. Fix: point at `make doc` and the archive's module page.

10. Clarity. README line 7 writes `Matrix.F32, Float` and never says why a kind is written twice; the module page does. Fix: a clause, the tag and the type an element reads as.

11. Clarity. README line 13, "A program names each dimension once": the program writes the name three times, in `type Sample = Sample(Never)` and `let sample : Matrix.Dim(Sample) = Matrix.dim(4)`, and the README shows only the first. Fix: show both lines.

12. Clarity. The module page's "A run puts tonyrog/matrix's `ebin` on the load path" does not say whether the user must; an installed or named package needs nothing. README line 111 names `--libs-dir erl` and not `--load-path build`, and `ern run --libs-dir erl examples/build/xor.erc out.txt` says `ern run: no module Matrix, which Xor uses, on the load path`. Fix: give the whole line with `--load-path build`.

13. Clarity. README line 111, "is compiled for x86-64 with SSE3", does not say what another machine meets, and nothing tells the archive's user that its NIF is a Linux x86-64 binary built on the releaser's machine. Fix: say both.

14. Clarity. README lines 119 to 121, on what `make test` refuses in comments and release notes, is the maintainer's page inside the user's. Fix: move it under `docs/`.

15. Clarity. `foreign function matrix:<name> raised error:badarg`, with host frames beneath, is what `to_list/1`, `format/1`, `sum/1` and `max/1` give on an infinite or NaN element, and `uniform/3` and `copy/1` on a matrix the host cannot allocate; the library's own faults read well. Fix: word the two cases in the library.

16. Clarity. Silent on the module page: `multiply` wraps on an integer kind (three products of 100 by 100 in `int8` give 48); `toString` writes a negative zero `-0.00` where `toList` reads 0.0; `Io.show` and `Io.debug` of a matrix, a Dim or a Kind write `<abstract>`; `==` is refused with no word that `toList` compares. Wanted and not found: a Dim's size or a matrix's counts as an `Int`, an element, a row or a column, a column added to every column (six products with a row of ones in 114 lines), two matrices joined, `-a`, a seed and a range for `uniform`, `leakyRelu`'s slope, `toString`'s decimals, a mean, sums by row or column, `argminByColumn`, softmax, a conversion between kinds.

17. Ernest's. At the shell, `let d = Matrix.dim(3)` is refused, its type not determined; as a module's top-level line it builds and is polymorphic (guide §3.3, report §4.6), which hides finding 1: a library cannot demand that a type variable standing only in a result be settled by its caller.

18. Ernest's. No type alias: `Matrix.Matrix(X, Y, Matrix.F64, Float)` is written whole 10 times in a program of 114 lines, 4 in one of 37 and 5 in `examples/xor.ern`; a library cannot tie `scalar` to `elem`.

19. Ernest's. A name with no value takes a constructor over `Never` and an annotated `let`: 5 pairs in one program, 4 in `examples/xor.ern`, 3 in another.

20. Ernest's. `ern run` writes nothing when the VM dies of signal 11, status 139 and the shell's "Segmentation fault" alone, and does not end on SIGTERM while a foreign call runs, 10 s late in finding 2, never in finding 3.

21. Ernest's. A fault's trace shows the host's frames as Erlang names them, and a foreign raise is worded `raised error:badarg`, which says nothing to a reader who knows Ernest from its guide.

Nothing in the installed guide or report was opaque; §9.6 answered every packaging question the README left open.

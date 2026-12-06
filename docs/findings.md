# Findings

The design read of 2026-12-06, before any code: one reader, R, on Fable, over `docs/design.md` at `336cb76` against Ernest 0.13.0's installed report and style guide, tonyrog/matrix at `49bf2ce` and `epx_random_3d_plot.erl`, its scratch programs under the session's scratchpad. The session reran R1, R2, R4 and R5 and found each as R says. A line stands here until it is done, dropped or planned; R's whole list is below the lines.

## The lines

- **R1**, `multiply` on an unsigned kind crashes the VM: done by the user's decision, the four unsigned kinds left out until tonyrog/matrix fixes report 5 (§3).
- **R2**, `multiply` over `constant/4`'s view reads outside its storage: done by a sentence, `constant` over `constant/4` and `copy/1`; report 6.
- **R3**, a range check cannot be written over a kind that holds only the atom: done by a sentence, a kind holds its atom, its name and its check of an element (§3).
- **R4**, `row` answers the host's negative zero: done by a sentence, §7 states the zero as it reaches the program, since reading each kind at its own type would need the kind at `row` and would write around Ernest's defect, R26.
- **R5**, no upper bound on a size: done by a sentence, `dim` faults above 4,294,967,295, and an allocation the host refuses is stated; reports 7 and 8, and a known issue for the overflow.
- **R6**, §1's table names too little for `row` and `toString`: done by a sentence.
- **R7**, §1 claims more than a name holds: done by a sentence; a377906 had stated the hole and the size checks.
- **R8**, `fromList`'s order of faults and its causes at 1: done by a sentence.
- **R9**, a NIF that does not load: done by a sentence.
- **R10**, the NIFs run on a normal scheduler: done by a sentence.
- **R11**, the range cause names no element nor place: done by a sentence.
- **R12**, the camera beside every point: dropped, the product by a row of ones, sound once R2 is done, writes it, and the 3D item says so.
- **R13**, nine kinds unused: decision 2 keeps the signed and float ones, and the unsigned ones went with R1.
- **R14**, every function used: nothing to do.
- **R15**, `times` beside `multiply`: done by the user's decision, `multiplyElementwise`.
- **R16**, `+` and `-` as members: done by the user's decision, the members in place of `add` and `subtract`.
- **R17**, `constant`'s value last: done by a sentence, `constant(value, rows, cols, kind)`.
- **R18**, `row` faults where shape rule 4 answers `Optional`: the user's decision, *Reading rows*.
- **R19**, §6's type variables: done by a sentence, the declaration's names and `inner`.
- **R20**, `size` an `Int` and a `Dim`: done by a sentence, `identity(dimension, kind)`; `rows`, `cols` and `elem` are decision 1's.
- **R21**, `uniform` and `sigmoidPrime`: dropped, tonyrog/matrix's words, which shape rule 10 keeps.
- **R22**, the type as a program spells it: done by a sentence (§2).
- **R23**, the tags missing from §2's block: done by a sentence.
- **R24**, §4's example mixes spellings: done by a sentence.
- **R25**, three words for one number: done by a sentence, a dimension's size.
- **R26**, a negative zero enters through a type variable against report §3.1: Ernest's 67.
- **R27**, no return checked at the type a variable stands for: with R26, whose issue asks it.
- **R28**, report §12.3 does not say what follows `raised`: Ernest's 68.
- **R29**, nothing ties a phantom to a value: dropped, Ernest's session's view and the log's *One name, two sizes*.
- **R30**, report §3.11 silent on a phantom foreign argument: Ernest's 69.
- **R31**, `Foreign` has no conversion from a character list or an atom: dropped, a `foreign fn` over the host's own conversion is the one door (report §4.7), and a kind holds its name.
- **R32**, the refusal of a misplaced transpose reads well: nothing to do.

## R's list

Review of `docs/design.md` at 336cb76. Commit a377906 landed while R read; R7 says what it answers and what remains. R is the scratch root, `R/p1/matrix.ern` the design's module as R built it, and `ERL` stands for `erl -noshell -pa erl/matrix/ebin -eval`.

### Defects

1. **§3 table and §6 `multiply`: `multiply` on any unsigned kind ends the VM.** `c_src/matrix_multiply.i:55-61` fills the function tables for INT8..INT64 and FLOAT32/64 only, so `uint8`..`uint64` call a null pointer. `ERL 'A = matrix:from_list([[2]],uint8), matrix:multiply(A,A), halt().'` exits 139, for all four unsigned kinds. `add`, `subtract`, `times`, `transpose_data`, `row` and `format` are right on unsigned kinds. `docs/matrix_bugs.md` lacks it, and its "None blocks a function of the library" is false. Fix: report 5, and either `multiply` refuses an unsigned kind before the call, or the four unsigned kinds wait for tonyrog/matrix's fix.
2. **§5 `constant` and §6 `multiply`: `multiply` with a `constant` operand reads outside its storage.** `constant/4` answers a record holding one element as a binary with all strides 0 (`matrix.erl:336-339`); `multiply/2`'s vector path ignores the strides. Over 400 calls of `multiply(W, constant(2,2,float32,1.0))` it was wrong in 21 to 335, for float32, float64 and int32, in either position. The port of `matrix:rep(1, M, CameraVec)` as `multiply(camera, constant(...))` faulted in 1 of 6 runs. The same record makes two §2 sentences false: two equal constants are `==`, and `Io.show` writes `{matrix,11,<<0,0,192,63>>,2,3,0,0,0,0,true}`. Fix: `constant` over `constant/4` then `copy/1`, 0 wrong of 400 and `==` false.
3. **§3 "It holds tonyrog/matrix's atom": the range check cannot be written over a kind that holds only the atom.** The element is of the type variable `scalar`, and Ernest refuses to compare it with a bound, "expected s, found Int". The kind holds its bounds as `scalar`, and every generic function then needs `s.compare`, or it holds its check, `(scalar) -> Bool`, and has no `==`. Either way it also holds its name, since `Foreign.toString` of an atom is `None`.
4. **§7 `row`: `row` answers the host's negative zero, which Ernest says a program never holds.** `row`'s result is `List(s)`, and a return at a type variable is not checked (report §8.4). `times(constant(-1.0), constant(0.0))` then `row` gives a value whose `Io.show` is `0.0` and whose `== 0.0` is `false`; `toString` writes `|-0.00|`. Rotation products make such zeros readily.
5. **§4 "A size is at least 1": no upper bound, and three outcomes above the host's.** `constant(dim(4294967297), two, ...)` is a 1 by 2 matrix, the size kept modulo 2^32 silently; `uniform` and `identity` beyond 2^32 − 1, or beyond what the host allocates, fault `raised error:badarg`; `matrix:identity(2147483648,2147483648,float64)` exits 139, the byte count overflowing in `alloc_matrix_resource`. Fix: `dim` faults above a stated bound, §5 states the host's refusal, and the overflow is a known issue.
6. **§1's table and "The differences closed are" are not whole.** `row`'s cause needs `size/1`; `format/1` answers a deep list of characters, so `toString` needs a conversion, `erlang:iolist_to_binary/1`; `row/2` takes the index first and answers a one-row matrix, whose `to_list/1` is `[[...]]`.
7. **§1 "so that a program whose matrices do not fit is refused before it runs" over-claims: a name does not hold a size.** a377906 states the hole and checks sizes; §1's sentence remains, and §1 still calls the four functions with a check `foreign fn`s by implication.

### Silence

8. **§5 `fromList`: which fault comes when several apply is unstated,** and the texts at 1 read `the list has 1 rows`.
9. **§1: only the missing `ebin` is stated;** a NIF that does not load gives `matrix's on_load function failed` (report §12.3).
10. **§6: a call runs to its end on its scheduler.** The NIFs are not dirty (`matrix_nif.c:393-398`), so a large `multiply` holds other processes.
11. **§3 "an element is outside int8's range"** names neither the element nor its place.

### Sizing

12. **The camera beside every point** has no function: the product by a row of ones, once `constant` is sound, or a `rep`-like function.
13. **Nine of the ten kinds are used by neither example;** both use `float32` alone.
14. **Every function is used.** `R/p1/xor.ern` learns XOR (0.01, 0.99, 0.99, 0.01) over `fromList`, `uniform`, `constant`, `add`, `subtract`, `times`, `multiply`, `transpose`, `sigmoid`, `sigmoidPrime` and `toString`; the 3D port adds `identity`, `row` and `dim`.

### Names and shapes

15. **`times` beside `multiply` (shape rule 10, principle 1).** On square matrices both type-check: `Matrix.times(rotation, transform)` on 4 by 4 transforms is the element-wise product, silently.
16. **`add`, `subtract` against report §4.8.** `export foreign fn Matrix.+` on the foreign type builds, and `a + a - a` runs with the names checked. `*` cannot be the matrix product, since a member is `(T, T) -> R`.
17. **`constant(rows, cols, kind, value)` (shape rule 1):** `List.repeat(value, count)` and `fromList(list, ...)` put the data first.
18. **`row` faults on an index outside (shape rule 4):** `List.get` answers `None` there.
19. **Type variables `m, k, n, e, s, r, c` in §6:** the style guide gives `e` to an effect, `m` to a mailbox and `k` to a map's key.
20. **`size` is an `Int` in `dim(size)` and a `Dim` in `identity(size, kind)`;** `cols` and `elem` are abbreviations.
21. **`uniform` draws, and asks a verb; `sigmoidPrime`'s "Prime" is the host's word.** Low.
22. **Shape rule 7:** outside the module the type reads `Matrix.Matrix(Four, Points, Matrix.F32, Float)`; show it once.

### Clarity

23. **§2's block omits the ten tags,** each `export foreign type`.
24. **§4's example mixes spellings.**
25. **Three words for one number:** a dimension, a dimension's size, a dimension of the size; and `identity` takes one `Dim`, not one for each dimension.

### Ernest's own

26. **Report §3.1 against §8.4: a negative zero enters through a type variable.** Through `List(Float)` it is `0.0`; through `List(a)` at `Float`, `== 0.0` is false, `compare` is `Equal`, and its bits are `<<128,0,...>>`.
27. **No return is checked at the type a variable stands for at the call,** so a foreign container's read is unchecked, or needs one function per scalar.
28. **Report §12.3 writes the cause as `foreign function m:f/n raised ...`** and never says what follows `raised`: the host's class and reason, `raised error:badarg`.
29. **Nothing ties a phantom parameter to a value.**
30. **Report §3.11 does not say whether a declared type holds a foreign type that is only a phantom argument.** `Dim(Feature)` captured by a `Peer.spawn` builds.
31. **`Foreign` has no conversion from a host character list to `String`, nor from an atom to its text.**
32. The refusal of a misplaced transpose reads well: "expected Matrix.Matrix(Hidden, n, Matrix.F32, Float), found Matrix.Matrix(Input, Hidden, Matrix.F32, Float) ... the types differ at Hidden and Input".

### Found true

Every function on the signed and float kinds matched a reference over 300 random shapes; the 3D shapes are right in float32 and float64; integer wrap, each kind's extremes, 0.1 as 0.10000000149011612, `uniform`'s range, `toString`'s text and the three stated causes are as the design says; the two holes of §4 behave as stated.

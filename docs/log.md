# Decisions

The dated rationale for the design and the plan, newest last, and what was rejected. Never normative: the design says what the program is, and the plan what is built when. An entry says what was decided, the principle of the report's §0 that decided it, and what would change it.

## Begun from the template

*2026-12-06.* The repository was begun from `ernest-template` at its tag `v0.13.5`, by *Use this template*, whose files `CLAUDE.md` calls the template's are refreshed from there, as it says. The way of working is the template's; a change to it goes to the template first. It is a library, `Matrix`, so the launcher, *Running* and `make run` went. It builds against `ern 0.13.0`, installed from Ernest's archive.

Two of the template's steps are not done here. The pictures under `assets/` stay the template's until the 3D example draws a frame to make them from, and the social preview is a setting of the repository on GitHub, which the user uploads. Private vulnerability reporting, the other, the user turned on the same day by `gh api -X PUT`, and it reads back as enabled.

## Why a typed matrix library

*2026-12-06.* Begun on the user's word, carried by Ernest's session. Tony Rogvall, Ernest's first user, wrote tonyrog/matrix and an untyped Ernest package over it; this library shows how a typed one reads, and replaces the untyped one on that machine, with its author's agreement.

At a prompt over the untyped package, on a development build before 0.13.0, one matrix took five inputs: a module not loaded, a constructor written unqualified, then with empty parentheses, and the matrix printed as `<foreign>`. Subtypes of `Int`, ranges, machine types and dimensions as numbers in the type were asked for after it. Ernest takes none of them: its types are Hindley-Milner's. Phantom parameters give the checks wanted, a matrix's element kind and its dimensions by name; the machine widths live in the data, and the SIMD stays in the NIF. Principle 5: no concept is added to the language for one library.

tonyrog/matrix has no license yet. Its author has given permission to go ahead and will add one; the README says so where it names third-party code, and `THIRD_PARTY_LICENSES` comes with the license.

## The design decided

*2026-12-06.* Decided with the user before this repository's session began, and written into `design.md` here. What would change each is named after it.

1. The type is a foreign type, `Matrix(rows, cols, elem, scalar)`: two dimension names, the element kind, and the Ernest type an element reads as. Principle 3, a rule the type decides is checked when the program is compiled; principle 5, the four parameters are Hindley-Milner's own. A type-level number in Ernest would change it, and none is planned.
2. The element kinds are scalars: `int8` to `int64` and `uint8` to `uint64` read as `Int`, `float32` and `float64` as `Float`, each a value of an abstract `Kind(elem, scalar)` holding the host's atom, its tag a foreign type no value has. Vector elements, `int128` and `float16` wait for a program that needs them. Principle 5.
3. A program names each dimension once, an abstract `Dim(n)` made by `dim(size)` and annotated, and every function that makes a matrix takes `Dim`s and checks its data against them where it runs. Principle 3: a size is a value, so it is checked when it is given, and its name is a type, so its use is checked when compiled.
4. No mutation: every function answers a new matrix. tonyrog/matrix's destructive forms and its views are left out, and `transpose` copies. Principle 1: the reader of Ernest predicts values. A program that needs a `set` would bring one answering `Unit`.
5. An index counts from 0, as Ernest's lists and strings do; the + 1 to tonyrog/matrix's stays inside the library. Principle 1.
6. A matrix as text is a function over `matrix:format/1`, since `Io.show` writes a foreign value as the host's term, here `{matrix_t,11,#Ref<...>}`, seen from a scratch program. It is named `toString`, by shape rule 3 of Appendix E.0.
7. The library is sized by its two examples, and holds nothing they do not use. Principle 5.

Where the decisions were silent, the design took these, each the user's to overturn. Decision 3 writes `mul`; the design names it `multiply`, tonyrog/matrix's own word, since the style guide admits no abbreviation a reader must guess. An element outside its kind's range faults where it is given, since tonyrog/matrix masks it silently (*What tonyrog/matrix does at its edges*): the report's §0, a host outcome that would be silent is met by a check. §6's arithmetic on an integer kind wraps, and the design states it, since a check after each SIMD operation would cost the operation again; the kind is the machine width the program chose. `sigmoidPrime` takes the matrix alone and answers σ(x)(1 − σ(x)), since `matrix:sigmoid_prime/2` reads only its second argument, the sigmoid's output, and a second argument that must be the first's sigmoid is a mistake waiting: principle 1. `uniform` and the sigmoids take a float kind alone, by the scalar in their type.

The integer kinds are used by neither example, which decision 7 would leave out; decision 2 names them, and they are in.

## tonyrog/matrix as a submodule

*2026-12-06.* tonyrog/matrix is a read-only submodule under `erl/matrix`, pinned at `49bf2ce`, the head of its `master`, and built by its own `make`, as ernest-epx holds epx; `ERL_DEPS` names it and `ERL_PRIV` its NIF, `matrix_nif.so`, the one file of its `priv/` it loads. Principle 2: the host's own way to bring in Erlang. Its NIF is compiled with `-msse3`, so for x86-64. Tried before being written: a scratch program declared the foreign type with its four parameters, made two matrices with `matrix:from_list/2`, multiplied them through the NIF and printed the product by `matrix:format/1`.

## What tonyrog/matrix does at its edges

*2026-12-06.* Run from an Erlang shell over the submodule's build, before the design was written, so that the design states each edge. A size below 1 is refused by a `function_clause`, and two matrices of different sizes by `badarg`: no broadcasting. Two kinds mixed answer the wider, `float32` and `float64` a `float64`. `sigmoid` of an integer kind rounds to an integer.

The silent ones. `int8` 100 + 100 is −56; `from_list` of 300 and −1 for `uint8` stores 44 and 255; 2⁶³ for `int64` stores −2⁶³; a float beyond `float32`'s range is stored infinite, and reading it raises `badarg`. A float for an integer kind raises `badarg`.

A transposed matrix is a view, a record whose storage is its source's read by columns. Arithmetic over it reads the wrong memory: `add(T, T)` of a 2 by 3 matrix's transpose answers −7.5e16 and 0.0 in its last row, and `row/2` of it answers 5.8e-39. `constant/4` answers a view too, of one element repeated, and the arithmetic of §6, `row/2` and `format/1` read it right. These two defects are tonyrog/matrix's, for its author.

*Corrected the same day: `copy/1` of the view reads right by `to_list/1` alone, and arithmetic over it is as wrong (*The transpose corrected*).*

An unannotated `Dim` at top level, `let d = dim(3)`, is generalized (report §4.6), and one `d` matched both `Dim(Feature)` and `Dim(Sample)` in a scratch program. Held in `Dim` as the host's integer, a `Foreign.Term`, the same binding is refused, `the type of d, Dim(a), is not determined ... help: annotate it`; in a block, an unannotated `Dim` takes the name of its first use either way. `design.md` §4 states the hole as decision 3 has `Dim`, and the plan names the choice.

## The transpose corrected

*2026-12-06.* The entry above had `copy/1` of a transposed view read right, from `to_list/1` alone. Tried again, one VM a case, while the defects were written as reports: `add/2` of the copy answers the same wrong last row as of the view, and for `float64` either ends the VM in a segmentation fault. The copy stays column-major, and `m_apply2` in tonyrog/matrix's NIF walks a column-major result with its strides swapped. Every function of §6 and `row/2` read fresh matrices right, in every shape tried.

`transpose_data/1` answers a row-major matrix, on which `add/2`, `subtract/2`, `times/2`, `sigmoid/1`, `multiply/2` and `row/2` read right, a 64 by 33 among them, so the library's `transpose` calls it, a `foreign fn` over it exactly, and no function of the library makes a column-major matrix. Principle 1: a transpose a program makes is a matrix like any other. The defects, and the silent integer and `float32` stores, are reports in `matrix_bugs.md`, numbered 1 to 4, for tonyrog/matrix's tracker on the user's word.

## A Dim keeps its integer

*2026-12-06.* A `Dim` holds its size as an `Int`, decided with the user. Held as a `Foreign.Term`, Ernest would refuse an unannotated top-level `Dim`, but only because §4.6 reads an abstract type's representation outside its module: the library would choose a representation for its effect on another module's typing, which is writing around a gap, and `CLAUDE.md` writes nothing around one. The finding went to Ernest as a line of `language_feedback.md`, filed as Ernest's 66, asking that another module's abstract type be read as opaque; its program is two modules, the refusal shown beside it. Meanwhile design §4 states the hole, and the examples annotate every `Dim`, so each refusal they show stands as it would. Principle 1, and principle 3 for the narrow promise. What would change it: Ernest's verdict on 66, which would take §4's sentence away if taken.

## One name, two sizes

*2026-12-06.* Ernest's answer to 66, as its session proposed it, makes the rule hold one value at one type, and not one name at one size: `let a : Dim(Feature) = dim(100)` and `let b : Dim(Feature) = dim(50)` both type-check, and tonyrog/matrix's arithmetic over their matrices raises `badarg`. Tying a name to one size needs a type made fresh where the value is made, a rank-2 brand, an existential or a generative functor, which Hindley-Milner's types do not have, so nothing was asked of Ernest: principle 5. Ernest's session saw no form missed, and files nothing.

A witness was tried and left: `dim(size, name)`, the name an abstract type whose module alone can make its value, so that another module's `Dim.dim(50, Feature.Feature)` is refused. It is a fair use of §4.4, but the owning module can still make two and foreign code can make the value, so the check when the program runs stays, and every program would pay an argument there as proof alone and a module it would not have written. `dim(size)` stays, decided with the user.

The design states the edge (§4), and each function of two matrices compares their sizes before the call and faults with the sizes in its cause (§6), where the host's `badarg` names nothing: principle 3, a rule the value decides is a fault when it runs, at the line that faults with words that say why. The cost is a `size/1` of each argument at each call. What would change it: a form of Ernest's that makes a type fresh at a call.

## The design read

*2026-12-06.* One reader on Fable read `design.md` at `336cb76` against Ernest 0.13.0's installation, tonyrog/matrix at `49bf2ce` and the 3D example's source, before any code, with scratch programs of its own; it built the design's module, learned XOR over it, and ported the 3D frame. It handed in 32 findings, which `findings.md` held a line each until each was closed. The session reran the five it held most serious, and each was as it said.

Four new defects of tonyrog/matrix are reports 5 to 8 in `matrix_bugs.md`: `multiply/2` on an unsigned kind crashes the VM, `multiply/2` over `constant/4`'s view reads outside its storage, `constant/4` keeps a size modulo 2^32, and a byte count that overflows crashes the VM. The design was changed where nobody would argue. `constant` copies its view and takes its value first, by shape rule 1; a kind holds its name and its check beside its atom, since a range check cannot compare an element of a type variable with an `Int` bound; `dim` refuses a size above 4,294,967,295; `fromList` checks in a stated order, its causes naming the element and its place; and §1 states the NIF that does not load, the scheduler a call holds, and what a name does and does not hold. Principles 1 and 3.

A row's negative zero is stated, not closed. Reading each kind at its own declared type would give `0.0`, but `row` takes no kind, and it would write around Ernest's defect, which goes to Ernest as a line with two others of the read's, §12.3's unstated text after `raised` and §3.11's silence on a phantom foreign argument. Four findings are the user's decisions, named in the plan: the unsigned kinds, the element-wise product's name, operators, and reading rows. Seven were dropped, each with its reason in `findings.md`.

Ernest takes issue 66 as its item for 0.14.0, and the library's floor stays 0.13.0 until its first release after 0.14.0 is published, which changes §4's sentence; a development archive only checks the verdict. Decided with the user, on Ernest's session's recommendation: a floor on an unreleased Ernest would tie the library's release to Ernest's.

## The unsigned kinds left out

*2026-12-06.* tonyrog/matrix's `multiply/2` on `uint8` to `uint64` calls a null pointer and ends the VM (`matrix_bugs.md` 5), though its other functions are right on them. Kept, the four would make `multiply` type-check on kinds where every call must fault; refused before the call, the types would still accept them. The user left them out of decision 2 until tonyrog/matrix's fix, on the session's recommendation: what the types accept then works, which principle 1 asks, and neither example uses them. Each comes back as a line of §3's table and a tag. Ernest's own issues 67, 68 and 69 were filed the same day from the design read, each with its program run on 0.13.0.

## The element-wise product's name

*2026-12-06.* The design named the element-wise product `times`, tonyrog/matrix's word, beside `multiply`, the matrix product. On square matrices both type-check, so a product of two 4 by 4 transforms written with `times` is wrong without a word, and only the name tells the two apart. Shape rule 10 refuses a name that a name beside it makes mean something else, and the languages disagree: MATLAB's `times` is this product, numpy's `multiply` is. The user named it `multiplyElementwise`, on the session's recommendation: long, but a call says what it does and is not read as the matrix product, which principle 1 asks.

## Operators

*2026-12-06.* Report §4.8 has a type declare its own operators, and a member `Matrix.+` on the foreign type, written in Ernest, builds and runs in a scratch program, so it can check sizes before the call as the named function did. The user made `+` and `-` the members in place of `add` and `subtract`, on the session's recommendation: principle 1's reader knows Ernest first and writes `a + b` for a type with a sum, and principle 2 keeps one of the two spellings. `*` has no member. The matrix product's operands are of two types, which a member of the shape `(T, T) -> R` cannot take, and an element-wise `*` would be read as the matrix product.

## Reading rows

*2026-12-06.* `row(matrix, index)` faulted on an index outside the matrix. Report §7.4 lets a function's section choose that, but an Ernest reader predicts `None`, as `List.get` answers (principle 1), and an `Optional` would make the 3D example match on four rows it knows are there. The user put `toList(matrix)` in its place, on the session's recommendation: every row as a list, over tonyrog/matrix's `to_list/1`, with no index to fault on or wrap. It is the conversion's name in Ernest, `Map.toList`, and `List.get` of its result is Ernest's own `Optional`. One row of a large matrix costs a read of the whole, which neither example meets. With no index, the library calls neither `size/1` nor `row/2` to read, and tonyrog/matrix's indices from 1 meet nothing; an index from 0 is left to the causes of §5.

With the four named decisions made, every finding of the design read is done, dropped or Ernest's, and `findings.md` goes; its lines and R's whole list stand at `e8c696c`. The module's build follows.

## A read the boundary checks

*2026-12-06.* Ernest's verdict on 67 is that its ask is not taken. A zero from foreign code is 0.0 where a check meets it, and a return at a type variable meets none, since the runtime has no type to read a value by there. Report §8.4 gives a foreign function's type variable only the values the program gave it, and `toList(matrix) : List(List(scalar))` over `to_list/1` answered values the host made, so the fault was the library's declaration, not Ernest's. A return declared `List(Float)` is checked, and its zero is 0.0 on 0.13.0.

The user chose `toList(matrix, kind)` on the session's recommendation: the kind holds a read declared at its own scalar, so every read meets the check, and the types refuse a kind that is not the matrix's. Sound first, and it takes a kind as `fromList` does; the cost is an argument the matrix's type determines. Two reads named by their scalar would give one job two names (principle 2), and a matrix holding its kind would reverse decision 1 and lose `==`, since a kind holds functions. Ernest's session was asked whether a requirement or a member could pick the read from the type alone; the user decided before its answer, and an answer that shows such a way comes back to the user. `toString` still writes a negative zero as the host does, `-0.00`. Issue 66's rule was checked on Ernest's `0.14.0+0216dc85`, under a prefix of its own: the issue's program is refused, and the annotated form builds.

The kind's read could not take the matrix as a `Foreign.Term`, since `Foreign.term` refuses a value whose type holds a variable (report Appendix E.12) and the host has no identity function to stand in. Ernest's session found a form in the report as it stands: two private `foreign fn`s over `to_list/1`, each taking the matrix at its own type and answering at `Float` or at `Int`, and a kind that holds the choice between them, each read passed as a function so that only the chosen one runs. The user took it on the session's recommendation over a `foreign fn` over `erlang:hd/1` of a one-element list: it fakes nothing, and no read can be handed a term that is not a matrix. No line goes to Ernest for `Foreign.term`, since the library would keep this form were the refusal lifted.

## The module built

*2026-12-06.* `src/matrix.ern` holds design §1 to §7, built by an agent on Opus 5.5 at the stronger effort, since it is foreign code over input from outside, and read back by the session. Its 43 tests cite every section. Each function of two matrices was run over the 25 pairs of the five makers' matrices, `transpose`'s among them, in `float32` and `float64`, and each function of one over every maker; every kind went through each function over `fromList`'s matrices. Three broken copies were run, and their tests failed: `transpose/1` in place of `transpose_data/1`, which then crashed the VM, `constant` without `copy/1`, and `toList` declared at the type variable, which read a negative zero as one.

A kind's check answers the text of an element outside its range, since a cause writes the element and a type variable has none, and §3 gained the sentence. §1's differences closed gained two: a `Dim` given as its size, and a read at the kind's scalar. The two causes of a missing load path were checked once by hand, since `make test` always has the `ebin`; the scheduler and a matrix's lifetime have no test, since neither shows in one. A read of 4 by 4096 through `toList` took about 1.5 ms, where `to_list/1` alone took 1.0. The agent's `Foreign.term` finding is the one the read's form answered, and its other candidate, a `Test` function joining several results, goes to Ernest only if the examples write the same helper again. `make test` passed on Ernest 0.13.0 at the project's own prefix, `~/opt/ernest-0.13.0-matrix`.

## The 3D demo's place

*2026-12-06.* The 3D example draws with Epx, which the library's `package.conf` cannot name: report §11.9 has a package that depends on Matrix name every package Matrix's manifest names, so every user of Matrix would take a graphics library. A stranger would enter both libraries into the installation by `ern install` and build the demo from a directory with no manifest, whose root package is then the installation's. The user took that on the session's recommendation.

`make examples` builds every module under `examples/` from the repository's root, whose manifest is the library's, and a directory build passes over only a name with a leading dot and a `lib` beside a manifest; a demo there would fail the XOR example's build. So it stands under `demo/`, built inside it by `make demo`, a target the library adds, and `make test` does not run it. The README shows it as a picture, since the docs checker quotes Ernest from `src/`, `test/` and `examples/` alone. `ern install` checks no archive's digest, which only `ern unpack` does, so the README has epx's archive checked by `sha256sum -c` first; epx's NIF needs `libX11` and `libxcb` at run time, which `ldd` finds here.

`ern install` writes the installation of the `ern` that runs it, and `~/opt/ernest-0.13.0` is ernest-epx's session's too, so the project runs Ernest 0.13.0 at a prefix of its own, `~/opt/ernest-0.13.0-matrix`, installed from the published archive after its digest was checked. Ernest's development archives stand at prefixes of their own, for verdicts alone.

## The XOR example

*2026-12-06.* `examples/xor.ern` learns XOR with a network of two layers, laid out features by samples, built by an agent on Opus 5.5 at the lesser effort from a settled brief and read back by the session. Its inputs are a `Matrix(Input, Sample, F32, Float)` with a row of ones for the bias, so the bias is a column of the hidden weights and needs no dimension of its own. `Hidden` and `Sample` are both of size 4, so the transpose a reader is likeliest to misplace, the one carrying the output's error back through its weights, makes a 4 by 4 matrix where a 4 by 4 one belongs, and passes every size the library checks as the program runs; only its type refuses it, and the README quotes the compiler's words from a build of the moved line. The weights begin from fixed `float32` values and the rate is 1: in 5000 steps the network writes 0.02, 0.99, 0.99, 0.02, the same on every run, in about 0.3 s. The program ends with status 1 where an output is not within 0.1 of XOR, so `make test` catches a network that stops learning.

The example takes no line in `CHANGES.md`, whose lines name what a program meets by design section. A rate other than 1 needs a `constant` matrix of each weight's shape and `multiplyElementwise`, since the library has no product of a number and a matrix; a first user who writes a network meets that, and whether the library gains one over tonyrog/matrix's `scale/2` is the plan's named decision.

## No product of a number and a matrix

*2026-12-06.* tonyrog/matrix's `scale/2` is `times/2` with a number: right on `float32`, wrapping on `int8` as the arithmetic does, and answering zeros for a fraction on an integer matrix, which a factor typed at the matrix's scalar would refuse. Offered, it would take the kind as `toList` does, `scale(matrix, factor, kind)`, since the factor's range check needs it. The user left it out on the session's recommendation: decision 7 sizes the library by its two examples, neither needs it, and `multiplyElementwise` with a `constant` of the matrix's shape makes it soundly, the same broadcast the 3D example's camera takes. It is a known issue, and an item once a user asks for it or the 3D example meets it.

## The 3D demo built

*2026-12-06.* `demo/plot.ern` ports `start()` of tonyrog/epx_demo's `epx_random_3d_plot.erl` over Matrix and Epx 0.4.0, built by an agent on Opus 5.5 at the stronger effort, since no test runs it, and read back by the session. Its 4096 points are a `Matrix(Four, Points, F32, Float)`, drawn by `uniform`, centered by subtracting a `constant` and given w 0 by a product: the Erlang's subtraction of 0.5 left w random, which through the eye matrix's last row scaled each point's projection by chance, and its globe and image points have w 0. The turn and the pulse are computed from the frame's count, so no product builds up `float32` error; the Erlang turned only on a mouse or a dial, which Epx's window does not read. x and y share one scale, half the height, where the Erlang's stretched the cube by 4/3. The user had the frame doubled to 1280 by 960, the largest the Erlang's window allowed, and a point is a square of a pixel for every 480 rows.

A frame takes about 2.9 ms of the 33 a frame at 30 a second allows, two thirds of it drawing the points one `fillArea` each and most of the rest tonyrog/matrix's `to_list/1`, and memory stays flat over 6000 frames. Enter in the terminal ends `show`, writing the last frame, since the window reads no event. `make demo` builds in a directory of `mktemp`'s, removed however it ends, since `ern test` reads every module under `build/` and the demo's needs Epx; the session ran it end to end, standard input at its end closing it after the first frame. Where a library is not installed, `ern` names the module it does not find and cannot know the package, so the README says what to install. The port's other rough places were the known issue, a number with a matrix taking a `constant`, and four lists walked in step by hand, which is plain Ernest.

## The pictures

*2026-12-06.* The icon and the social preview are made from `assets/plot.png`, the 3D demo's frame the README shows, by ImageMagick, which the user named: the icon a crop of the cube, made smaller and brighter so that its points survive 128 by 128, and the preview the cube beside the library's name and a line under it, the template's layout in the frame's colors, Cantarell for the type. Uploading the preview in GitHub's settings is the user's, and the plan's last item.

## Milestone 1 done

*2026-12-06.* The user uploaded the social preview, the milestone's last item, and the milestone closes: the module, the XOR example, the 3D demo and the pictures, all pushed. Its decisions stand in these entries; the two that wait on others stand where they act, the floor's rise and §4's sentence in Milestone 3, for Ernest 0.14.0, and the unsigned kinds in `known_issues.md`, for tonyrog/matrix's fix. The first release is Milestone 2, and when it goes, now on Ernest 0.13.0 or after 0.14.0, is the user's.

## The step back

*2026-12-06.* Before the first release the user asked whether the API uses Ernest's types as well as ML would, and whether it would satisfy tonyrog/matrix's author; the session's comments are decided one at a time. `Kind(elem, scalar)` is OCaml Bigarray's `('a, 'b) kind`, a value witnessing a type, and typed dimensions go beyond OCaml's Owl, which types none.

A `Matrix` holds its kind, reversing decision 1's foreign type, on the session's recommendation. A Bigarray carries its kind, so its read takes none, where `toList(matrix, kind)` repeated what the type says (principle 1); and `==` on a foreign matrix was the host's identity, two matrices of equal elements unequal, where OCaml's `=` compares elements. Ernest defines `==` per type nowhere, so a type error, which the kind's functions give, is the honest answer. Wrapping a private host type also leaves the private `foreign fn`s without type variables, so a kind's read is a plain function over the host value and Ernest's selector goes. A scratch program on 0.13.0 held the form: an exported abstract type over a private foreign type and a kind, read in one argument from another module, and `==` refused, ``== is not defined on M.M(Two, Two, M.F32, Float), which contains a function``.

No line asks Ernest for type aliases, on the session's recommendation: the report refuses them by principle 2, a second spelling that only shortens, and inference leaves the whole type to top-level signatures, five in `examples/xor.ern`'s 104 lines and seven in `demo/plot.ern`'s 280.

The matrix product cannot be `*`: report §4.8 gives an operator member two operands of one type with the same arguments, and `Matrix.*` over `Matrix(rows, inner, ...)` and `Matrix(inner, cols, ...)` is refused at its declaration. No principle states the rule, and its reason, that either operand determines the type, holds where the two share the type constructor, so the ask went to Ernest as its 70, on the session's recommendation; `hiddenWeights * inputs` would read as the mathematics does and still be refused where the shapes do not chain, which Owl's `*@` is not. Until Ernest answers, `*` is spent on nothing, so that a later release does not change what it means.

A tag is a type over `Never`, `type Hidden = Hidden(Never)`, in place of a `foreign type`, on the session's recommendation: the report gives `foreign type` one job, a host value made and used by foreign functions (§3.1), and a tag is none, so principle 2 decides. `Never` is the prelude's type with no value, so no value has the wrapper either. A scratch program on 0.13.0 held both uses, dimension names whose misplaced product is refused and the module's exported `abstract type F32 = F32(Never)` named from another module; it takes the library's tags out of Ernest's 69, which stays open as asked.

The type keeps the name `Matrix`, `Matrix.Matrix` outside the module, on the session's recommendation: the style guide's rule 7 names an exported type for what it is, never for its module, as `OrderedSet.Set(a)` is, and OCaml's `Matrix.t` is the name that rule refuses. Renaming the module would part it from the library, the package and the repository, all named `matrix`.

*2026-12-07.* `scale(matrix, factor)` enters, reversing *No product of a number and a matrix* on the session's recommendation. A first user meets it at any learning rate other than 1, which the XOR example's log said and its rate of 1 stepped around, and `CLAUDE.md` builds what a first user meets first, over decision 7's sizing by the examples. The matrix holding its kind leaves the form that weighed against it, `scale(matrix, factor, kind)`: the factor is typed at the matrix's scalar, so a fraction on an integer matrix is refused when compiled, and checked by its kind as `constant` checks its value. The matrix comes first, by the style guide's rule 1, where `scale/2` takes the factor first. The known issue goes.

The library widens past decision 7 by two families, on the session's recommendation: the activations and the reductions, what a reader writes after the README, a network over `relu` or `tanh`, a loss summed to a number, a prediction by `argmax`, and where tonyrog/matrix shows that it is built for networks. Every other family is a line of the known issues. Probed from an Erlang shell on `float32`, `float64`, `int8` and `int32`: `relu`, `leaky_relu` (slope 0.1), `tanh` and `softplus` and their derivatives are right on a float kind, `tanh_prime/2` taking `tanh(A)` second as `sigmoid_prime/2` takes the sigmoid, and `tanh` of an integer kind answers zeros, so each takes a float kind alone. `sum/1`, `max/1`, `min/1`, `argmax/1` and `argmin/1` are right, the places counted from 1 and the first in row order on a tie; `argmax/2` along an axis is right, an `int32` matrix of places.

Left out: `softmax`, which normalizes the whole matrix where a batch wants each column, and whose derivative raises; `sum/2`, `max/2` and `min/2` along an axis, wrong for every kind wider than a byte; and `topk`, which raises on a row (`matrix_bugs.md` 9 to 11, not filed). A matrix is never empty, so `maximum` and `minimum`, `List`'s names, answer the element itself. Places are counted from 0, as Ernest counts. `argmaxByColumn` answers a `List(Int)`, since a matrix of one row would need a dimension name the library cannot give.

# Changes

Each release's note, newest first, from the first release on. Between releases, the first section says what the next release will change. In the repository, `docs/release.md` says what a section holds and when it is written.

## 0.6.1, unreleased

- `make test` ends with the line `make test passed`, where it ended without a word.

## 0.6.0, 2026-12-31

The release moves Matrix to Ernest 1.0.0. tonyrog/matrix stays pinned at `49bf2ce`. No function's name, type, answer or error text changes, and 0.5.0 builds and runs on Ernest 1.0.0 too. A program that uses 0.5.0 moves to Ernest 1.0.0 as Ernest's notes say, names the archive of 0.6.0, and changes nothing in its calls of Matrix. A project that names Matrix in its `package.conf` writes `"ernest": "1.0.0"` there, or a later release, since `ern build` refuses an earlier one.

- Matrix needs Ernest 1.0.0, or a later release with the same major number, where it needed 0.17.0. An older `ern` stops each target that builds the library, with a line that names both releases (README, *Building*).
- Where no `ern` can be run, `make` says that it needs Ernest 1.0.0 or a later release with the same major number. It said `or later` alone.
- `make release` has `ern unpack` take the archive it wrote, and removes the archive where `ern unpack` refuses it.
- `make` takes an `ERN` that begins with `~` where the shell leaves the `~` in it, as zsh and dash do. `make test` and `make release` ended there in an error such as `ern: no such file or directory`.
- `make demo` names each library it needs that is not installed, and `make install` or the README's section that enters it, where it ended in `no module Matrix under the source root or on the load path` (README, *Points in a cube*).
- The demo is drawn with Epx 0.9.0, the first Epx written for Ernest 1.0.0 (README, *Points in a cube*).
- The module page says how a loop over large matrices, one that carries a matrix from step to step among them, holds fewer dead ones. It gives the time that two large products took. It says that `float32` refuses a `Float` such as 3.4028235e38, whose nearest binary32 is the greatest one.
- The README says on which machines Matrix does not run, and that a checkout does not build in a path that holds a space (README, *Using the library*, *Building*).

## 0.5.0, 2026-12-28

The release mends two calls that could end the node, `multiply` of a long inner dimension and `fromList` of a long row. A program that lets another party choose a matrix's size moves to it now. It needs Ernest 0.17.0, and tonyrog/matrix stays pinned at `49bf2ce`. No function's name, type or error text changes. A program of 0.4.0 moves to Ernest 0.17.0 as Ernest's notes say, names the archive of 0.5.0, and changes nothing in its calls of Matrix. One that calls `sum`, `maximum`, `minimum`, `argmax`, `argmin` or `argmaxByColumn` on an `int64` matrix with elements beyond 2^53 could get a wrong answer before, and still can, as a line below says.

- Matrix needs Ernest 0.17.0 or later, where it needed 0.16.0. An older `ern` stops each target that builds the library, with a line that names both releases (README, *Building*).
- `multiply` answers a product of any inner dimension. In 0.1.0 to 0.4.0, one whose inner dimension held about 1 MiB of elements, 131,072 of `float64`, ended the node in a segmentation fault, so whoever chose the size of a program's data could end its node. Above an inner dimension of 65,536, `multiply` now makes a transposed copy of the right matrix (design §1).
- `fromList` makes a matrix of a long row. In 0.1.0 to 0.4.0, it read past the end of the elements where a row filled whole vectors of the NIF and a column did not, and a long row could end the node: one of 200,000 `float64` did now and then, and one of about 400,000 `float32` in most runs. So whoever chose the length of a program's rows could end its node. For such sizes `fromList` now makes the transposed matrix and transposes it (design §1).
- Every file of the archive is root's by number, and writable by its owner alone. In the archives of 0.1.0 to 0.4.0 each file held its maker's name, `jocke`, and the number 1000, and its group could write it. This matters only where root unpacked such an archive with `tar`: the files then belong to the machine's user of that name, or else of that number, who can change what root runs at the next `make` there. Remove the directory it was unpacked to. `ern unpack` and `ern install` set owners of their own.
- The module page and the design say where `sum`, `maximum`, `minimum`, `argmax`, `argmin` and `argmaxByColumn` are exact on `int64`: up to 2^53. The page had promised every `int64`, and beyond 2^53 they answered, and still answer, wrongly without a word (design §7).
- The module page has examples, which `make test` runs, and says under *Errors* which arguments of a call fault, with the cause. It says to keep a matrix below 2^31 bytes, since a call may answer wrong elements from there on, where it said 2^61 (design §5). It says that a loop over large matrices may hold hundreds that are dead, and how a process frees them (design §2).
- `reluPrime`, `leakyReluPrime` and `softplusPrime` compute only their own answer, where each computed its activation first (design §1).
- `make install` and `make uninstall` refuse a `DESTDIR`, which they took without a word and did not use, as they refuse a `PREFIX`.
- Where no `ern` can be run, `make` names the release it needs, where Ernest is found, and `ERN=`, where it ended in `make: ern: No such file or directory`.
- `make test`, `make install`, `make release` and `make format` in a checkout refuse a symbolic link git tracks and a submodule outside `erl/`. They refuse a file under `src/`, `examples/` or `assets/` whose name the shell could read as a command.
- From this release on, `VERSION` between releases ends in `-dev`, and `make release` refuses it there (README, *Building*).
- `make demo` builds with `--source-root .`, and so does the line that builds the demo by hand, since Ernest 0.17.0 refuses a program that stands in a package it is no part of (README, *Points in a cube*).
- The README says where to report a security hole (README, *The documents*).

## 0.4.0, 2026-12-23

Built with `ern 0.16.0`, from Ernest's archive `ern-0.16.0.tar.gz`, the least release it builds with, so an older `ern` from 0.11.0 on stops it with a line that names both releases. tonyrog/matrix stays pinned at `49bf2ce`. No function of Matrix changes, and 0.3.0 builds and runs on Ernest 0.16.0 too. A program of 0.3.0 moves to Ernest 0.16.0 as Ernest's notes say, names the archive of 0.4.0, and changes nothing in its calls of Matrix.

- The module page now says that at some sizes from 2^61 bytes on, a call may answer a matrix the host never allocated, whose `sum`, `maximum` and `minimum` then run without end, where it named only a fault or the node's end (design §5).
- Where the NIF does not load, Ernest 0.16.0's host warns once, at the program's start, and the first call that reaches the C faults; Ernest 0.15.0's warned again at that call (README, *Using the library*).
- `make lib` writes `ebin/` and `priv/` at a checkout's top only where they change, so `sudo env PATH="$PATH" make install` after `make` leaves the checkout's files yours. Where 0.3.0's `make install` under `sudo` left root's `ebin/` and `priv/` in a checkout, run `sudo rm -r ebin priv` once at the checkout's top (README, *Building*).
- `make lib` in GitHub's download of a tag, whose `erl/matrix` is empty, names `git clone --recursive`, where it named `git submodule update --init`, which fails there (README, *Building*).
- `make test` builds a program that depends on the library through `lib/matrix` and runs it, which loads each module of tonyrog/matrix and with them its NIF, as such a program does. It refuses before its build where git does not answer (README, *Building*).
- `make format` lays the modules out in an unpacked archive, where it failed for want of `tools/` (README, *Building*).
- `make demo` takes Epx 0.7.0, Epx's release on Ernest 0.16.0, where it took 0.5.0 (README, *Points in a cube*).

## 0.3.0, 2026-12-20

Built with `ern 0.15.0`, from Ernest's archive `ern-0.15.0.tar.gz`, the least release it builds with, so an older `ern` refuses it with a line that names both releases. tonyrog/matrix stays pinned at `49bf2ce`. The library is 0.2.0's, which builds and runs on Ernest 0.15.0 as well: a program of 0.2.0 that moves to 0.3.0 names its archive and changes nothing else.

- The archive names no path of the checkout it was made in, and its Erlang modules under `ebin/` carry no debug information.
- `make lib` in a checkout lays tonyrog/matrix's Erlang and NIF out in `ebin/` and `priv/` at its top, as the archive holds them, so that a checkout, once built, loads them when linked as `lib/matrix` in another program; `make clean` removes them (README, *Building*).
- `make install` in a checkout installs `LICENSE` with the package.
- `make install`, `make test` and `make release` in a checkout refuse where git does not answer, saying so. In 0.2.0 `make install` stopped at `ern install: stage/matrix-0.2.0: holds no src`, `make test` ran every case before `docs: git ls-files failed`, and `make release` stopped at the shell's `git: not found`.
- `make test` says that `make format` lays out a module it names as not laid out, where it named the module alone.

## 0.2.0, 2026-12-13

Built with `ern 0.14.0`, from Ernest's archive `ern-0.14.0.tar.gz`, the least release it builds with, so an older `ern` refuses it; tonyrog/matrix stays pinned at `49bf2ce`. A program of 0.1.0 moves to Ernest 0.14.0 and names its dimensions as the first line says. `make install` and `ern install` enter the module's manual page, which `man Ernest.Matrix` reads.

- `dim` takes the dimension's name as a value, `Matrix.dim(100, Feature)`, and a dimension name is a type of one value, `type Feature = Feature`, so that a `Dim` takes its name at the call, with no annotation to forget. A program of 0.1.0 writes each `Matrix.dim(size)` as `Matrix.dim(size, Name)`, drops its annotation, and declares each dimension name `type Name = Name` in place of `type Name = Name(Never)` (design §2, §4).
- `dimensions`, a matrix's `Dim`s of its rows and of its columns, of the names its type gives them, so that a function generic in a matrix's dimensions makes a matrix of them whose two `Dim`s, swapped, are refused when the program is compiled (design §4, §7).
- `kind`, the kind a matrix holds, so that a function generic in a matrix's kind makes a matrix of it (design §7).
- `==` on two `Dim`s is refused outside the module, as on two matrices and on two kinds, since none of the three derives equality. A program compares a matrix's counts by `size` (design §2).
- Each tag, `Matrix.F32` among them, is a type with no constructor, where it was an abstract type over `Never`. A program names it as before (design §2, §3).
- A long call, a large `multiply`, may stall other processes of the node, not only those of its scheduler, and the node does not answer SIGTERM until it returns (design §1).
- A kind is bound to its node, as a matrix is, so the compiler refuses one on its way to another node; a `Dim` is not (design §3).
- `uniform` in `float32` may answer 1, since tonyrog/matrix rounds a `float64` draw to binary32 (design §5).
- A matrix the host cannot allocate faults with `badarg`, `constant`'s naming `matrix:copy/1`, but at some sizes from 2^61 bytes the node ends in a segmentation fault instead (design §5).
- `examples/first.ern`, a whole program that multiplies two matrices and writes the product, shown in the README.
- `fromList`'s cause of an element outside its kind's range names the element before its place, `the element 300 at row 2, column 3 is outside int8's range` (design §5).

## 0.1.0, 2026-12-07

The first release, built with `ern 0.13.0`, from Ernest's archive `ern-0.13.0.tar.gz`: a typed face over tonyrog/matrix, pinned at `49bf2ce`, whose NIF the archive carries built for Linux on x86-64.

- The module `Matrix`, over tonyrog/matrix, a matrix library for Erlang whose NIF computes with SIMD kernels; a run puts tonyrog/matrix's `ebin` on the load path (design §1).
- `Matrix.Matrix(rows, cols, elem, scalar)`, a matrix whose type names its two dimensions, its element kind and the type an element reads as, so that a product whose inner dimensions differ, or two kinds mixed, is refused when the program is compiled; a matrix holds its kind, so `==` on two matrices is refused too, and no function writes a matrix (design §2).
- Six element kinds, `int8`, `int16`, `int32`, `int64`, `float32` and `float64`, each refusing an element outside its range where it is given; integer arithmetic and sums wrap (design §3).
- `dim`, a dimension's size from 1 to 4,294,967,295, which a program names by annotation with a type of its own over `Never`, `let feature : Matrix.Dim(Feature) = Matrix.dim(100)` (design §4).
- `fromList`, `constant`, `identity` and `uniform`, which make a matrix and check its rows and elements against its `Dim`s and its kind (design §5).
- `multiply`, `transpose`, and `+`, `-` and `*` element by element, each answering a new matrix; a function of two matrices faults on two whose sizes do not fit, the sizes in its cause (design §6).
- `scale`, each element times a number of the matrix's kind, which faults on a factor outside the kind's range (design §6).
- The activations `sigmoid`, `relu`, `leakyRelu`, `tanh` and `softplus`, each with its derivative, on a float kind (design §6).
- `toList`, a matrix's rows as lists, read by the matrix's kind, `toString`, the matrix as text, and `size`, its counts of rows and columns (design §7).
- `sum`, `maximum` and `minimum`, read by the matrix's kind; `argmax` and `argmin`, a place counted from 0; and `argmaxByColumn`, each column's row of its greatest element (design §7).

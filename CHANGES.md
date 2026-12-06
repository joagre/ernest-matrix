# Changes

Each release's note, newest first, from the first release on. Between releases the next release's section stands first, headed `## x.y.z, unreleased`, and each change writes its lines there in its commit; the release step dates the heading before its tag and copies the section to the release on GitHub, so that the note is written once (`docs/release.md`). In the repository, `docs/release.md` says what a section holds.

## 0.1.0, unreleased

- The module `Matrix`, over tonyrog/matrix, a matrix library for Erlang whose NIF computes with SIMD kernels; a run puts tonyrog/matrix's `ebin` on the load path (design §1).
- `Matrix.Matrix(rows, cols, elem, scalar)`, a matrix whose type names its two dimensions, its element kind and the type an element reads as, so that a product whose inner dimensions differ, or two kinds mixed, is refused when the program is compiled; no function writes a matrix (design §2).
- Six element kinds, `int8`, `int16`, `int32`, `int64`, `float32` and `float64`, each refusing an element outside its range where it is given; integer arithmetic wraps (design §3).
- `dim`, a dimension's size from 1 to 4,294,967,295, which a program names by annotation, `let feature : Matrix.Dim(Feature) = Matrix.dim(100)` (design §4).
- `fromList`, `constant`, `identity` and `uniform`, which make a matrix and check its rows and elements against its `Dim`s and its kind (design §5).
- `multiply`, `transpose`, `+`, `-`, `multiplyElementwise`, `sigmoid` and `sigmoidPrime`, each answering a new matrix; a function of two matrices faults on two whose sizes do not fit, the sizes in its cause (design §6).
- `toList`, a matrix's rows as lists, read by the matrix's kind, and `toString`, the matrix as text (design §7).

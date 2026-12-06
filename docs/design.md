# Design

How the library is arranged, stated as rules: its module, its types, what each function does and faults, and the glossary of its names. This is the program's normative document; where the code and this differ, this is corrected first, then the log, then the code (CLAUDE.md, *Who decides*). Each section has a test whose comment names it, `// design §n: ...`, and every `design §n` in a module's comment names a section; `make test` holds both.

## 1. What the library does

The library is one module, `Matrix`, over tonyrog/matrix, the matrix library for Erlang, whose NIF computes with SIMD kernels. It makes a matrix from rows of numbers, of one value, as the identity or of uniform random numbers (§5); multiplies, transposes, adds and subtracts matrices, multiplies them element by element, and applies the logistic sigmoid and its derivative to each element (§6); and reads a row as a list and a matrix as text (§7).

A matrix's type names its two dimensions and its element kind (§2), so that a program whose matrices do not fit is refused before it runs.

The library keeps no process and holds no Erlang of its own. Each function calls the tonyrog/matrix functions its table names. Where one does a function's work exactly, the function is a `foreign fn` over it; where it differs, Ernest closes the difference around the call. The differences closed are: an index counts from 0 where tonyrog/matrix's counts from 1 (§7); and the checks of §3 to §7, made before the call. No function makes a column-major matrix, on which tonyrog/matrix's arithmetic and `row/2` read wrong (`matrix_bugs.md` 1, 2).

| Function | tonyrog/matrix | What it answers |
|---|---|---|
| `dim(size)` | none | a dimension of the size (§4) |
| `fromList(list, rows, cols, kind)` | `from_list/2` | the matrix of the rows of `list` (§5) |
| `constant(rows, cols, kind, value)` | `constant/4` | a matrix whose every element is `value` |
| `identity(size, kind)` | `identity/3` | the identity matrix |
| `uniform(rows, cols, kind)` | `uniform/3` | a matrix of random elements from 0 up to 1 |
| `multiply(left, right)` | `size/1`, `multiply/2` | the matrix product (§6) |
| `transpose(matrix)` | `transpose_data/1` | the transpose, sharing nothing with `matrix` |
| `add(left, right)` | `size/1`, `add/2` | the sum, element by element |
| `subtract(left, right)` | `size/1`, `subtract/2` | the difference, element by element |
| `times(left, right)` | `size/1`, `times/2` | the product, element by element |
| `sigmoid(matrix)` | `sigmoid/1` | each element's logistic sigmoid |
| `sigmoidPrime(matrix)` | `sigmoid/1`, `sigmoid_prime/2` | each element's sigmoid derivative |
| `row(matrix, index)` | `row/2`, `to_list/1` | a row's elements as a list (§7) |
| `toString(matrix)` | `format/1` | the matrix as text (§7) |

A run puts tonyrog/matrix's `ebin` on the load path, and tonyrog/matrix finds its NIF in the `priv` beside it. Run without it, a call faults with a cause such as `foreign function matrix:from_list/2: no module matrix on the load path`.

## 2. The types

```
export foreign type Matrix(rows, cols, elem, scalar)

export abstract type Kind(elem, scalar)

export abstract type Dim(n)
```

A `Matrix(rows, cols, elem, scalar)` is a matrix of tonyrog/matrix: `rows` and `cols` name its dimensions (§4), `elem` tags its element kind and `scalar` is the Ernest type an element reads as (§3). The four are read from the type alone: the matrix holds its sizes and its kind as tonyrog/matrix holds them, and §4 and §5 make them agree with its type. A program names a dimension with a type of its own that has no value, `foreign type Feature`.

`Matrix` is a foreign type, bound to its node (report §3.11). `==` on two matrices is the host's exact equality (report §3.10): a matrix is equal to itself alone, and two made from the same rows are not equal. `Io.show` writes a matrix as the host's term, a record holding a NIF resource; `toString` writes its elements (§7).

No function writes a matrix: each answers a new one and leaves its arguments as they were. A matrix held by several processes of its node is read by each as it was made.

A matrix lives while a process of its node holds it, and the host frees its elements once none does, at a collection of the last process that held it, which its elements, held outside the process, do not bring nearer.

## 3. Element kinds

A `Kind(elem, scalar)` is the machine type of a matrix's elements. It holds tonyrog/matrix's atom for that type. Its `elem` is a foreign type the module declares, which no value has, and its `scalar` the Ernest type an element reads as.

| Kind | Type | An element | Range |
|---|---|---|---|
| `int8` | `Kind(I8, Int)` | a signed integer of 8 bits | −128 to 127 |
| `int16` | `Kind(I16, Int)` | a signed integer of 16 bits | −32,768 to 32,767 |
| `int32` | `Kind(I32, Int)` | a signed integer of 32 bits | −2³¹ to 2³¹ − 1 |
| `int64` | `Kind(I64, Int)` | a signed integer of 64 bits | −2⁶³ to 2⁶³ − 1 |
| `uint8` | `Kind(U8, Int)` | an unsigned integer of 8 bits | 0 to 255 |
| `uint16` | `Kind(U16, Int)` | an unsigned integer of 16 bits | 0 to 65,535 |
| `uint32` | `Kind(U32, Int)` | an unsigned integer of 32 bits | 0 to 2³² − 1 |
| `uint64` | `Kind(U64, Int)` | an unsigned integer of 64 bits | 0 to 2⁶⁴ − 1 |
| `float32` | `Kind(F32, Float)` | an IEEE 754 binary32 | magnitude to 3.4028234663852886e38 |
| `float64` | `Kind(F64, Float)` | an IEEE 754 binary64 | every `Float` |

An element given outside its kind's range faults where it is given (§5), with the cause `an element is outside int8's range`, the kind's name in it.

A `Float` given for `float32` is held as the nearest binary32 and read as that value: 0.1 reads as 0.10000000149011612.

§6's arithmetic on an integer kind wraps modulo 2 to the power of the kind's bits: 100 + 100 in `int8` is −56. On a float kind, a result beyond the kind's range is infinite in the host, and one of no number is NaN; `row` and `toString` fault on such an element, the cause naming tonyrog/matrix's function and `badarg`.

## 4. Dimensions

A `Dim(n)` is a dimension's size, made by `dim(size)`, and `n` the name the program gives it by annotation: `let feature : Matrix.Dim(Feature) = Matrix.dim(100)`. A size is at least 1: `dim` given less faults with the cause `a dimension's size is below 1`.

Every function that makes a matrix takes a `Dim` for each dimension, and the matrix's type names the two: `uniform(feature, sample, Matrix.float32)` is a `Matrix(Feature, Sample, F32, Float)`. A matrix's size matches its type's names from when it is made, and §6's functions keep it so.

A top-level `Dim` bound without an annotation takes any name at each use (report §4.6), and checks nothing there; in a block, one bound without an annotation takes the name of its first use.

A program gives each dimension name one size. Two `Dim`s of one name may hold different sizes, which the types do not refuse, and a function of §6 given two matrices whose sizes do not fit faults (§6).

## 5. Making a matrix

`fromList(list, rows, cols, kind)` answers the matrix whose rows are the lists of `list`, in order, each element converted as §3 says. It faults on a `list` whose count of rows is not `rows`'s size, `the list has 3 rows where its Dim is 4`; on a row whose count of elements is not `cols`'s size, `row 2 has 3 elements where its Dim is 4`, the row by its index (§7); and on an element outside the kind's range (§3).

`constant(rows, cols, kind, value)` answers the matrix whose every element is `value`, and faults on a `value` outside the kind's range (§3).

`identity(size, kind)` answers the square matrix of the size, 1 on its diagonal and 0 elsewhere, a `Matrix(n, n, e, s)` for a `Dim(n)`.

`uniform(rows, cols, kind)` answers a matrix whose elements are drawn uniformly from 0 up to 1, 1 left out, by tonyrog/matrix's own generator, which no program seeds. It takes a float kind alone, a `Kind(e, Float)`.

## 6. Arithmetic

| Function | Type |
|---|---|
| `multiply` | `(Matrix(m, k, e, s), Matrix(k, n, e, s)) -> Matrix(m, n, e, s)` |
| `transpose` | `(Matrix(r, c, e, s)) -> Matrix(c, r, e, s)` |
| `add`, `subtract`, `times` | `(Matrix(r, c, e, s), Matrix(r, c, e, s)) -> Matrix(r, c, e, s)` |
| `sigmoid`, `sigmoidPrime` | `(Matrix(r, c, e, Float)) -> Matrix(r, c, e, Float)` |

The two arguments of a function of two matrices are of one kind, which its type holds.

Each function of two matrices compares their sizes before the call, and faults where they do not fit, the sizes in its cause. `add`, `subtract` and `times` fault on two matrices of different sizes, `the matrices are 100 by 4 and 50 by 4`; `multiply` faults where the left's count of columns is not the right's count of rows, `the left matrix has 100 columns where the right has 50 rows`.

`transpose` answers a matrix of its own, which shares no storage with its argument.

`sigmoid` answers each element x as 1 / (1 + e^(−x)), and `sigmoidPrime` each element x as σ(x)(1 − σ(x)), σ being the sigmoid. Each takes a float kind alone.

## 7. Reading a matrix

A row is at an index counted from 0, the first row at 0.

`row(matrix, index)` answers the elements of the row at `index` as a list, from the first column on: an `Int` each for an integer kind and a `Float` each for a float kind. It faults on an index outside the matrix, `row 4 is outside a matrix of 4 rows`.

`toString(matrix)` answers the matrix as text, a line for each row from the first, each between `|` and `|` and ended by `\n`, its elements apart by a space and each right-aligned in its column: an `Int` whole and a `Float` with two decimals, `|1.00 2.00|\n|3.00 4.00|\n`.

## Glossary

The names that recur across modules, one for each concept, in every module. A name the report states takes the report's; the names of the glossary of Ernest's `guide/style.md` hold here too.

- **tonyrog/matrix**: the Erlang library the module stands over, Tony Rogvall's, its Erlang module `matrix`.
- **matrix**: a value of `Matrix(rows, cols, elem, scalar)`, and the subject of a function of one.
- **dimension**: a matrix's count of rows or of columns, named in its type.
- **dimension name**: the type that names a dimension, declared by the program and having no value, `Feature`.
- **kind**: an element kind, a value of `Kind(elem, scalar)`, `float32`.
- **tag**: the foreign type a kind names in a matrix's type, `F32`.
- **scalar**: the Ernest type an element reads as, `Int` or `Float`.
- **left**, **right**: the two arguments of a function of two matrices, in order.
- **index**: a row's place, counted from 0.

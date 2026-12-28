# Design

How the library is arranged, stated as rules: its module, its types, what each function does and faults, and the glossary of its names. This is the program's normative document; where the code and this differ, this is corrected first, then the log, then the code (`CLAUDE.md`, *Who decides*). Each section has a test whose comment names it, `// design §n: ...`, and every `design §n` in a module's comment names a section; `make test` holds both. The repository holds `CLAUDE.md` and `docs/matrix_bugs.md`, which a release's archive does not carry.

## 1. What the library does

The library is one module, `Matrix`, over tonyrog/matrix, the matrix library for Erlang, whose NIF computes with SIMD kernels. It makes a matrix (§5), computes one from one or two others (§6), and reads one (§7).

A matrix's type names its two dimensions and its element kind (§2), so that a program whose matrices' dimension names or kinds do not fit is refused before it runs. Their sizes are values, checked where a matrix is made (§4, §5) and where two meet (§6).

The library keeps no process and holds no Erlang of its own. Each exported function is Ernest's, over private `foreign fn`s of the tonyrog/matrix functions its row of the table names. It closes these differences around the call:

- a matrix holds its kind, which tonyrog/matrix's holds as an atom (§2);
- a `Dim` is given as its size, `identity`'s twice, and `dimensions` answers `size/1`'s two sizes as `Dim`s;
- a matrix's elements are read at its kind's scalar (§3, §7);
- the checks of §3 to §6 are made before the call;
- `scale/2` takes the factor first;
- a derivative's second argument is the activation's answer for `sigmoid_prime/2` and `tanh_prime/2`, which read it alone, and the matrix itself for `relu_prime/2` and `leaky_relu_prime/2`, which read the first alone;
- a place counted from 1 is answered counted from 0, and `argmax/2`'s matrix of one row as a list (§7);
- `format/1`'s text is made a `String`.

No function answers a view, a matrix whose storage is another's or a single element repeated, on which tonyrog/matrix's arithmetic reads wrong (`matrix_bugs.md` 1 and 6): `transpose` calls `transpose_data/1`, and `constant` copies `constant/4`'s view into a matrix of its own.

`multiply/2` copies each column of a right matrix laid out by rows onto the stack of its scheduler, and a column of about 1 MiB ends the node (`matrix_bugs.md` 16). Where the inner dimension is above 65,536, `multiply` gives it the right matrix as the view `transpose/1` makes of the matrix's `transpose_data/1`, which `multiply/2` reads right and copies nothing of. The two answer the same elements.

`from_list/2` copies past the end of its elements where a row's bytes fill whole vectors of the NIF's and a column's do not, and a long row may end the node (`matrix_bugs.md` 17). Where the count of columns is divisible by a higher power of two than the count of rows is, `fromList` gives it the columns as its rows, and answers `transpose_data/1` of the matrix it makes. The copy then stays within the elements, whatever the kind and the vector's width.

| Function | tonyrog/matrix | What it answers |
|---|---|---|
| `dim(size, name)` | none | a `Dim` of the size, named by `name`'s type (§4) |
| `fromList(list, rows, cols, kind)` | `from_list/2`, and `transpose_data/1` for some sizes | the matrix of the rows of `list` (§5) |
| `constant(value, rows, cols, kind)` | `constant/4`, `copy/1` | a matrix whose every element is `value` |
| `identity(dimension, kind)` | `identity/3` | the identity matrix |
| `uniform(rows, cols, kind)` | `uniform/3` | a matrix of random elements from 0 up to 1 |
| `multiply(left, right)` | `size/1`, `multiply/2`; above 65,536 `transpose_data/1` and `transpose/1` too | the matrix product (§6) |
| `transpose(matrix)` | `transpose_data/1` | the transpose, sharing nothing with `matrix` |
| `left + right` | `size/1`, `add/2` | the sum, element by element |
| `left - right` | `size/1`, `subtract/2` | the difference, element by element |
| `left * right` | `size/1`, `times/2` | the product, element by element |
| `scale(matrix, factor)` | `scale/2` | each element times `factor` (§6) |
| `sigmoid(matrix)` | `sigmoid/1` | each element's logistic sigmoid |
| `sigmoidPrime(matrix)` | `sigmoid/1`, `sigmoid_prime/2` | each element's sigmoid derivative |
| `relu(matrix)`, `reluPrime(matrix)` | `relu/1`, `relu_prime/2` | each element's rectifier, and its derivative (§6) |
| `leakyRelu(matrix)`, `leakyReluPrime(matrix)` | `leaky_relu/1`, `leaky_relu_prime/2` | each element's leaky rectifier, and its derivative (§6) |
| `tanh(matrix)`, `tanhPrime(matrix)` | `tanh/1`, `tanh_prime/2` | each element's hyperbolic tangent, and its derivative (§6) |
| `softplus(matrix)`, `softplusPrime(matrix)` | `softplus/1`, `sigmoid/1` | each element's softplus, and its derivative (§6) |
| `sum(matrix)` | `sum/1` | the sum of the elements (§7) |
| `maximum(matrix)`, `minimum(matrix)` | `max/1`, `min/1` | the greatest and the least element (§7) |
| `argmax(matrix)`, `argmin(matrix)` | `argmax/1`, `argmin/1` | the place of the greatest and of the least element (§7) |
| `argmaxByColumn(matrix)` | `argmax/2`, `to_list/1` | each column's row of its greatest element (§7) |
| `toList(matrix)` | `to_list/1` | the rows' elements as lists (§7) |
| `size(matrix)` | `size/1` | the counts of rows and of columns (§7) |
| `dimensions(matrix)` | `size/1` | the `Dim`s of its rows and of its columns (§7) |
| `kind(matrix)` | none | its kind (§7) |
| `toString(matrix)` | `format/1`, then Erlang's `unicode:characters_to_binary/1` | the matrix as text (§7) |

A run puts tonyrog/matrix's `ebin` on the load path, and tonyrog/matrix finds its NIF in the `priv` beside it. Run without its `ebin`, a call faults with a cause such as `foreign function matrix:from_list/2: no module matrix on the load path`, and with its `ebin` and without a NIF that loads, with `foreign function matrix:from_list/2: matrix's on_load function failed` (report §12.3).

A call of tonyrog/matrix runs on the scheduler of the process that makes it until it ends, so a large `multiply` may hold other processes of its node for its time, one waiting on a timer among them, and the node's answer to SIGTERM.

## 2. The types

```
export abstract type Matrix(rows, cols, elem, scalar)

export abstract type Kind(elem, scalar)

export abstract type Dim(n)

export type I8
export type I16
export type I32
export type I64
export type F32
export type F64
```

A `Matrix(rows, cols, elem, scalar)` is a matrix of tonyrog/matrix: `rows` and `cols` name its dimensions (§4), `elem` tags its element kind and `scalar` is the Ernest type an element reads as (§3). The four are read from the type alone: the matrix holds its sizes and its kind as tonyrog/matrix holds them, and §4 and §5 make them agree with its type. A program names a dimension with a type of its own of one value, `type Feature = Feature`, and writes a matrix's type outside the module as `Matrix.Matrix(Feature, Sample, Matrix.F32, Float)`.

A `Matrix` holds tonyrog/matrix's matrix, a host value, so it is bound to its node (report §3.11), and its kind (§3). `Matrix`, `Kind` and `Dim` derive no equality, so outside the module `==` on two values of one of them is a type error (report §3.10, §4.4). `Io.show` writes a matrix as `<abstract>` outside the module (report §4.4); `toString` writes its elements (§7).

No function writes a matrix: each answers a new one and leaves its arguments as they were. A matrix held by several processes of its node is read by each as it was made.

A matrix lives while a process of its node holds it. Once none does, the host frees its elements after two things: a collection of the last process that held it, and that process then giving up its scheduler. The elements, held outside the process, bring neither nearer, nor does the time a call takes (`matrix_bugs.md` 13).

## 3. Element kinds

A `Kind(elem, scalar)` is the machine type of a matrix's elements. It holds tonyrog/matrix's atom for that type, its name as the table writes it, its check of an element against its range, and its reads of a matrix, each declared at its `scalar` and checked by the boundary (report §8.4): of its elements over `to_list/1`, and of its sum, greatest and least element over `sum/1`, `max/1` and `min/1`. It is bound to its node (report §3.11); a `Dim` is not. Its `elem` is a tag, a type of §2's block with no constructor, which no value has, and its `scalar` the Ernest type an element reads as.

| Kind | Type | An element | Range |
|---|---|---|---|
| `int8` | `Kind(I8, Int)` | a signed integer of 8 bits | −128 to 127 |
| `int16` | `Kind(I16, Int)` | a signed integer of 16 bits | −32,768 to 32,767 |
| `int32` | `Kind(I32, Int)` | a signed integer of 32 bits | −2³¹ to 2³¹ − 1 |
| `int64` | `Kind(I64, Int)` | a signed integer of 64 bits | −2⁶³ to 2⁶³ − 1 |
| `float32` | `Kind(F32, Float)` | an IEEE 754 binary32 | magnitude to 3.4028234663852886e38 |
| `float64` | `Kind(F64, Float)` | an IEEE 754 binary64 | every `Float` |

tonyrog/matrix's unsigned kinds, `uint8` to `uint64`, are not offered (`matrix_bugs.md` 5).

An element given outside its kind's range faults where it is given, with the element and the kind's name in the cause (§5), the element as `Int.toString` or `Float.toString` writes it.

A `Float` given for `float32` is held as the nearest binary32 and read as that value: 0.1 reads as 0.10000000149011612.

§6's arithmetic on an integer kind wraps modulo 2 to the power of the kind's bits: 100 + 100 in `int8` is −56. So does §7's `sum`, but on `int64` (§7).

On a float kind, a result beyond the kind's range is infinite in the host, and one of no number is NaN; `toList` and `toString` fault on such an element, `sum` on such an element or such an answer, and `maximum` and `minimum` on such an answer, the cause naming tonyrog/matrix's function and `badarg`, `foreign function matrix:to_list/1 raised error:badarg`. `maximum` and `minimum` may pass over an element that is NaN. Of a matrix that holds one, `argmax`, `argmin` and `argmaxByColumn` answer a place inside the matrix that no rule chooses. A zero of a float kind may be negative in the host, as −1.0 times 0.0 is: `toList` reads it as 0.0, and `toString` writes it as the host does (§7).

## 4. Dimensions

A `Dim(n)` holds a dimension's size, its count of rows or of columns, made by `dim(size, name)`, and `n` is the type of `name`, the dimension name: `let feature = Matrix.dim(100, Feature)`. A size is from 1 to 4,294,967,295: `dim` given less faults with the cause `a dimension's size is below 1`, and given more with `a dimension's size is beyond 4294967295`.

Every function that makes a matrix takes a `Dim` for each of its two dimensions, or one for both, `identity`'s, and the matrix's type names them: `uniform(feature, sample, Matrix.float32)` is a `Matrix.Matrix(Feature, Sample, Matrix.F32, Float)`. A matrix's size matches its type's names from when it is made, and §6's functions keep it so.

A value of any type names a `Dim` by its type, so `dim(100, "features")` and `dim(4, "samples")` are both a `Dim(String)`, of one name. A `Dim` that `dimensions` reads from a matrix (§7) holds the matrix's size and is of the name its type gives that dimension.

A program gives each dimension name one size. Two `Dim`s of one name may hold different sizes, which the types do not refuse, and a function of §6 given two matrices whose sizes do not fit faults (§6).

## 5. Making a matrix

A cause that counts writes its noun in the singular for 1: `the list has 1 row where its Dim is 4`.

`fromList(list, rows, cols, kind)` answers the matrix whose rows are the lists of `list`, in order, each row from its first column, each element converted as §3 says. It checks `list` in this order and faults at the first that does not hold: its count of rows against `rows`'s size, `the list has 3 rows where its Dim is 4`; each row's count of elements against `cols`'s size, from the first row, `row 2 has 3 elements where its Dim is 4`; and each element against the kind's range, row by row from the first and each row from its first column, `the element 300 at row 2, column 3 is outside int8's range`. A row and a column are named by their indexes (§7).

`constant(value, rows, cols, kind)` answers the matrix whose every element is `value`, a matrix of its own, and faults on a `value` outside the kind's range, `300 is outside int8's range`.

`identity(dimension, kind)` answers the square matrix of the dimension's size, 1 on its diagonal and 0 elsewhere, a `Matrix(n, n, elem, scalar)` for a `Dim(n)`.

`uniform(rows, cols, kind)` answers a matrix of random elements from 0 up to 1, drawn uniformly by tonyrog/matrix's own generator. A `float64` element is below 1. A `float32` element is a `float64` draw rounded to binary32, so it may be 1. No program can seed the generator, so the elements differ from run to run, and its state is 32 bits, so they serve for no secret. `uniform` takes a float kind alone, a `Kind(elem, Float)`.

A matrix the host cannot allocate faults, the cause naming tonyrog/matrix's function and `badarg`, `copy/1` for `constant`. At some sizes from 2^31 bytes on, the node ends in a segmentation fault instead, or the call answers a matrix whose elements are wrong, or one the host never allocated, whose `sum`, `maximum` and `minimum` run without end (`matrix_bugs.md` 8).

## 6. Arithmetic

| Function | Type |
|---|---|
| `multiply` | `(Matrix(rows, inner, elem, scalar), Matrix(inner, cols, elem, scalar)) -> Matrix(rows, cols, elem, scalar)` |
| `transpose` | `(Matrix(rows, cols, elem, scalar)) -> Matrix(cols, rows, elem, scalar)` |
| `Matrix.+`, `Matrix.-`, `Matrix.*` | `(Matrix(rows, cols, elem, scalar), Matrix(rows, cols, elem, scalar)) -> Matrix(rows, cols, elem, scalar)` |
| `scale` | `(Matrix(rows, cols, elem, scalar), scalar) -> Matrix(rows, cols, elem, scalar)` |
| `sigmoid`, `sigmoidPrime`, `relu`, `reluPrime`, `leakyRelu`, `leakyReluPrime`, `tanh`, `tanhPrime`, `softplus`, `softplusPrime` | `(Matrix(rows, cols, elem, Float)) -> Matrix(rows, cols, elem, Float)` |

`+`, `-` and `*` on two matrices are `Matrix.+`, `Matrix.-` and `Matrix.*`, members of `Matrix` (report §4.8); `*` is the product element by element, and the matrix product is `multiply`. A function of two matrices is `multiply` or one of the three members, its left and right its arguments or its operands in order, and the two are of one kind, which its type holds.

Each function of two matrices compares their sizes before the call, and faults where they do not fit, the sizes in its cause, its nouns as §5 writes them. `+`, `-` and `*` fault on two matrices of different sizes, `the matrices are 100 by 4 and 50 by 4`; `multiply` faults where the left's count of columns is not the right's count of rows, `the left matrix has 100 columns where the right has 50 rows`.

`transpose` answers a matrix of its own, which shares no storage with its argument.

`scale(matrix, factor)` answers each element times `factor`, and faults on a `factor` outside the matrix's kind's range, `300 is outside int8's range`.

Each function of the table's last row takes a float kind alone and answers for each element x: `sigmoid` σ(x) = 1 / (1 + e^(−x)), and `sigmoidPrime` σ(x)(1 − σ(x)); `relu` x where x > 0 and 0 elsewhere, and `reluPrime` 1 where x > 0 and 0 elsewhere; `leakyRelu` x where x > 0 and 0.1x elsewhere, and `leakyReluPrime` 1 where x > 0 and 0.1 elsewhere; `tanh` tanh(x), and `tanhPrime` 1 − tanh²(x); `softplus` ln(1 + e^x), infinite for an x above about 709.78 (§3; `matrix_bugs.md` 12), and `softplusPrime` σ(x).

## 7. Reading a matrix

A row is at an index counted from 0, the first row at 0, and so is a column.

`toList(matrix)` answers the matrix's rows as lists, from the first row, each row's elements from the first column, read by the matrix's kind: an `Int` each for an integer kind and a `Float` each for a float kind, a zero the host holds negative read as 0.0.

`toString(matrix)` answers the matrix as text, a line for each row from the first, each between `|` and `|` and ended by `\n`, its elements apart by a space and each right-aligned in its column: an `Int` whole and a `Float` rounded to two decimals, `|1.00 2.00|\n|3.00 4.00|\n`. A negative zero is written `-0.00`, and so is a negative element that rounds to zero.

`sum(matrix)` answers the sum of the matrix's elements, `maximum(matrix)` its greatest element and `minimum(matrix)` its least, each read by the matrix's kind, as `toList` reads an element.

`argmax(matrix)` and `argmin(matrix)` answer the place of the greatest and of the least element, `#(row, column)`, the first in row order where several are equal. `argmaxByColumn(matrix)` answers, for each column from the first, the row of its greatest element, the first where several are equal.

On an `int64` matrix, these six functions compute in binary64 (`matrix_bugs.md` 15). They are exact where every element is from −2^53 to 2^53 and, for `sum`, the elements' magnitudes add to at most 2^53. Elsewhere `sum` neither is exact nor wraps, `maximum` and `minimum` may answer a number that is no element, and the places may be another element's.

`size(matrix)` answers the matrix's count of rows and its count of columns, `#(rows, columns)`.

`dimensions(matrix)` answers the `Dim`s of the matrix's rows and of its columns, `#(Dim(rows), Dim(cols))` for a `Matrix(rows, cols, elem, scalar)`, each holding its size. `kind(matrix)` answers the matrix's kind, a `Kind(elem, scalar)`.

## Glossary

The names that recur in the module, one for each concept. A name the report states takes the report's; the names of the glossary of Ernest's `guide/style.md` hold here too.

- **tonyrog/matrix**: the Erlang library the module stands over, Tony Rogvall's, its Erlang module `matrix`.
- **matrix**: a value of `Matrix(rows, cols, elem, scalar)` (§2), and the subject of a function of one.
- **`rows`**, **`cols`**: the two type variables that name a matrix's dimensions, and the two `Dim`s a maker takes.
- **`elem`**: the type variable of a kind's tag.
- **dimension**: a matrix's rows or its columns, named in its type.
- **size**: a dimension's count, which a `Dim` holds (§4).
- **dimension name**: the type that names a dimension (§4).
- **kind**: an element kind, a value of `Kind(elem, scalar)`, `float32` (§3).
- **tag**: the type with no constructor that a kind names in a matrix's type, `F32` (§3).
- **scalar**: the Ernest type an element reads as (§3).
- **inner**: the dimension two matrices share in a product, the left's columns and the right's rows.
- **left**, **right**: the two arguments or operands of a function of two matrices, in order.
- **view**: a record of tonyrog/matrix whose storage is another matrix's, or one element repeated (§1).
- **index**: a row's or a column's place, counted from 0 (§7).

# Matrix

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Matrix is a typed matrix library for [Ernest](https://ernest-lang.org): a matrix's type names its two dimensions and its element kind. A program that multiplies two matrices whose dimensions' names do not fit, or that mixes two element kinds, is refused before it runs. It stands over [tonyrog/matrix](https://github.com/tonyrog/matrix), Tony Rogvall's matrix library for Erlang, whose NIF computes with SIMD kernels.

The module's page stands at [ernest-lang.org/packages/ernest-matrix/matrix.html](https://ernest-lang.org/packages/ernest-matrix/matrix.html). The page names its release, and `make doc` writes this checkout's under `build/doc/`.

A matrix of features by samples, of 32-bit floats, is a `Matrix.Matrix(Feature, Sample, Matrix.F32, Float)`. `F32` is the tag of the kind, 32-bit floats, and `Float` the Ernest type an element reads as. The matrix product reads as its type:

```
Matrix.multiply(left : Matrix(rows, inner, elem, scalar), right : Matrix(inner, cols, elem, scalar)) : Matrix(rows, cols, elem, scalar)
```

A program declares a type for each dimension, with one value of the same name: `type Hidden = Hidden`. It gives the dimension its size by `Matrix.dim` with that value, as the XOR example does:

```ernest
type Hidden = Hidden

let hidden = Matrix.dim(4, Hidden)
```

The sizes are values, known as the program runs and not when it is compiled. A function that makes a matrix takes its sizes from the `Dim`s it is given, and `fromList` faults where its list has others. Two `Dim`s of one name may still hold two sizes, so `Matrix.multiply`, `+`, `-` or `*` of two matrices whose sizes do not fit faults when it runs. No function changes a matrix: each answers a new one.

[`examples/first.ern`](examples/first.ern) is a whole program that multiplies a 2 by 3 matrix by a 3 by 2 and writes the product to the file it is given:

```ernest
//! A 2 by 3 matrix multiplied by a 3 by 2, the product written as text.
//!
//! Given a file's name, the program writes the product there.

type Row = Row

type Inner = Inner

type Column = Column

let row = Matrix.dim(2, Row)

let inner = Matrix.dim(3, Inner)

let column = Matrix.dim(2, Column)

export fn main() : Unit =
    match Os.arguments {
        [path] ->
            writeProduct(Path(path))
      | _ -> {
            Io.printlnError("usage: first path");
            Os.exit(2)
        }
    }

// Writes the product to the path, and ends with status 1 where it cannot.
fn writeProduct(path : Path) : Unit = {
    let left = Matrix.fromList([[1, 2, 3], [4, 5, 6]], row, inner, Matrix.int32);
    let right = Matrix.fromList([[1, 0], [0, 1], [1, 1]], inner, column, Matrix.int32);
    let text = Matrix.toString(Matrix.multiply(left, right));
    match Fs.write(path, String.toUtf8(text), 5000) {
        Right(Unit) ->
            Unit
      | Left(error) -> {
            Io.printlnError("first: cannot write \{path}: \{Io.errorText(error)}");
            Os.exit(1)
        }
    }
}
```

`make examples` runs it, and it writes `build/examples/first.txt`:

```text
| 4  5|
|10 11|
```

Once Matrix is installed, as *Using the library* says, a copy of the program outside the checkout builds and runs with `ern build first.ern` and `ern run first.erc product.txt`.

Beside the matrix product and the transpose, two matrices of one shape are added, subtracted and multiplied element by element with `+`, `-` and `*`, and a matrix is multiplied by a number with `Matrix.scale`. Five activations, `sigmoid`, `relu`, `leakyRelu`, `tanh` and `softplus`, each come with its derivative. A program reads a matrix back as a list of its rows by `Matrix.toList`, or as text by `Matrix.toString`. It also reads a matrix's size, its `Dim`s and its kind, and its sum, its greatest and least elements and their places.

The library has no read of a single element, row or column and no slice of a matrix. It has no division and no function mapped over the elements, no sum or mean by row or by column, no inverse or solver, and no seed for its random matrices.

The module page says what each function does, and the release archive carries it under `docs/modules/`. Two larger programs show it below: a network that learns XOR, where the types refuse a transpose in the wrong place, and 4096 points in a cube turning in a window, drawn with [Epx](https://github.com/joagre/ernest-epx).

## Using the library

`make install` in a checkout, or `ern install matrix-<version>.tar.gz` with an archive from the [releases](https://github.com/joagre/ernest-matrix/releases), installs Matrix and its manual page in the installation of the `ern` that runs. Before `ern install`, download the archive and its `.sha256` to one directory, and check the archive there with `sha256sum -c matrix-<version>.tar.gz.sha256`, since `ern install` checks no digest. A program built and run in a directory with no `package.conf` finds Matrix in that installation, and `man Ernest.Matrix` reads its page where that `ern`'s directory is on your `PATH`.

A project takes Matrix instead by an entry in its `package.conf`, the archive's URL and the digest its `.sha256` holds:

```json
{
  "ernest": "1.0.0",
  "packages": [
    {
      "name": "matrix",
      "version": "0.6.0",
      "url": "https://github.com/joagre/ernest-matrix/releases/download/v0.6.0/matrix-0.6.0.tar.gz",
      "sha256": "<the 64 hexadecimal digits of matrix-0.6.0.tar.gz.sha256>"
    }
  ]
}
```

`ernest` names the least release of Ernest your program is written for, and `ern build` refuses one earlier than the release Matrix needs. `sha256` is the first word of the archive's `.sha256` file.

Make the directory `lib/` in your project, and download the archive to `lib/matrix-0.6.0.tar.gz`. Then run `ern unpack`, which reads no network. It checks the archive's digest and unpacks the archive under `lib/`, and where the archive is missing it names the URL and the place. Your program's modules stand under `src/`: with `first.ern` there, `ern build src` builds it with Matrix, and `ern run build/first.erc product.txt` runs it (Ernest's guide §9.6).

Either way a program calls it as `Matrix` and needs nothing more: tonyrog/matrix's code and NIF come in the package.

The archive's NIF is built for Linux on x86-64 with SSE3, with glibc 2.14 or later. Neither `ern unpack` nor `ern install` checks the machine, so on any other they succeed, and so does `ern build`, without a word:

- **On x86-64 Linux with an older glibc**, or where the NIF does not load for another reason, the host warns of that as the program runs, and the first call that reaches the C faults. Build from a checkout of the release's tag there. `make install` enters the library into the installation, or `make release` writes an archive for that machine, which a program names in its `package.conf` by that archive's own digest.
- **On another processor**, the NIF does not load, with the same warning and fault. The C builds on x86-64 alone, so Matrix does not run there.
- **On x86-64 without SSE3**, the NIF loads, and the node ends when the NIF first runs an instruction of SSE3. Matrix does not run there.

No system but Linux has been tried.

## Learning XOR

[`examples/xor.ern`](examples/xor.ern) is a network of two layers that learns XOR by backpropagation. Its inputs are a `Matrix(Input, Sample, F32, Float)`, two inputs and a bias for each of the four samples, and its weights begin from fixed values, so every run writes the same outputs. Each step moves the weights by a learning rate of 0.1, through `Matrix.scale`. Its forward pass and its backward step, each matrix's type naming its dimensions:

```ernest
fn trained(count : Int,
           inputs : Matrix.Matrix(Input, Sample, Matrix.F32, Float),
           expected : Matrix.Matrix(Output, Sample, Matrix.F32, Float),
           hiddenWeights : Matrix.Matrix(Hidden, Input, Matrix.F32, Float),
           outputWeights : Matrix.Matrix(Output, Hidden, Matrix.F32, Float))
    : Matrix.Matrix(Output, Sample, Matrix.F32, Float) = {
    let hiddenSum = Matrix.multiply(hiddenWeights, inputs);
    let hiddenActivation = Matrix.sigmoid(hiddenSum);
    let outputSum = Matrix.multiply(outputWeights, hiddenActivation);
    let prediction = Matrix.sigmoid(outputSum);
    if count == 0 then
        prediction
    else {
        let outputDelta = (expected - prediction) * Matrix.sigmoidPrime(outputSum);
        let hiddenError = Matrix.multiply(Matrix.transpose(outputWeights), outputDelta);
        let hiddenDelta = hiddenError * Matrix.sigmoidPrime(hiddenSum);
        let hiddenStep = Matrix.multiply(hiddenDelta, Matrix.transpose(inputs));
        let outputStep = Matrix.multiply(outputDelta, Matrix.transpose(hiddenActivation));
        trained(count - 1,
                inputs,
                expected,
                hiddenWeights + Matrix.scale(hiddenStep, rate),
                outputWeights + Matrix.scale(outputStep, rate))
    }
}
```

Suppose the backward step transposes the wrong factor, and has `Matrix.multiply(Matrix.transpose(outputDelta), outputWeights)` in place of `Matrix.multiply(Matrix.transpose(outputWeights), outputDelta)`. The product is then a `Matrix(Sample, Hidden, ...)` where a `Matrix(Hidden, Sample, ...)` belongs. `Hidden` and `Sample` are both of size 4, so no size checked as the program runs would refuse it; its type does, when the program is compiled:

```text
examples/xor.ern:98:41: [type-mismatch] both operands of `*` must have the same type: expected Matrix.Matrix(Sample, Hidden, Matrix.F32, Float), found Matrix.Matrix(Hidden, Sample, Matrix.F32, Float)
97 |         let hiddenError = Matrix.multiply(Matrix.transpose(outputDelta), outputWeights);
98 |         let hiddenDelta = hiddenError * Matrix.sigmoidPrime(hiddenSum);
   |                           ----------- the left operand has type Matrix.Matrix(Sample, Hidden, Matrix.F32, Float)
   |                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   | = help: the types differ at Sample and Hidden
```

`make examples` builds it and runs it, and it writes `build/examples/xor.txt`, ending with status 1 where an output is not within 0.1 of XOR:

```text
XOR of 0 0, 0 1, 1 0 and 1 1:
|0.03 0.97 0.97 0.03|
```

## Points in a cube

[`demo/plot.ern`](https://github.com/joagre/ernest-matrix/blob/main/demo/plot.ern), in the repository, draws 4096 random points in a cube, turning a little each frame and pulsing, in perspective: a port of `start()` in Tony Rogvall's `epx_random_3d_plot.erl`, from [tonyrog/epx_demo](https://github.com/tonyrog/epx_demo). The points are a `Matrix(Four, Points, F32, Float)`, a column of x, y, z and w for each. Each frame turns, pulses and projects them by products with a `Matrix(Four, Four, F32, Float)`, and reads their rows once by `Matrix.toList`. It draws each point as a small square, the nearer the brighter.

One frame, which the program writes with no window when given only a file's name:

![4096 green points filling a cube seen from near a corner, in perspective, on black](assets/plot.png)

`demo/` has no `package.conf`, so Ernest builds the demo against the installation of the `ern` that builds it, and both libraries must be installed there first. `make demo` names each that is missing. `make install` enters Matrix. Epx's release archive, `epx-0.9.0.tar.gz`, and its checksum, `epx-0.9.0.tar.gz.sha256`, are on [its release page](https://github.com/joagre/ernest-epx/releases/tag/v0.9.0); check the archive first, since `ern install` checks no digest. Where only root may write the installation, each install runs under `sudo env PATH="$PATH"`, as *Building* says.

```
make install                          # in the checkout: enters Matrix into the installation of the ern make runs
sha256sum -c epx-0.9.0.tar.gz.sha256  # where you saved the two files: checks epx's archive
ern install epx-0.9.0.tar.gz          # there too: enters Epx into the same installation
make demo                             # in the checkout: builds demo/plot.ern and runs it in a window
```

Epx's NIF needs X11 at run time, on Debian the packages `libx11-6` and `libxcb1`. The window is 1280 by 960 pixels and reads no event, not even a click on its close button: it closes when the program ends. Press Enter in the terminal `make demo` runs in, and the program writes its last frame to `build/demo/plot.ppm` and ends.

Given only a file's name, the program writes one frame there and opens no window, as the picture above was made. In `demo/`, once both libraries are installed: `ern build --source-root . --build-root /tmp/plot plot.ern`, then `ern run /tmp/plot/plot.erc /tmp/plot/frame.ppm`. `demo/` stands in the checkout of the package Matrix, and `--source-root .` has `ern build` take it as a program of its own.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`: the release this repository's `package.conf` names, `ern 1.0.0`, or a later one with the same major number. A release of Ernest with a higher major number may refuse the library or change what it does. Before you use one, wait for a release of the library written for it. `ERN=path/to/ern make` names another `ern`, and its directory stands first on `PATH` for everything the build starts. A checkout also needs a C compiler and Erlang's headers, for tonyrog/matrix's NIF. There `make test`, `make install`, `make format` and `make release` need git too, and `make release` needs `sha256sum` and `strip`. Clone the repository with `--recursive`, since tonyrog/matrix is a git submodule under `erl/`, and to a path with no space in it, since tonyrog/matrix's own `make` does not build in one that holds a space.

Where only root may write, as under `/usr/local`, run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours. Run `make uninstall` as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack. Where you built with `ERN=path/to/ern`, each `sudo` line ends with the same `ERN=path/to/ern`.

```
make            # builds: tonyrog/matrix under erl/ by its own make, then the library compiled
make lib        # tonyrog/matrix under erl/ built by its own make, and laid out in ebin/ and priv/
make test       # in a checkout: the check of the layout, every module's tests, the examples,
                # a build and a run of a program that depends on this one, and the check of the
                # documents
make examples   # each program of examples/ built and run, what it writes under build/examples/
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make format     # lays every module out, as make test checks
make release    # in a checkout: make test, then the archive, build/matrix-<version>.tar.gz, and its
                # checksum beside it; needs an ern from a release, not a development build, and every
                # change committed
make install    # builds, then enters the library, its manual pages and its license notices
                # into the installation of the ern that runs, by ern install
make uninstall  # takes the library and its pages out of that installation, by ern uninstall
make clean      # removes what the build wrote, and leaves the archives under lib/
make demo       # in a checkout: demo/plot.ern built against the installation and run in a window
```

Each target that builds the library stops under an `ern` older than the release `package.conf` names, with a line that names both releases.

From the release 0.5.0 on, `VERSION` in a checkout between releases names the release the checkout works toward, with `-dev` after it, `0.6.1-dev`. `make install` there installs the build as that version. `make release` refuses there, since another program's `package.conf` can name only a release.

`make release` carries what is built under `erl/`, and any package under `lib/`, as they stand. It does not check that git tracks each source under `erl/`, or that `package.conf` names each package under `lib/`. An archive to publish is therefore made in a fresh clone.

`make lib` builds tonyrog/matrix under `erl/` by its own `make`, its NIF too, into its `ebin` and `priv`, and that build warns twice that `export_all` is enabled, a setting of tonyrog/matrix's own source. `make lib` then copies that `ebin` and `priv` to `ebin/` and `priv/` at the top, as the archive holds them. A program that links the built checkout as its `lib/matrix` loads them from there.

tonyrog/matrix's NIF is compiled for x86-64 with SSE3. In a checkout, the tests and the examples find tonyrog/matrix's code and NIF by `--libs-dir erl`, so an example built by `make examples` runs by hand as `ern run --load-path build --libs-dir erl examples/build/xor.erc out.txt`. An unpacked archive carries both as its own `ebin` and `priv`, and the line there leaves out `--libs-dir erl`.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/`, where `man -M build/man Ernest.Matrix` shows the module's page. The archive carries the module pages under `docs/modules/` and the manual pages under `docs/man/man3/`, which `man -M docs/man` reads in the unpacked archive. `make clean` also removes `ebin/` and `priv/` at the top, and leaves what tonyrog/matrix's own `make` built under `erl/`.

## The documents

`src/matrix.ern` is the library's root module, and [`docs/design.md`](docs/design.md) its design; in the repository, `docs/README.md` says what each other document is. [`CHANGES.md`](CHANGES.md) says what each release changes, and what a user of the release before must change.

The tests live in the modules they test, which `make test` runs. `tools/` holds the checker of the documents, which `make test` runs last.

Report a security hole privately, through the *Security* tab of [the repository](https://github.com/joagre/ernest-matrix), *Report a vulnerability*, and not in an issue.

## License

Matrix is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). tonyrog/matrix, which the release archive carries compiled, has no license file yet. Some of its C sources name a file `COPYRIGHT` for their terms, which its repository lacks. Its author, Tony Rogvall, has given permission for it to be carried here, and will add a license. [`ACKNOWLEDGMENTS.md`](ACKNOWLEDGMENTS.md) names the people the library stands on.

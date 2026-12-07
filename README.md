# Matrix

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Matrix is a typed matrix library for [Ernest](https://ernest-lang.org): a matrix's type names its two dimensions and its element kind, so that a program that multiplies two matrices whose dimensions' names do not fit, or that mixes two element kinds, is refused before it runs. It stands over [tonyrog/matrix](https://github.com/tonyrog/matrix), Tony Rogvall's matrix library for Erlang, whose NIF computes with SIMD kernels.

A matrix of features by samples, of 32-bit floats, is a `Matrix.Matrix(Feature, Sample, Matrix.F32, Float)`, `F32` the element kind's tag and `Float` the type an element reads as, and the matrix product reads as its type:

```
Matrix.multiply : (Matrix(m, k, e, s), Matrix(k, n, e, s)) -> Matrix(m, n, e, s)
```

A program names each dimension as a type of its own of one value, and gives its size by `Matrix.dim` with that value, as the XOR example does:

```ernest
type Hidden = Hidden

let hidden = Matrix.dim(4, Hidden)
```

Every function that makes a matrix checks it against those sizes where it runs. A name is the value's type, so two sizes named by strings, `Matrix.dim(4, "hidden")`, are of one name, and the types refuse nothing between them. Two `Dim`s of one name may hold two sizes, so a product of two matrices whose sizes do not fit faults when it runs. No function changes a matrix: each answers a new one.

Beside the matrix product and the transpose, two matrices of one shape are added, subtracted and multiplied element by element with `+`, `-` and `*`, and a matrix is multiplied by a number with `Matrix.scale`. Each activation a network takes, `sigmoid`, `relu`, `leakyRelu`, `tanh` and `softplus`, comes with its derivative. A matrix reads back as its rows, by `Matrix.toList`, as text, and as its size, its `Dim`s, its kind, its sum, its greatest and least elements and their places.

The module page says what each function does: `make doc` writes it under `build/doc/`, and the release archive carries it under `docs/modules/`. Two programs show it below: a network that learns XOR, where the types refuse a transpose in the wrong place, and 4096 points in a cube turning in a window, drawn with [Epx](https://github.com/joagre/ernest-epx).

## Using the library

`make install` in a checkout, or `ern install matrix-<version>.tar.gz` with an archive from the [releases](https://github.com/joagre/ernest-matrix/releases), enters Matrix into the installation of the `ern` that runs, where a program started outside a package finds it. A project names it in its `package.conf` instead, by the archive's URL and the digest its `.sha256` holds, and `ern unpack` puts it under `lib/` from the archive saved there as `lib/matrix-<version>.tar.gz` (Ernest's guide §9.6). Either way a program calls it as `Matrix` and needs nothing more: tonyrog/matrix's code and NIF come in the package. The archive's NIF is a binary for Linux on x86-64, built for the release, and loads nowhere else; a checkout compiles it with SSE3, for x86-64 alone.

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

Moving the transpose that carries the output's error back through its weights, `Matrix.multiply(Matrix.transpose(outputDelta), outputWeights)` in place of `Matrix.multiply(Matrix.transpose(outputWeights), outputDelta)`, makes a `Matrix(Sample, Hidden, ...)` where a `Matrix(Hidden, Sample, ...)` belongs. `Hidden` and `Sample` are both of size 4, so no size checked as the program runs would refuse it; its type does, when the program is compiled:

```text
examples/xor.ern:99:41: both operands of `*` must have the same type: expected Matrix.Matrix(Sample, Hidden, Matrix.F32, Float), found Matrix.Matrix(Hidden, Sample, Matrix.F32, Float)
98 |         let hiddenError = Matrix.multiply(Matrix.transpose(outputDelta), outputWeights);
99 |         let hiddenDelta = hiddenError * Matrix.sigmoidPrime(hiddenSum);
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

[`demo/plot.ern`](https://github.com/joagre/ernest-matrix/blob/main/demo/plot.ern), in the repository, draws 4096 random points in a cube, turning a little each frame and pulsing, in perspective: a port of `start()` in Tony Rogvall's `epx_random_3d_plot.erl`, from [tonyrog/epx_demo](https://github.com/tonyrog/epx_demo). The points are a `Matrix(Four, Points, F32, Float)`, a column of x, y, z and w for each, drawn by `Matrix.uniform` and centered on the origin by subtracting a `Matrix.constant`. The turn, the pulse and the eye's projection are each a `Matrix(Four, Four, F32, Float)`, and the camera's place a `Matrix(Four, One, F32, Float)`. Multiplied by a row of ones, a `Matrix(One, Points, F32, Float)` made by `Matrix.constant`, the camera stands beside every point, a `Matrix(Four, Points, F32, Float)` to subtract. Each frame takes four products and a difference, reads the projected points' rows once by `Matrix.toList`, and draws each point as a small square, the nearer the brighter.

One frame, as the program writes it when given only a file's name:

![4096 green points filling a cube seen from near a corner, in perspective, on black](assets/plot.png)

It runs in a directory with no `package.conf`, so that Ernest builds it against the installation's packages, into which you enter both libraries. `make install` enters Matrix. Epx's release archive, `epx-0.4.0.tar.gz`, and its checksum, `epx-0.4.0.tar.gz.sha256`, are on [its release page](https://github.com/joagre/ernest-epx/releases/tag/v0.4.0); check the archive first, since `ern install` checks no digest. Where only root may write the installation, each install runs under `sudo env PATH="$PATH"`, as *Building* says.

```
make install                          # enters Matrix into the installation of the ern that runs
sha256sum -c epx-0.4.0.tar.gz.sha256  # checks epx's archive, where you saved the two files
ern install epx-0.4.0.tar.gz          # enters Epx into the same installation
make demo                             # builds demo/plot.ern and runs it in a window
```

Epx's NIF needs X11 at run time, on Debian the packages `libx11-6` and `libxcb1`. The window is 1280 by 960 pixels and reads no event, its close button among them, so it closes when the program ends: press Enter in the terminal `make demo` runs in, and the program writes its last frame to `build/demo/plot.ppm` and ends.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`, of the release `package.conf` names or a later one, `ern 0.13.0`, and, in a checkout, git; `make release` needs `sha256sum` too. Before Ernest's 1.0 a later release may refuse the library, and the library is then brought to that release. Where an earlier release is found, `ern build` names both; an `ern` before 0.11.0 stops `make` sooner, at `ern unpack`, with `ern: no job unpack`. `ERN=path/to/ern make` names another `ern`: its directory stands first on `PATH` for everything the build starts, so whatever names `ern` by its name, a test or an example's shell, runs that one too. A file not called `ern` is not reached this way.

Where `make install` writes where only root may, into the installation of the `ern` that runs, `/usr/local` among them, `make` runs first as yourself and `sudo env PATH="$PATH" make install` after it, so that nothing in the checkout is compiled again and its files stay yours. `make uninstall` runs as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack, and where you built with `ERN=path/to/ern`, each line ends with it.

```
make            # builds: tonyrog/matrix under erl/ by its own make, then the library compiled
make test       # in a checkout: the layout, every module's tests, test/ and the examples where they exist,
                # a dependent's build of the library, then the documents and the design's citations,
                # refusing any paragraph past 150 words, any comment or
                # text a user reads that names the project's history,
                # any command whose description stands without its #,
                # and any Ernest block of the README that no module holds
make examples   # each program of examples/ built and run, what it writes under build/examples/
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make release    # with a release of ern and each file it carries committed: the
                # archive, build/matrix-<version>.tar.gz, and its checksum beside it
make install    # builds, then enters the library into the installation of the ern that runs, by ern install
make uninstall  # takes the library out of that installation, by ern uninstall
make demo       # in a checkout: demo/plot.ern built against the installation and run in a window
```

Clone with `--recursive`: tonyrog/matrix is a git submodule under `erl/`, which `make lib` builds there by its own `make`, its NIF among it, with its `ebin` and `priv`, which the tests and the examples take by `--libs-dir erl`: an example built by `make examples` runs by hand as `ern run --load-path build --libs-dir erl examples/build/xor.erc out.txt`. Its NIF needs a C compiler and the Erlang headers, and is compiled for x86-64 with SSE3. `lib/` holds the packages `package.conf` names, and it names none.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/`; a library's archive carries the module pages under `docs/modules/` and the manual pages under `docs/man/man3/`, which `man -M` reads. `make format` lays the modules out. `make clean` removes what the build wrote and each package `ern unpack` wrote beside its archive, and leaves the archives, a link under `lib/` and what tonyrog/matrix's own `make` built under `erl/`.

## The documents

`src/matrix.ern` is the library's root module, and [`docs/design.md`](docs/design.md) its design; in the repository, `docs/README.md` says what each other document is.

The tests live in the modules they test, which `make test` runs; `test/`, where it exists, holds tests run end to end, with the checkout as their working directory, and `tools/` the checker of the documents; `make test` runs them too.

`make test` reads the project's history by its own forms, and lets a bare word through. A comment names no milestone, step or item followed by a number, whatever it counts; no finding by its name after the word "finding"; neither the plan's file nor the findings'; and no date written year, month and day. It may cite a log entry by its title, `the log's *Title*`. A line of this README, of `CHANGES.md` or of a module under `src/` names no milestone, step or item followed by a number. In the repository, `docs/release.md` gives a release's note its rules, the lines of `CHANGES.md` under a heading such as `## 1.2.0, 2026-11-23`; `make test` refuses there a date outside the heading, a finding, either file, a log entry, and a cold, code, document, independent or security reader.

## License

Matrix is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). tonyrog/matrix, which the release archive carries compiled, has no license yet: its author, Tony Rogvall, has given permission for it to be carried here, and will add a license. [`ACKNOWLEDGMENTS.md`](ACKNOWLEDGMENTS.md) names the people the library stands on.

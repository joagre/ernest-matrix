# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.

- **`List` joins a list of lists by no name a newcomer tries, and says nothing where one is tried.** Found by the release review of 0.4.0 (`findings.md`, K28). Under `ern 0.16.0`, this program is refused `f.ern:2:14: [unknown-name] unknown name List.flatten`, with no help, and `List.concat` alike, where 0.16.0 helps other languages' habits, `Nil`, `xs[0]` and `panic` among them. `List`'s page says nowhere that `List.flatMap(xs, fn(x) = x)` joins a list of lists:

  ```ernest
  export fn main() : Unit = {
      let xs = List.flatten([[1], [2, 3]]);
      Io.println(Io.show(xs))
  }
  ```

  Principle 1, least surprise; a second function would cost principle 2, so the ask is a word, not a function. The ask: `List.flatten` and `List.concat` refused with the help ``a list of lists is joined by `List.flatMap(xs, fn(x) = x)` ``, or `List`'s page saying so beside `flatMap`.

- **A manifest may name an earlier release than a package it names is written for, and `ern` says nothing.** Found by the release review of 0.4.0 (`findings.md`, K30). A project whose `package.conf` says `"ernest": "0.15.0"` and names an archive of Matrix whose own manifest says `"ernest": "0.16.0"` passes `ern unpack` and `ern build src` under `ern 0.16.0` without a word. Under `ern 0.15.0` the same project is refused, `ern build: package.conf: matrix 0.3.0 is written for ern from 0.16.0, and this is ern 0.15.0`. Report §11.9 tests a manifest's `ernest` against the running `ern` alone, so the project's claim to be written for 0.15.0 is false and seen only where 0.15.0 runs. Principle 3, nothing invisible. The ask: `ern unpack` and `ern build` refuse a root manifest whose `ernest` is earlier than a named package's, naming both releases, as they refuse a running `ern` too early.

- **An installed package goes unfound in a package whose manifest does not name it, and the refusal does not say why.** Found by the release review's round of 0.4.0 (the log, *The release 0.4.0*).

  With Matrix entered into the installation by `ern install`, a project whose `package.conf` is `{"ernest": "0.16.0", "packages": []}` holds this module in its `src`. Under `ern 0.16.0`, `ern build src` refuses it, `src/first.ern:4:13: [unknown-module] no module Matrix under the source root or on the load path`, and the same module built in `src`, where no manifest stands, builds:

  ```ernest
  type Row = Row

  export fn main() : Unit = {
      let m = Matrix.identity(Matrix.dim(2, Row), Matrix.int32);
      Io.println(Matrix.toString(m))
  }
  ```

  Report §11.2 gives the ending that says what the job read only where the job read no root package of its own. So nothing names the manifest, or says that a package does not read the installation's packages. Principle 3, nothing invisible. The ask: where a root package's manifest names no package of the missing module's name and the installation's package holds one, the refusal says so, `package.conf names no package matrix; the installed one is read only outside a package`.

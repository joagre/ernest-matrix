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

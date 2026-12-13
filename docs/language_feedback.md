# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.


- **A prefix `-` on a type that declares `-` but no `negate` is refused as "`-` is not defined on T", which names neither negation nor the `negate` member to declare.** Found by the release review of 0.2.0 (`findings.md`, K18).

  Carried 2026-12-13 as Ernest's 90.
- **`ern install` of a package at the installed version that does not build ends "matrix 0.1.0 does not build, and matrix 0.1.0 stays", which reads as a contradiction.** Found by the release review of 0.2.0 (`findings.md`, K19).

  Carried already as Ernest's 78, from Http's release review, whose ask names the installed copy where the versions are one.
- **A refusal of a bound value names the foreign type that binds it, which may be private to another module and on no page.** Found by the round of the release review of 0.2.0: a matrix captured by `Peer.compute` is refused as holding `Matrix.HostMatrix`.

  Carried 2026-12-13 as Ernest's 91.
- **No page says what a foreign function over a long native call holds: report §12 names schedulers for the host's long native calls, and not that an ordinary one runs on its caller's scheduler and may hold other processes and a termination.** Found by the release review of 0.2.0 (`docs/log.md`, *The release 0.2.0's review*, K2), and asked of Ernest on the user's word.

  Carried 2026-12-13 as Ernest's 92.
- **Guide §9.6 says `man Ernest.Leaf` shows an installed package's page, which holds only where that installation's `bin` is on `PATH`.** Found by the release review of 0.2.0 (K12), and asked of Ernest on the user's word.

  Carried 2026-12-13 as Ernest's 93.
- **A type whose field names an unknown type is dropped whole, so each use of it is refused with an error that contradicts its declaration: "Kind has no field name", "unknown constructor Kind".** Found moving to 0.14.0, where `Optional` became `Option` (`docs/log.md`, *The template's 0.13.14 to 0.14.1*).

  Carried 2026-12-13 as Ernest's 94.

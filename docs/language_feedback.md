# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.

- **Whether a top-level binding of another module's abstract type is generalized depends on the type's hidden representation.** Found writing `design.md` §4, which no longer meets it since `dim` takes the name as a value (`docs/log.md`, *A dimension named by a value*).

  Carried 2026-12-06 as Ernest's 66.
- **A negative zero from foreign code reaches the program through a type variable, which report §3.1 says a program never holds.** Found by the design read of 2026-12-06.

  Carried 2026-12-06 as Ernest's 67. Its verdict, not taken, is agreed: a zero from foreign code is 0.0 where a check meets it, and `toList` reads through one (`design.md` §3, §7).
- **Report §12.3 writes a raising foreign function's cause as `foreign function m:f/n raised ...`, and does not say what follows `raised`.** Found by the design read of 2026-12-06.

  Carried 2026-12-06 as Ernest's 68.
- **Report §3.11 does not say whether a declared type holds a foreign type that is only a phantom argument.** Found by the design read of 2026-12-06.

  Carried 2026-12-06 as Ernest's 69.
- **Report §4.8 requires an operator member's two operands to be one type with the same arguments, so a matrix product whose type chains the shapes cannot be `*`.** Found by the step back of 2026-12-06.

  Carried 2026-12-06 as Ernest's 70. Its verdict, not taken, is agreed: an operator's two operands are tied where it stands, which inference rests on (principle 5), and `multiply` refuses shapes that do not chain as `*` would; `*` is the product element by element (`design.md` §6).

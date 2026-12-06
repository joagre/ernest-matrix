# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and a path in it is reported at the paragraph's first line.
- **A matrix whose byte count overflows crashes the VM.** Two sizes within the library's bound whose product times the element's bytes passes 2^64, `identity` of a `Dim` of 2,147,483,648 in `float64`, end the VM in tonyrog/matrix's allocation (`matrix_bugs.md` 8), where a matrix only too large for the machine faults with `badarg` (design §5). It must be built on purpose: no matrix a machine holds comes near it.
- **The unsigned kinds are missing.** `uint8` to `uint64` wait for tonyrog/matrix to fix `multiply/2` on them (`matrix_bugs.md` 5, design §3); the six signed and float kinds hold every example.
- **No product of a number and a matrix.** A learning rate other than 1, or any scaling, is `multiplyElementwise` with a `constant` of the matrix's shape, which checks the number against the kind (design §5, §6); tonyrog/matrix's `scale/2` is not offered, since neither example needs it.

# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and a path in it is reported at the paragraph's first line.
- **A matrix whose byte count overflows crashes the VM.** Two sizes within the library's bound whose product times the element's bytes passes 2^64, `identity` of a `Dim` of 2,147,483,648 in `float64`, end the VM in tonyrog/matrix's allocation (`matrix_bugs.md` 8), where a matrix only too large for the machine faults with `badarg` (design §5). It must be built on purpose: no matrix a machine holds comes near it.
- **The unsigned kinds are missing.** `uint8` to `uint64` wait for tonyrog/matrix to fix `multiply/2` on them (`matrix_bugs.md` 5, design §3); the six signed and float kinds hold every example.
- **No `softmax`.** tonyrog/matrix's normalizes over the whole matrix, where a batch wants each column, and its derivative raises (`matrix_bugs.md` 10).
- **No sum, greatest or least element along an axis.** tonyrog/matrix reads them from the wrong memory (`matrix_bugs.md` 9); a bias's gradient over a batch is a product with a column of ones made by `constant`.
- **No `topk`, `sort` or `linear`.** `topk` raises on a row (`matrix_bugs.md` 11), and `linear` is the identity.
- **No function of one matrix beside the activations**: `negate`, `abs`, `sqrt`, `exp`, `square`, `reciprocal`, `pow`.
- **No element-wise division, remainder, greatest, least, comparison or bitwise operation of two matrices.**
- **No element, row, column or submatrix, read or set.** tonyrog/matrix makes them as views, which its arithmetic reads wrong (`matrix_bugs.md` 1, 2, 6).
- **No determinant or inverse, no convolution or pooling, no normal distribution, and no fold.**
- **`softplus` is infinite for an element above about 709.78**, so reading the answer faults (design §3), where ln(1 + e^x) is about x (`matrix_bugs.md` 12).

# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.


- **A foreign function whose NIF does not load is told in two raw logger reports before its fault, and the fault's cause gives no reason.** `examples/first.ern` of Matrix, run in a checkout with tonyrog/matrix's NIF moved out of its `priv`, prints two identical `=WARNING REPORT====` blocks, `The on_load function for module matrix returned: {error,{load_failed,"Failed to load NIF library: '.../priv/matrix_nif.so: cannot open shared object file: No such file or directory'"}}`, and then `First.main faulted: foreign function matrix:from_list/2: matrix's on_load function failed`, whose cause does not carry the host's reason. Guide §9.6 has the host say why: it does so only in its raw reports, twice. Principle 3, nothing invisible: the reason is the fault's, and belongs in its cause, once. Found by the release review of 0.3.0 (`findings.md`, K14).

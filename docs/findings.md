# Findings

The release review of 0.3.0, on `d4b1477`: K, the cold reader, alone, over the README's diff since `v0.2.0`, as for a patch, on the user's word; the module pages changed only in their `since` lines and their generator's. A line each until it is done, dropped or planned; K's whole list stands below the lines.

## The lines

- K1. The README's `make test` line no longer names the layout, which `make test` checks first. The template's sentence, dropped there in its `16e4b06` and taken at 0.14.2: sent to the template's session on 2026-12-20.
- K2. `make release` without git ends in `git: not found`, where `make install` without git, and `make release` without `sha256sum` or `strip`, each say a sentence. The template's Makefile: sent to the template's session on 2026-12-20.
- K3. The README's `package.conf` example names `"ernest": "0.14.0"`, where the library now needs 0.15.0. The release writes the example for 0.3.0: its version, its URL and `"ernest": "0.15.0"`.
- K4. The NIF paragraph never says plainly that Matrix runs on x86-64 alone. The template's paragraph: sent to the template's session on 2026-12-20.
- K5. Its second sentence, read twice: an x86-64 without SSE3 is both "elsewhere" and "a processor that lacks an instruction", when the node ends is unsaid, and "the NIF's module" may read as `Matrix`. Sent to the template's session on 2026-12-20.
- K6. Its first sentence, read twice: "Ernest does not check it" has no clear antecedent. Sent to the template's session on 2026-12-20.
- K7. Its last sentence, read twice: "its own digest" is the archive's, and "Where the C builds" names no machine. Sent to the template's session on 2026-12-20.
- K8. *Building*'s "`strip` where `ERL_PRIV` names anything" names a variable the README never introduces, and for Matrix it always names the NIF. Sent to the template's session on 2026-12-20.
- K9. *Building*'s "from 0.14.0 at its first step" reads first as "0.14.0 and later". Sent to the template's session on 2026-12-20.
- K10. `make clean`'s "what the build wrote, `ebin/` and `priv/` at the top, and" reads as an apposition. Matrix's sentence: rewritten.
- K11. "a checkout linked under another program's `lib/`" leaves its steps to guess. Matrix's sentence: it names the build first and `lib/matrix`.
- K12. Line 7's "module pages" beside line 82's "module page". Dropped: the site holds an index and the module's page, and line 82 names the copies a checkout and the archive hold.
- K13. Plain `make` with no git prints tonyrog/matrix's `git: No such file or directory` and writes an empty `vsn`. Dropped: a checkout is made with git, so a first user does not meet it.
- K14. Ernest's: a NIF that does not load is told in two raw logger reports before the fault, whose cause, `matrix's on_load function failed`, gives no reason. A line of `language_feedback.md`, carried at the release.
- K15. Ernest's: `ern format --check` prints only the module's path. Dropped, as 0.2.0's K20: the page says what it prints.

## K's list

K's report as handed back, on `d4b1477`, with its own numbering: its defects 1 to 3 are K1 to K3 above, its clarity 1 to 10 are K4 to K13 in the order K4, K5, K6, K7, K8, K9, K10, K11, K12, K13, and its Ernest's 1 and 2 are K14 and K15.

### Defects

1. README 189–190, the `make test` comment. It now reads "every module's tests, test/ and the examples …, a dependent's build of the library, and the check of the documents". The new comment dropped "the layout", but `make test` still runs `ern format --check src tools examples` and fails on a module not laid out. Shown by: add two spaces to `let row = …` in `examples/first.ern`, then `make test` prints `examples/first.ern` and `make: *** [Makefile:203: test] Error 1`. Fix: put "the layout," back at the head of the comment.
2. README 183, "make release need[s] git too". The claim holds, but the failure has no sentence. Without git on `PATH`, `make release` prints only `/bin/sh: 1: git: not found` and `make: *** [Makefile:446: release] Error 1`. `make install` says "make install in a checkout asks git which files it tracks, and git did not answer"; `make release` without `sha256sum` says "…writes the archive's checksum with sha256sum, which is not on PATH"; without `strip`, "…strips the debug information from each .so of priv/ with strip, which is not on PATH". Fix: give `make release` the same kind of sentence when git is missing.
3. README 92's project example says `"ernest": "0.14.0"`, while 183 says the library needs 0.15.0. A project that copies the example and builds with ern 0.14.2 is refused: `ern build: package.conf: matrix 0.2.0 is written for ern from 0.15.0, and this is ern 0.14.2`. Fix: write `"ernest": "0.15.0"` in the example.

### Clarity

1. README 108, which machines Matrix runs on. The paragraph never says plainly that Matrix runs on x86-64 only; a reader on ARM has to work it out from "The C builds on x86-64 alone" and "Where the C builds…". Fix: add "On any other processor Matrix does not run."
2. README 108, sentence 2, read twice. An x86-64 without SSE3 is both "elsewhere" and "a processor that lacks an instruction", so the two clauses disagree for it. It does not say when the node ends, at load or at the first such instruction. "The NIF's module" reads as Ernest's `Matrix` rather than the Erlang `matrix`. Fix: split it into two sentences, one per case.
3. README 108, sentence 1, read twice. In "and Ernest does not check it", "it" has no clear antecedent. Fix: "and neither `ern unpack` nor `ern install` checks the machine."
4. README 108, last sentence, read twice. In "which a program names by its own digest", the "its own" belongs to the archive. "Where the C builds" names no machine: by the paragraph's own terms, x86-64 that is not Linux, or has glibc older than 2.14. Fix: "…which a project's package.conf names by that archive's digest", and name the machines.
5. README 183, "and `strip` where `ERL_PRIV` names anything", read twice. `ERL_PRIV` is a Makefile variable the README never introduces; here it always names `matrix_nif.so`, so `make release` always needs strip. Fix: "and `make release` needs `sha256sum` and `strip`."
6. README 183, "from 0.14.0 at its first step, and from 0.11.0 to 0.13.0 …", read twice. "From 0.14.0" first reads as "0.14.0 and later". Fix: "a 0.14 at its first step, a 0.11 to 0.13 only once …".
7. README 202, read twice. "removes what the build wrote, ebin/ and priv/ at the top, and each package …": the comma reads as an apposition. Fix: "removes what the build wrote, among it ebin/ and priv/ at the top, and …".
8. README 200, "a checkout linked under another program's lib/". The steps had to be guessed from guide §9.6: `make` in the checkout first, then `ln -s <checkout> lib/matrix`, keeping a package.conf entry. Fix: "a checkout, once built, linked as lib/matrix".
9. README 7 against 82. Line 7 says "The module pages stand at …", 82 says "The module page says …" and gives two other places for it; Matrix has one module. Fix: one word, and one sentence naming all three places.
10. README 183 implies plain `make` needs no git. That holds, but on a clean `erl/` tonyrog/matrix's own make prints `make[2]: git: No such file or directory` and writes `{vsn,""}` into its `matrix.app`. Fix: say it is harmless, or keep git in the needs.

### Ernest's

1. A NIF that fails to load is reported in raw Erlang logger output, twice: two identical `=WARNING REPORT====` blocks, `The on_load function for module matrix returned: {error,{load_failed,"Failed to load NIF library: '…/priv/matrix_nif.so: cannot open shared object file: No such file or directory'"}}`, and only then `First.main faulted: foreign function matrix:from_list/2: matrix's on_load function failed`, which does not carry the reason. For a binary built for another machine, simulated by patching the ELF machine field, the host's reason says "No such file or directory" though the file is there. Guide §9.6 promises only that "the host says why".
2. `ern format --check`, on failure, prints only the module's path, with no word that the module is not laid out; inside `make test` a reader sees a bare path and then `Error 1`.

### Not tried

The node ending on a processor without an instruction the NIF uses (no emulator); "The C builds on x86-64 alone", only in part (`clang -target aarch64-linux-gnu -msse3` refuses `-msse3`); `make install` and `make release` on macOS; an `ern` before 0.11.0 or after 0.15.0; `make demo`, which opens a window.

### Claims that held

Line 7's page answers and lists `Matrix`, its page reading "Since matrix 0.1.0" and "Since matrix 0.2.0", and still "For ernest-matrix 0.2.0". Line 106: `first.ern` built and ran after `make install` and from a project over the archive. Line 108: the NIF needs `GLIBC_2.14` at most and `libc.so.6` alone, uses SSE to SSE3 only, and with its machine field patched `ern unpack`, `ern build` and `ern install` were silent and the first call faulted; `make install` entered the library and `make uninstall` took it out; a project naming `make release`'s archive by its digest ran it. Line 145 matches 0.15.0's refusal byte for byte.

Line 183: 0.14.0 and 0.14.2 stop at `ern unpack` naming both releases, 0.13.0 and 0.12.0 after building `erl/`, at `ern build src`; without git `make test`, `make install` and `make release` fail and plain `make` builds; `sha256sum` and `strip` missing each stop `make release` with a sentence; `ERN=` names another `ern`. Lines 189 and 190, 193, 200, 202 and 208 hold as written.

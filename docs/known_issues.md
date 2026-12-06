# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and a path in it is reported at the paragraph's first line.
- **The template's `make test` passes a path the template has and a copy lacks.** A file a copy takes whole that names the entry module or the launcher by the template's name, `template/`, or another path a copy renames or removes, passes here and is refused at the copy's first `make test`. None names one: `tools/docs.ern` names `template/log.md` as a string, not a backticked path, only to leave it out of the paths it checks, which in a copy leaves nothing out. `template/release.md`'s fourth step runs a copy's first `make test` before each tag, so a copy that takes a tag does not meet it; a copy made from `main` between a push and its tag can.

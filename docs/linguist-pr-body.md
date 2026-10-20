Add Kleio language

## Description

Kleio is a structured notation for transcribing historical sources
(parish registers, notarial acts, household rolls, …), used since the
1990s in academic historical research and currently by the
[Timelink](https://github.com/time-link) system (descended from Manfred
Thaller's Kleio). Projects transcribe sources into Kleio files which are
translated into a relational model for prosopographical and network
analysis.

Files use the `.kleio` extension; `.cli` is the legacy extension,
still widespread in long-running projects (the format predates the
`.kleio` extension). The distinctive `fonte$`/`source$` root group makes
Kleio files easy to distinguish from other `.cli` content (shell/CLI
scripts).

- Grammar: dedicated repo [time-link/kleio-grammar](https://github.com/time-link/kleio-grammar)
  (MIT; also bundled in the Time Link VSCode extension). Maintainer is
  reachable for grammar fixes.
- Extensions `.kleio` and `.cli` were previously unclaimed, so no
  heuristic changes are needed.

## Checklist:

- [x] **I am adding a new language.**
  - [x] The extension of the new language is used in hundreds of repositories on GitHub.com.
    - Search results for each extension:
      - `.kleio` + Kleio keyword: https://github.com/search?type=code&q=NOT+is%3Afork+path%3A*.kleio+fonte
        (UPDATE COUNTS BEFORE OPENING)
      - `.cli` + Kleio keyword (`fonte$` root group): https://github.com/search?type=code&q=NOT+is%3Afork+path%3A*.cli+%22fonte%24%22
        (UPDATE COUNTS BEFORE OPENING)
  - [x] I have included a real-world usage sample for all extensions added in this PR:
    - Sample source(s):
      - Transcription of the 1714 baptism register of São Silvestre da Lousa, Portugal, from the Time-Link reference corpus (© Joaquim Carvalho)
    - Sample license(s):
      - MIT
  - [x] I have included a syntax highlighting grammar: https://github.com/time-link/kleio-grammar
  - [x] I have added a color
    - Hex value: `#5c7f81`
    - Rationale: muted archival teal, evoking aged manuscripts — fitting
      for a historical-transcription format; the value was unused in
      Linguist at the time of submission.
  - [ ] I have updated the heuristics to distinguish my language from others using the same extension.
    - Not applicable: neither `.kleio` nor `.cli` was claimed by any
      language before this PR, so there is nothing to disambiguate.

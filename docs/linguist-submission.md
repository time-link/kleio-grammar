# Linguist submission kit

Everything needed to add Kleio to
[GitHub Linguist](https://github.com/github-linguist/linguist), so that
`.kleio` / `.cli` files are detected and ` ```kleio ` fenced blocks are
highlighted on GitHub.

## STATUS (2026-10-20): prepared, held pending usage evidence

- ✅ Grammar repo live: https://github.com/time-link/kleio-grammar (MIT)
- ✅ Complete PR branch built with the official pipeline (Docker
  `grammar-compiler`, `licensed`, `sort-submodules`, `update-ids`):
  **`joaquimrcarvalho/linguist` branch `kleio-language`** (commit
  `42fd0eb`) — languages.yml entry (language_id 1013388658), grammar
  submodule, grammars.yml registration, license cache, vendor/README.md
  line, `samples/Kleio/sample.cli`.
- ⛔ **Not opened** — usage evidence fails Linguist's popularity bar
  ("hundreds of repositories", dominant users/orgs discounted):

  | Query | Files | Distinct repos |
  | --- | --- | --- |
  | `extension:cli "fonte$"` | 1,160 | ~13 |
  | — in joaquimrcarvalho repos | ~794 | 10 |
  | — outside the account | 366 | 3 (all `time-link` org) |
  | `extension:kleio` | 7 | few |

- ▶️ **To open when usage grows** (external repos in the hundreds):
  verify counts with the queries above, then:

  ```bash
  gh pr create --repo github-linguist/linguist \
    --head joaquimrcarvalho:kleio-language \
    --title "Add Kleio language" \
    --body-file docs/linguist-pr-body.md
  ```

  (PR body prepared in [linguist-pr-body.md](linguist-pr-body.md); update
  the search-result counts before opening.)

## How the branch was built (for reference / rebuild)

1. `git clone --depth 1 https://github.com/github-linguist/linguist.git`
2. Fork on GitHub; `git remote add origin <fork>`
3. Branch `kleio-language`; add the `languages.yml` entry (below), no id
4. `script/add-grammar https://github.com/time-link/kleio-grammar`
   (needs Docker + Ruby ≥ 3.1 + `brew install cmake`; with system Ruby
   only the Docker part succeeds — finish with `bundle exec licensed
   cache -c vendor/licenses/config.yml`, add the vendor/README.md line,
   `script/sort-submodules`)
5. `cp samples/sample.cli samples/Kleio/sample.cli`
6. `script/update-ids` (generated `language_id: 1013388658`)

## 1. languages.yml entry

To add to `lib/linguist/languages.yml` (alphabetical position: between
`Kotlin`/`Kotlin Script` and `KRL`):

```yaml
Kleio:
  type: data
  color: "#5c7f81"
  extensions:
    - ".kleio"
    - ".cli"
  tm_scope: source.kleio
  ace_mode: text
  aliases:
    - kleio
```

Notes:

- `type: data` — Kleio is a structured transcription/data-entry notation,
  not a programming language. (`markup` is the alternative argument, but
  `data` fits the SOM nature — see the Timelink docs.)
- `.kleio` first (primary extension), `.cli` second (legacy).
- `ace_mode: text` — no Ace mode exists; required fallback.
- Color `#5c7f81` (muted archival teal) is free; adjust to taste.

## 2. Grammar

The grammar lives in this repository (`Kleio.tmLanguage`, scope
`source.kleio`). **This repo must be pushed to GitHub first**, e.g. as
`time-link/kleio-grammar`.

In the Linguist fork:

```bash
script/add-grammar https://github.com/time-link/kleio-grammar
```

The script analyzes the grammar and adds the submodule; any problems it
reports must be fixed here (the grammar repo), not in Linguist.

## 3. Sample

Copy `samples/sample.cli` to `samples/Kleio/` in the Linguist fork. It is
real-world material (1714 baptism register, São Silvestre da Lousa,
Portugal) from the Time-Link reference corpus, © Joaquim Carvalho,
licensed MIT for this purpose.

## 4. Usage evidence (the gating requirement)

Linguist's CONTRIBUTING requires, assessed via GitHub code search
(excluding forks):

- **2,000+ files** indexed in the past year for extensions that appear
  multiple times per repo — this is the bar that applies to `.kleio` /
  `.cli`, since Kleio projects contain many source files each;
- results spread across distinct `user/repo` (not dominated by one user).

Queries to run and link in the PR (code search, past year):

```
path:*.kleio          → https://github.com/search?q=path%3A*.kleio&type=code
path:*.cli "fonte$"   → https://github.com/search?q=path%3A*.cli+%22fonte%24%22&type=code
```

The second query disambiguates `.cli` files that are not Kleio (shell/CLI
scripts). If the counts fall short of the threshold, the PR will be
rejected — gather more public Kleio corpora first (university projects
using Kleio/Timelink beyond the `time-link` org help, because Linguist
filters dominant users with `-user:`).

## 5. PR checklist (in the Linguist fork)

1. Fork `github-linguist/linguist`, branch e.g. `kleio-language`.
2. Add the `languages.yml` entry (§1) — do **not** set `language_id`.
3. `script/add-grammar https://github.com/time-link/kleio-grammar`.
4. Add `samples/Kleio/sample.cli` with license attribution (§3).
5. Run `script/update-ids` to generate the numeric id.
6. Open the PR **using the template** (it must be filled in or the PR is
   not reviewed), attaching the search evidence from §4.

## 6. Draft PR description

> **Add Kleio language**
>
> Kleio is a structured notation for transcribing historical sources,
> used by the Timelink system for historical research (universities of
> Coimbra etc.); it descends from Manfred Thaller's Kleio (1980s). Files
> use `.kleio`, with `.cli` as a legacy extension still common in
> long-running projects.
>
> - Grammar: https://github.com/time-link/kleio-grammar (MIT, dedicated
>   repo; bundled in the Time Link VSCode extension)
> - Sample: from the Time-Link reference corpus (1714 parish register),
>   © Joaquim Carvalho, MIT
> - Search evidence: `<paste counts from §4>`
> - No extension conflicts: `.kleio` and `.cli` are unclaimed; no
>   heuristic needed
> - Color `#5c7f81` is currently unused

## 7. After the merge

- Kleio files get the language bar / stats on GitHub, and ` ```kleio `
  fences highlight.
- Switch the Kleio code fences in
  `timelink-kleio/docs/ontology/*.md` from plain ` ``` ` to
  ` ```kleio ` (the TODO in `docs/ontology/index.md` roadmap).

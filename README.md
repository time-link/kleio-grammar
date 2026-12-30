# Kleio TextMate Grammar

> [!TIP]
> Part of **[Timelink](https://github.com/time-link/timelink-py)** — docs: <https://time-link.github.io/timelink-docs/> · translator: [timelink-kleio](https://github.com/time-link/timelink-kleio) · VS Code extension: [timelink-vscode](https://github.com/time-link/timelink-vscode)

TextMate/VSCode grammar for [Kleio notation](https://time-link.github.io/timelink-docs/),
the source-transcription language of the
[Timelink](https://github.com/time-link) system for historical research
(based on Manfred Thaller's Kleio).

- **Scope:** `source.kleio`
- **Language id:** `kleio`
- **Extensions:** `.kleio` (current), `.cli` (legacy), `.rpt` (translation reports)

This is the canonical home of the grammar. It is also bundled in the
[Time Link VSCode extension](https://github.com/time-link/timelink-vscode)
(`publisher: time-link`), and is the grammar submitted to
[GitHub Linguist](https://github.com/github-linguist/linguist) so that
Kleio files and ` ```kleio ` fenced code blocks are highlighted on GitHub.

## What gets highlighted

| Kleio construct | Example | Scope |
| --- | --- | --- |
| Group name | `fonte$`, `n$`, `ls$` | `entity.name.type` |
| Group core (positional values) | `n$filipa/f` | `entity.name.function` |
| Named element | `/obs=…`, `/tipo=…` | `keyword` |
| Id-like elements | `/id=…`, `/mesmo_que=…`, `/same_as=…` | `keyword` + `variable.other.constant` |
| Original reading | `%lousa vila` | `comment.original` |
| Note | `#cargo: padre` | `comment.note` |
| Double-quoted strings | `"…"` | `string.quoted.double` |
| Report warnings/errors (`WARNING:`/`ERROR:`) | | `invalid.deprecated` / `invalid.illegal` |

## Installation

**VSCode:** install the *Time Link Bundle* extension (`time-link.kleio`),
which bundles this grammar.

**Sublime Text / TextMate:** copy `Kleio.tmLanguage` into your Packages
directory.

## Origin and license

Derived from the grammar originally shipped with the Time Link VSCode
extension. MIT licensed — see [LICENSE](LICENSE).
The sample in `samples/` is from the Time-Link reference corpus of
Portuguese parish records, © Joaquim Carvalho, MIT.

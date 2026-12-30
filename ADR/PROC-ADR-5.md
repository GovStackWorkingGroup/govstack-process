---
title: Tags in the Markdown pages of a publication
status: proposed
date: 2026-11-18
decision-makers:
  - Technical Committee
consulted:
  - Editorial Committee
  - Architecture Committee
  - Working Groups that own Building Block specifications
informed:
  - All Working Groups
---
<!-- markdownlint-disable-next-line MD025 -->
# Tags in the Markdown pages of a publication

## Context and Problem Statement

Publications are written in Markdown and compiled into a book (`chapters/compiling_publications.md`). Plain CommonMark covers most of a page, but authors also need a few things it cannot express: a callout set apart from the text, the same example in several languages, a numbered procedure, an API operation shown in place.

GitBook, where the specifications were written until now, provides these as tags: `{% hint style="info" %} … {% endhint %}`. The pages already use them. In the local copies of `bb-file-management` (`main`), `bb-payments` (`beta2.0template/3.0version`), `bb-wallet` (`feat/v2.0`) and the Specification Framework (`feat/functionalities_extensions_capabilities`):

| Tag | Uses | Notes |
|---|---|---|
| `hint` | 44 | 28 `info`, 14 `success` |
| `openapi` | 21 | `src` points into `.gitbook/assets/` |
| `openapi-operation` | 9 | `spec="wallet-bb-api"` names a spec stored in GitBook's settings, not a file in the repository |
| `tabs`, `tab` | 4, 9 | |
| `swagger` | 3 | GitBook's older form of `openapi` |

Nothing in the GovStack Process says which of these a page may use. The compiler currently warns on every GitBook tag and leaves it as text (`page_parser#req-6` in `publications-compiler`), so a hint shows in the book as `{% hint style="info" %}`. The renderer is Astro Starlight, and the compiler keeps checking separate from rendering: the renderer reads a bundle written by the checker, never the repository (`publications-compiler/plan/decisions.md`, D2 and D3). Whatever syntax is chosen must not tie a publication to one rendering engine.

Which syntax may a page use for content that CommonMark cannot express, and which constructs does it cover?

## Decision Drivers

* **Existing pages.** Pages moved from GitBook keep their meaning, with as little rewriting as possible.
* **Independent of the engine.** The syntax says what the content is, not how one engine renders it. Replacing Starlight must not mean rewriting every publication.
* **Checkable.** The compiler can check every construct: required attributes, nesting, and links and paths inside it, with the same rules as the rest of the page.
* **Archival.** The book of a version is a fixed record. Nothing in it loads content from elsewhere that can change after release.
* **Readable on GitHub.** Working Groups review pages in pull requests, where GitHub shows the source rendered as Markdown.
* **Small.** A short, closed list that the Editorial Committee can review, not every construct some tool offers.

## Considered Options

1. **No tags.** Pages use CommonMark, GitHub tables and Mermaid only. The compiler warns on any tag, and Working Groups rewrite them as plain Markdown.
2. **A closed set of GitBook tags.** Keep the GitBook syntax, and accept the tags in the list below. The compiler checks them and refuses the others.
3. **Generic directives.** Use the directive syntax of CommonMark's generic directives proposal, as MyST, Docusaurus and remark do: `:::note … :::`. Convert the existing tags once.
4. **GitHub alerts and HTML.** Use GitHub's `> [!NOTE]` alerts for callouts and HTML (`<details>`) for the rest. Drop tabs, steps and in-place API operations.
5. **Engine components (MDX).** Pages import and use the renderer's components directly: `<Aside type="note">`.

### The set under option 2

| Tag | Use | Note |
|---|---|---|
| `hint` | Callout | `style` is `info`, `success`, `warning` or `danger` |
| `tabs`, `tab` | Alternatives the reader picks between | Printed one after the other |
| `stepper`, `step` | Numbered procedure | |
| `code` | Title and line numbers for one code block | |
| `content-ref` | Card that links to a page or another publication | Checked like any link |
| `file` | Download | The file is under `assets/` |
| `embed` | External content | Shown as a link, never embedded |
| `openapi` | One API operation, shown in place | The file is under `resources/`. The operation is named by `operationId`, or by `path` and `method` |
| `include` | Text shared by several pages | Files of the same repository only |
| `raw` | Literal `{%` in text | From Liquid |

Not accepted: `swagger` (replaced by `openapi`), `columns` (layout only), `updates` (belongs in the release notes). The compiler warns on these and keeps their content. `abstract` is left to a separate decision.

## Decision Outcome

*To be completed by the Technical Committee.*

Proposed by the author: option 2. It keeps the 44 hints and the tabs as they are, and turns the `openapi` tags into a checked link between a requirement's `api_operation_id` and its operation. The compiler parses the tags and writes them into the bundle in one fixed form. A change of renderer then only changes how that form is rendered, which answers the main objection to keeping GitBook's syntax.

### Consequences

If option 2 is chosen:

* The GovStack Process gains a chapter, *Writing Pages* (`chapters/writing_pages.md`, proposed with this record), that sets what a page may contain: Markdown, front matter, links, images, diagrams and the accepted tags. *Compiling Publications* points to it and adds a common check. The compiler's page and tag requirements then have a source to cite.
* The Specification Framework says that the body of a requirement file follows *Writing Pages*, and that a specification shows its API operations with `openapi`, whose `src` defaults to `resources/api.yml`.
* `publications-compiler` implements `requirements/tag_parser.md` and `renderer#req-27` to `req-35`, and deprecates `page_parser#req-6`.
* Working Groups move files that tags point to out of `.gitbook/assets/`: OpenAPI files to `resources/`, other files to `assets/`.
* `openapi-operation spec="…"` cannot be resolved, because `spec` names something stored in GitBook, not a file. Working Groups rewrite it as `openapi operation="…"`, which in a specification needs no `src`.
* `bb-template` shows each accepted tag once, in a sample page.

### Confirmation

Confirmed by the Technical Committee, after consulting the Editorial Committee on the list of tags. The compiler confirms it in practice: it reports every tag outside the list.

## Pros and Cons of the Options

### Option 1: No tags

* Good, because it is the simplest: nothing new to specify, check or render.
* Good, because every page reads the same on GitHub as in the book.
* Bad, because the 44 hints become blockquotes or plain paragraphs and lose their meaning.
* Bad, because tabs and API operations have no replacement, so content is cut or duplicated.

### Option 2: A closed set of GitBook tags

* Good, because pages from GitBook keep working, apart from paths under `.gitbook/`.
* Good, because the set is closed and each tag is checked, so the Editorial Committee knows what a book can contain.
* Good, because the checker writes a fixed form to the bundle, so the renderer can be replaced without touching publications.
* Bad, because GitHub shows tags as raw text in pull requests.
* Bad, because the syntax belongs to GitBook and is not a standard. GovStack has to define it in *Compiling Publications*.

### Option 3: Generic directives

* Good, because the syntax is used by several tools (MyST, Docusaurus, remark), and Starlight already reads it for its asides (`:::note`).
* Good, because it is shorter to write than paired open and end tags.
* Bad, because every existing tag has to be converted, in every specification.
* Bad, because the generic directives proposal is not part of CommonMark and its implementations differ in detail.
* Bad, because GitHub shows directives as raw text too, so it gains nothing over option 2 there.

### Option 4: GitHub alerts and HTML

* Good, because callouts render on GitHub and in the book alike.
* Bad, because alerts have five fixed types and cannot hold a title.
* Bad, because tabs, steps and API operations are dropped, or written in HTML that the compiler cannot check like Markdown.
* Bad, because every existing tag has to be converted.

### Option 5: Engine components (MDX)

* Good, because the renderer's components can be used without limits.
* Bad, because every publication is then tied to Starlight, which the separation of checking and rendering (D3) rules out.
* Bad, because MDX is JavaScript. A mistake in a page breaks the build instead of producing a diagnostic, and the compiler cannot check it without running it.

## Open Questions

1. **GitHub alerts as well.** Should the compiler also accept `> [!NOTE]` and the other GitHub alerts as hints, so that callouts render in pull requests? That gives two ways to write the same thing.
2. **`openapi-operation`.** Proposed answer: not accepted. A specification has one API file, `resources/api.yml` (Specification Framework, *Requirements*, *Interaction types*), so `openapi` with `src` defaulting to it covers the case, and a second tag for the same thing is not needed.
3. **Where included files live.** Proposed answer: next to the pages that include them, not listed in `toc.yml`, so the repository layout does not change. The compiler does not report an unlisted file that a listed page includes.
4. **`abstract`.** Is it a tag, a front matter field, or `abstract` in `metadata.yml`, which already exists?

## More Information

The proposed chapter is `chapters/writing_pages.md`. The candidate list, and the checks the compiler would run, are in `publications-compiler/requirements/tag_parser.md`. Related: D2 and D3 in `publications-compiler/plan/decisions.md`, on the renderer and the bundle.

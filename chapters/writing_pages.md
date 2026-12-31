---
title: Writing Pages
status: draft
---

A page is a Markdown file listed in `toc.yml`. This chapter sets what a page may contain: the Markdown it is written in, its front matter, its links, images and diagrams, and the tags it may use for what Markdown cannot express. The compiler checks every page against these rules and reports what does not follow them. The rules are also stated as requirements in the core of the Specification Framework (`govstack:spec`), which every publication follows.

The chapter sets syntax only. The files and metadata of every publication are set by the Specification Framework. How to write the content of a publication depends on its type: the Specification Framework sets it for specifications, Crafting GovStack Terminologies for terminologies, and the chapters of this publication for the other types.

The tags in *Tags* below are proposed in PROC-ADR-5 and apply once it is accepted.

## Markdown

Pages are written in [CommonMark](https://spec.commonmark.org/), with three additions from GitHub Flavored Markdown: tables, task lists and fenced code blocks. Pages are UTF-8.

A page renders the same in the book as on GitHub, apart from the tags below, which GitHub shows as text.

## Front matter

A page may start with YAML front matter between two lines `---`:

```yaml
---
title: Writing Pages
---
```

A page may use the keys `title`, `status`, `authors` and `references`. `title` is the title of the page. Without it, the title is the first level-1 heading, and without one, the file name.

A specification's requirement files have more keys, set in the Specification Framework, *Modules and Functionalities*, *Functionalities*. Any other key is reported as a warning.

## Links

- **Between pages.** Link to another page with its path relative to the current page: `[Publication Tracks](publication_tracks.md)`. The compiler rewrites the link to the rendered page. A link to a page that is not listed in `toc.yml` is reported, because that page is not rendered and the link would break.
- **To another GovStack publication.** Link with its identifier and, optionally, a fragment: `[Wallet](govstack:spec:bb:wallet)`, `[requirement 4](govstack:spec:bb:wallet#req-4)`. The compiler resolves the identifier to the latest version of the publication (`govstack_namespaces.md`).
- **Outside GovStack.** Link with an absolute `https` URL.

A link to a file that does not exist, or to a path outside the repository, is an error.

## Images and files

Images, and any other file a page uses, are kept in `assets/`. A page refers to them from the root of the repository, with a path that starts with `/`:

```markdown
![Intake flow](/assets/diagrams/intake_flow.png)
```

The same path works from a page in any folder, and GitHub resolves it the same way when browsing the repository. A path relative to the page, such as `../assets/intake_flow.png`, still works but is reported, with the `/assets/…` form to use instead.

Each publication keeps its own `assets/`. A page does not use the files of another publication: it links to that publication instead. Each version of the book holds its own copy of `assets/`, so changing a file in a later version does not change an earlier book.

## Diagrams

Draw diagrams as fenced code blocks with the language `mermaid`. The book renders them as diagrams; GitHub does too.

````markdown
```mermaid
flowchart LR
  draft --> candidate --> accepted
```
````

Prefer Mermaid to an image of a diagram: it can be reviewed and changed in a pull request.

## Tags

A tag marks content that Markdown cannot express. The syntax is the one GitBook uses, so pages moved from GitBook keep their meaning. The list of tags is closed: the compiler accepts the tags below and reports any other.

A tag is alone on its line. A tag that holds content is closed by `{% end<name> %}`:

```markdown
{% hint style="warning" %}
This API is deprecated and will be removed in the next major version.
{% endhint %}
```

Attributes are written `key="value"`. The content of a tag is Markdown, and its links and images follow the rules above. Tags are not read inside code.

### hint

A callout set apart from the text. `style` is `info` (the default), `success`, `warning` or `danger`. The book shows them as *Note*, *Tip*, *Caution* and *Danger*.

```markdown
{% hint style="info" %}
A requirement without an `id` is not normative.
{% endhint %}
```

### tabs

Alternatives the reader picks between, such as one example in several languages. Each `tab` has a `title`. A printed book shows every tab, one after the other.

```markdown
{% tabs %}
{% tab title="JSON" %}
…
{% endtab %}
{% tab title="YAML" %}
…
{% endtab %}
{% endtabs %}
```

### stepper

A numbered procedure in which a step holds more than one paragraph, such as a step with a code block.

```markdown
{% stepper %}
{% step %}
Copy `bb-template`.
{% endstep %}
{% step %}
Fill in `metadata.yml`.
{% endstep %}
{% endstepper %}
```

### code

A title and line numbers for one code block. It holds exactly one fenced code block. `lineNumbers` is `true` or `false`; `overflow` is `wrap` or `scroll`.

````markdown
{% code title="metadata.yml" lineNumbers="true" %}
```yaml
name: Wallet
```
{% endcode %}
````

### content-ref

A card that links to another page, or to another publication. `url` follows the rules of *Links*. The card shows the title of the target.

```markdown
{% content-ref url="publication_tracks.md" %}
[Publication Tracks](publication_tracks.md)
{% endcontent-ref %}
```

### file

A file for the reader to download. `src` follows the rules of *Images and files*. The optional content is its caption.

```markdown
{% file src="/assets/charter_template.docx" %}
Charter template
{% endfile %}
```

### embed

External content, such as a video. The book never loads content from elsewhere, because a released book must not change after release: an embed is shown as a link to `url`, with its caption.

```markdown
{% embed url="https://www.youtube.com/watch?v=…" %}
Introduction to GovStack
{% endembed %}
```

### openapi

One operation of an API, shown in place from its OpenAPI file. `src` is an OpenAPI 3 file under `resources/`. Name the operation by its `operationId` with `operation`, or by `path` and `method`.

```markdown
{% openapi src="/resources/api.yml" operation="listCredentials" %}
```

In a specification, `src` defaults to `resources/api.yml`, the API file set by the Specification Framework, so `{% openapi operation="listCredentials" %}` is enough. The book links the operation to every requirement whose `api_operation_id` names it.

### include

Text shared by several pages, kept once. The path names a Markdown file of the same repository. Keep the file next to the pages that include it, and do not list it in `toc.yml`: it is rendered as part of each page that includes it.

```markdown
{% include "/chapters/shared_notice.md" %}
```

### raw

Text that contains `{%` and is not a tag. The content is shown as written.

## Moving from GitBook

| GitBook | Here |
|---|---|
| Files under `.gitbook/assets/` | Move them to `assets/`, or OpenAPI files to `resources/`, and change the paths to `/assets/…` or `/resources/…` |
| `<figure><img src=".gitbook/assets/…">` | `![caption](/assets/…)` |
| `{% swagger %}` | `{% openapi %}` with `src`, `path` and `method` |
| `{% openapi-operation spec="…" %}` | `{% openapi src="/resources/…" operation="…" %}`, without `src` in a specification. `spec` names an API stored in GitBook, which the compiler cannot read |
| `{% columns %}`, `{% updates %}` | Not accepted. The compiler keeps their content and drops the tags |
| `SUMMARY.md` | `toc.yml` (Specification Framework, *Repository and Compilation*, *Table of Contents*) |

## To be decided

- [ ] **Front matter.** What `status`, `authors` and `references` mean on a page, and how they relate to `authors.yml` and `introduction/references.md`.
- [ ] **Links to other publications.** The `govstack:` form with a fragment resolves to the latest version. A pinned form is proposed in PROC-ADR-4.
- [ ] **`abstract`.** GitBook pages use `{% abstract %}`. Whether it becomes a tag, a front matter key, or is covered by `abstract` in `metadata.yml`.

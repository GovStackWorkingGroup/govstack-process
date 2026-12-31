---
title: GovStack Namespaces
---

GovStack Namespaces give every object that GovStack refers to a stable identifier: publications,
Working Groups, teams and persons. This chapter sets the rules for forming identifiers. The
identifiers that have been issued are recorded in the GovStack Index (`govstack_index.md`).
The kinds of publication are described in `govstack_publications.md`.

## Anatomy of an identifier

An identifier is a sequence of segments separated by colons:

```text
govstack:<class>[:<node>]:<name>
```

| Segment | Meaning | Example |
|---|---|---|
| `govstack` | The root. Every identifier starts with it. | `govstack` |
| class | The kind of object. For publications, the publication type. | `spec`, `ra`, `wg`, `person` |
| node | Optional. A subdivision of the class. | `bb` in `govstack:spec:bb:wallet` |
| name | The object itself. Lowercase letters, digits and hyphens. | `wallet`, `cfid`, `architecture` |

A publication's identifier is written in the `urn` field of its `metadata.yml`. It names the
publication, not one version of it. Versions are listed in the same file, under `versions`.

The identifier also decides where the publication is served (see *Publication URLs*).

## Publication namespaces

| Publication type | Scope | Namespace | Conformance subject | Extension | Option | Publication path |
|---|---|---|---|---|---|---|
| GovStack Process | GovStack publications, publication tracks and Working Groups | `govstack:process` | none | `publication` | `process` | `/process/` |
| Reference Architectures | PAERA, the GovStack Architecture and Domain Reference Architectures | `govstack:ra:` | none | `publication` | `reference-architecture` | `/ra/<name>/` |
| Specification Framework | Rules for every GovStack publication | `govstack:spec` | publications | `normative` | `specification-framework` | `/specification-framework/` |
| Cross-Functional Requirements | The cross-functional baseline every Building Block inherits | `govstack:spec:cfr` | software | `normative` | `cross-functional-requirements` | `/cfr/` |
| Building Block Specifications | Base namespace for Building Block specifications | `govstack:spec:bb:` | software | `normative` | `building-block` | `/bb/<name>/` |
| Guides | Guidance for implementing a GovStack offering in a specific context | `govstack:guide:` | none | `publication` | `guide` | `/guide/<name>/` |
| Terminologies | Crafting GovStack Terminologies, and the shared terminologies written under it | `govstack:terminology` | specifications | `publication` | `terminology` | `/terminologies/` |

The extension is the part of the Specification Framework (`govstack:spec`) that the publication
follows: `normative` if it states requirements, `publication` if it does not. The option holds what is
particular to its type. They apply together with the core of the framework, which every publication
follows, and the compiler checks both (see the framework's *Technical
Overview*).

## Publication URLs

The URL of a publication is derived from its identifier, the `urn` in its `metadata.yml`. Nobody
chooses it, and no other field sets it. The compiler applies these rules:

1. **The namespace gives the path.** Find the namespace of the `urn` in the table above and take its
   *Publication path*. A namespace that ends in a colon matches an identifier with exactly one more
   segment, the name. Any other namespace matches only the identical identifier, so `govstack:spec`
   gives a path to the Specification Framework and to nothing below it.
2. **`<name>` is the last segment of the `urn`.** `govstack:spec:bb:wallet` gives `/bb/wallet/`, and
   `govstack:ra:architecture` gives `/ra/architecture/`.
3. **The domain is not part of the rule.** Every publication is served on the same publication
   domain. It is a setting of the publication site, the variable `PAGES_DOMAIN`, so that it can
   change without a change to any publication or to this chapter.
4. **The publication URL** is `https://<PAGES_DOMAIN>` followed by the path. It always serves the
   latest version.
5. **The version URL** is the publication URL followed by the version number. A pre-release has no
   version URL, because it is not published.

| `urn` | Version | Publication URL | Version URL |
|---|---|---|---|
| `govstack:spec:bb:wallet` | 1.2.0 | `https://<PAGES_DOMAIN>/bb/wallet/` | `https://<PAGES_DOMAIN>/bb/wallet/1.2.0` |
| `govstack:ra:architecture` | 2.0.0 | `https://<PAGES_DOMAIN>/ra/architecture/` | `https://<PAGES_DOMAIN>/ra/architecture/2.0.0` |
| `govstack:spec:cfr` | 1.1.0 | `https://<PAGES_DOMAIN>/cfr/` | `https://<PAGES_DOMAIN>/cfr/1.1.0` |

The `url` field of `metadata.yml` is informative. It tells someone who has only the repository where
to find the publication, and it has no effect on where the publication is served. If it disagrees
with these rules, the rules apply.

A publication whose `urn` has no path in the table cannot be published until this chapter gives it
one.

## Organisational namespaces

| Object type | Scope | Namespace | Maintained by |
|---|---|---|---|
| Working Groups | GovStack Working Groups | `govstack:wg:` | Technical Committee, by pull request to the GovStack Index |
| Teams | GovStack teams and committees | `govstack:team:` | Technical Committee, by pull request to the GovStack Index |
| Persons | People credited in a GovStack publication | `govstack:person:` | The compiler, from each publication's `authors.yml` (see `govstack_index.md`) |

## Rules

1. **Class segments are singular.** `govstack:spec:`, never `govstack:specs:`.
2. **The segment after `spec:` names what conforms.** `bb` and `cfr` name software. The conformance
   subject follows from it.
3. **A bare parent can be a publication.** `govstack:spec` is the Specification Framework and also
   the prefix of every specification. `govstack:terminology` is Crafting GovStack Terminologies and
   also the prefix of every shared terminology. Anything that lists a namespace treats the bare
   parent as a publication in its own right.
4. **`govstack:process` sits outside `govstack:spec`.** A process document binds GovStack bodies
   and participants through governance. It has no conformance subject and is not a specification.
5. **Chapters and extensions are addressed by fragment, not by node.** Node identifiers name
   publications. The extension of `govstack:spec` that holds the rules for specifications is
   `govstack:spec#normative`.
6. **Identifiers are never reassigned.** An identifier that has been issued keeps its meaning,
   even after the object it names is retired.

## Person identifiers

A person's identifier is written in `authors.yml` by the Working Group or team that credits the
person.

- **Form.** The person's name in lowercase, with hyphens between words and without accents:
  María José García becomes `govstack:person:maria-jose-garcia`.
- **Check the GovStack Index first.** If the person already has an identifier, use it. A person has one
  identifier in every publication they are credited in.
- **A name that is taken gets a suffix.** If another person already has the identifier, add `-2`,
  `-3` and so on: `govstack:person:maria-garcia-2`.
- **An identifier does not change.** It stays the same if the person's name changes. The name in
  the GovStack Index follows the most recent `authors.yml`.

## Requesting an identifier

A publication's identifier is assigned when its proposal is approved. The Working Group or team
that proposes a new publication suggests an identifier in its *Publication Proposal* issue (see
`publication_tracks.md`). The Technical Committee checks it against these rules and against
the GovStack Index, and records the identifier in its proposal decision. The owning group then writes it in
the `urn` field of the publication's `metadata.yml`, and its own identifier in `owner_group`.

A new class or node, such as a new publication type, is a change to this chapter, which also sets its
publication path. It follows the publication track of the GovStack Process.

## Retired namespaces

Retired namespaces will be documented under the table below.

| Namespace | Retired | Replaced by |
|---|---|---|
| `govstack:core:` | 2026-09-21 | `govstack:spec` for the Specification Framework, `govstack:process` for the GovStack Process, `govstack:terminology` for Crafting GovStack Terminologies. No publication remains in this class |
| `govstack:specs:` | 2026-09-21 | `govstack:spec:`. All class segments are singular |
| `govstack:bb:` | 2026-09-21 | `govstack:spec:bb:`. The class segment carries the conformance subject and is not optional |
| `govstack:meta` | 2026-10-05 | `govstack:process`. The publication was renamed from Meta-Specification to GovStack Process |
| `govstack:spec:process` | 2026-10-05 | `govstack:process`. A process document is not a specification |
| `govstack:arch:` | 2026-10-05 | `govstack:ra:`. The class segment names the publication type, Reference Architecture |

A retired namespace is never reassigned. Identifiers issued under it remain resolvable and resolve
to their replacement.

## Open

The canonical identifier syntax, and whether a version belongs inside an identifier, are before
the Architecture Committee as ARCH-ADR-3 and ARCH-ADR-4. This chapter uses the colon syntax
proposed there. How requirement identifiers are kept stable is proposed in `govstack_index.md`.

The publication path of a shared terminology, `govstack:terminology:<name>`, is not set. The table
gives a path only to `govstack:terminology` itself.

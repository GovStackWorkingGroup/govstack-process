---
title: Stable references to requirements
status: proposed
date: 2026-11-12
decision-makers:
  - Technical Committee
consulted:
  - Architecture Committee
  - Editorial Committee
  - Working Groups that own Building Block specifications
informed:
  - All Working Groups
---
<!-- markdownlint-disable-next-line MD025 -->
# Stable references to requirements

## Context and Problem Statement

People need to cite a single requirement: another specification that builds on it, a procurement document, a test report, a conformance claim. Today the only way to link to one is through the book of a version, for example `https://specs.govstack.global/bb/wallet/1.2.0/<page>#req-12`. That link is bound to a version and to the page the requirement sits on.

Much of what is needed already exists:

* **The identifier.** The Specification Framework, *Requirements*, *Unique identifier*, sets the citation form: "The number together with the identifier of the specification identifies the requirement wherever it is cited, for example `govstack:spec:bb:wallet#req-7`. Procurement documents and laws cite requirements this way, and the citation has to resolve to the same rule years later." *GovStack Namespaces*, rule 5, uses the same fragment syntax for chapters (`govstack:spec#bb`).
* **Stable numbers.** A requirement is never removed, renumbered or given a reused number, and the compiler checks this against the last release (*Requirement identifier checks* in `chapters/compiling_publications.md`).
* **The data.** Every numbered requirement, withdrawn ones included, is kept in the `requirements.json` of each release.

Two things are missing. First, nothing resolves the identifier: there is no URL that a reader can follow from `govstack:spec:bb:wallet#req-7` without knowing which version, and which page, holds it. Second, the Specification Framework says two different things about versions. *Requirements* asks for a citation that resolves to the same rule years later. *Versioning and Change Documentation*, *The unit of the version*, says that "the requirement is cited together with that version". Between major versions the intent of a REQUIRED requirement may change while it keeps its number. So an unversioned citation does not always name the same rule.

How does a reader cite requirement 12 of `govstack:spec:bb:wallet` so that the reference keeps working across versions?

## Decision Drivers

* **Independent of version.** A reference does not have to name the latest version, and does not break when a new one is released.
* **Pinnable.** A conformance claim or a test report can still name the exact version it was made against.
* **Independent of layout.** A reference does not break when a functionality file is renamed, split or moved.
* **Deprecated and withdrawn requirements.** A reference to one still resolves, and says what happened to it.
* **One syntax for all cross-references.** The same form serves BBs citing the Cross-Functional Requirements and the `contract` field of a requirement (*Requirements*, open question 4, in the Specification Framework).
* **Infrastructure.** The book is a static site, first on GitHub Pages (`publications-compiler/plan/decisions.md`). Anything that needs a running service has to be owned by someone.

## Identifier form

The unversioned form is already set by the Specification Framework. This ADR proposes to add a pinned form next to it:

* Unversioned: `govstack:spec:bb:wallet#req-12`: requirement 12 of the Wallet specification, in whichever version the reader is directed to.
* Pinned: the same with a version, for example `govstack:spec:bb:wallet@1.2.0#req-12`. The version syntax follows ARCH-ADR-4.

Prose, other specifications and procurement documents may use either form. Conformance claims and test reports use the pinned form. *The unit of the version* in the Specification Framework would then say that a requirement is cited with a version when the citation has to be exact.

## Considered Options

Ways to resolve an unversioned requirement reference to a URL:

1. **Version-independent requirement pages.** The compiler renders one page per numbered requirement outside the versioned book, for example `https://specs.govstack.global/bb/wallet/req/12`. The page shows the current statement, the status, and the versions that contain the requirement and how it changed between them, built from the `requirements.json` of each release.
2. **Redirect stubs.** The compiler writes a static redirect at `https://specs.govstack.global/bb/wallet/req/12` to the requirement's anchor in the latest version that contains it.
3. **A stable requirement index.** References point to the requirement index page of the unversioned copy of the book, `https://specs.govstack.global/bb/wallet/requirements#req-12`, which is always the latest version.
4. **A resolver service.** A service such as `https://id.govstack.global/govstack:spec:bb:wallet#req-12` resolves any GovStack identifier, versioned or not, from the release records in the GovStack Index and the published `requirements.json` files. It also resolves publications, chapters, people and Working Groups.

## Decision Outcome

*To be completed by the Technical Committee.*

Proposed by the author: add the pinned form; start with option 2, which works on a static host; keep option 1 as the target, since its data is already produced.

### Consequences

*To be completed once the option is chosen.* In every case:

* *GovStack Namespaces* adds the requirement identifier forms to *Rules* and to *Anatomy of an identifier*, citing *Requirements* in the Specification Framework.
* The Specification Framework reconciles *Unique identifier* and *The unit of the version*, and uses the forms for references between specifications and, if adopted, for `contract`.
* `publications-compiler` gains renderer requirements for whatever is served at the stable path.

### Confirmation

Confirmed by the Technical Committee, after consulting the Architecture Committee, as the identifier syntax depends on ARCH-ADR-3 and ARCH-ADR-4.

## Pros and Cons of the Options

### Option 1: Version-independent requirement pages

* Good, because a reader sees the requirement's whole history in one place.
* Good, because a deprecated or withdrawn requirement gets a page that says what happened to it.
* Good, because the data already exists in each release's `requirements.json`.
* Bad, because it is the most work: a new page type, and a build that reads every earlier release.
* Bad, because the page sits outside any version, so it is not part of a released book.

### Option 2: Redirect stubs

* Good, because it is cheap and works on a static host.
* Good, because the reader lands in a real released book.
* Bad, because the reader does not see that the requirement changed, unless the book says so.
* Bad, because a withdrawn requirement redirects to the last version that had it, which may be old.

### Option 3: A stable requirement index

* Good, because it needs almost nothing new: the index page and the `req-<id>` anchors already exist (`renderer#req-17`, `req-19`).
* Bad, because a requirement removed from the latest version is no longer on the page, and the link silently lands at the top.
* Bad, because the reference is a URL, not an identifier: if the URL scheme changes, every reference breaks.

### Option 4: A resolver service

* Good, because it is the most general: every GovStack identifier resolves the same way.
* Good, because the URL scheme can change without breaking references.
* Bad, because it is a running service that someone has to host, secure and pay for.
* Bad, because it has to read the GovStack Index and every release to answer.

## Open Questions

1. **What does an unversioned reference mean?** The intent of an `IMMUTABLE` requirement does not change within a major version (*Requirements*, rule 5). The intent of any other REQUIRED requirement may change in a major release, and it keeps its number (*Versioning and Change Documentation*, *Breaking changes*). So `#req-12` names a numbered place whose rule can change between major versions, not one fixed obligation. Is that acceptable for unversioned references? Or should a change of intent deprecate the requirement and give the new rule a new number, so that *Unique identifier*'s promise holds without a version?
2. **What does an unversioned reference to a deprecated or withdrawn requirement resolve to?** The last version in which it was in force, or a page that gives its history?
3. **Machine readers.** Should an unversioned `requirements.json` be published at the root of each publication, next to the versioned ones?
4. **Unnumbered requirements.** A requirement without a number (`DRAFT`, `CANDIDATE`) is not normative and cannot be referenced this way. Is that the intended consequence?

## More Information

Related: PROC-ADR-3, which sets the URL scheme the stable paths are built on. The identifier syntax, and whether a version belongs in an identifier, are before the Architecture Committee as ARCH-ADR-3 and ARCH-ADR-4.

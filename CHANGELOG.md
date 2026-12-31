# Changelog

All notable changes to the GovStack Process are recorded in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Version numbers are the ones in `metadata.yml`.

This changelog was reconstructed on 2026-12-29 from the git history. No version has been released yet: both versions below are drafts, and neither has a tag. Changes are assigned to `1.0-draft` or `1.1-draft` by the date `metadata.yml` moved to `1.1-draft`, 2026-11-18. Only changes merged into `development` are listed. Numbers in parentheses are pull requests.

## [Unreleased] — 1.1-draft

### Added

- Chapter _Writing Pages_: what a page may contain, including its Markdown, front matter, links, images, diagrams and tags, and how to move pages from GitBook. The tags are a proposal and apply once [PROC-ADR-5](ADR/PROC-ADR-5.md) is accepted. (#15)
- _GovStack Namespaces_, _Publication URLs_: rules for deriving the URL of a publication and of each version from its `urn`. The domain is a setting of the publication site, `PAGES_DOMAIN`. (#13)
- _Compiling Publications_: `LICENSE`, `README.md`, `CHANGELOG.md` and `RELEASE_NOTES.md` in the repository layout, and a common check that pages follow _Writing Pages_. (#13)
- _References_: a _Formats_ section with CommonMark, GitHub Flavored Markdown, OpenAPI, Mermaid and GitBook. (#13)
- Decision records, all with the status `proposed`:
  - [PROC-ADR-3](ADR/PROC-ADR-3.md): who sets the URL a publication is served at. (#11)
  - [PROC-ADR-4](ADR/PROC-ADR-4.md): stable references to requirements. (#13)
  - [PROC-ADR-5](ADR/PROC-ADR-5.md): tags in the Markdown pages of a publication. (#13)
  - [PROC-ADR-6](ADR/PROC-ADR-6.md): Implementation Guides and profiles. (#13)
- _Compiling Publications_: `Reviewer` is accepted as a role in `authors.yml`. (#12)
- `CHANGELOG.md`.

### Changed

- GovStack Records was renamed to the GovStack Index, its chapter to _GovStack Index_ (`chapters/govstack_index.md`), and its repository to `govstack-index`. The records it holds keep their names: release, proposal, obsoletion and person records.
- The Specification Framework applies to every GovStack publication, through a core and two extensions, one for publications that state requirements and one for the rest. _GovStack Publications_ explains it, and _GovStack Namespaces_ names the extension and the option of each namespace in place of its compilation profile. Proposed in ARCH-ADR-10 of the Specification Framework.
- `metadata.yml`: version `1.0-draft` became `1.1-draft`.
- **BREAKING:** Building Block specifications are served at `/bb/<name>/` instead of `/bb-<name>/`, in line with the other publication paths. (#13)
- _Compiling Publications_: the `snake_case` rule for file names applies only to files listed in `toc.yml`. Other files, such as those under `resources/` and `assets/`, can have any name.
- _GovStack Namespaces_: the namespace table gives a publication path instead of a full URL under `specs.govstack.global`. (#13)
- _Compiling Publications_: `url` in `metadata.yml` is optional and informative. It no longer decides where a publication is served. (#13)
- `introduction/terminology.yml` follows the machine-readable format set in _Crafting GovStack Terminologies_: every term has a `urn`, left empty until term identifiers are defined. (#12)

### Removed

- Chapter _Compiling Publications_: moved to the Specification Framework, where it is part of the core, mostly in _Repository and Compilation_ and _Metadata and Authors_.
- _Compiling Publications_: the `url_suffix` field of a version in `metadata.yml`. The compiler derives the version URL from `urn` and `version`. (#13)

### Fixed

- `metadata.yml`: the version entry no longer has a `url_suffix`, which still pointed to `1.0-draft`.
- _Compiling Publications_ and _GovStack Records_: the Wallet examples use the path `/bb/wallet/`.

## [1.0-draft] — 2026-09-08 to 2026-11-12

First draft, started as the GovStack Meta-Specification and renamed to the GovStack Process on 2026-10-06. Never released.

### Added

- Initial draft (`2ebd8ea`, 2026-09-08): introduction, the chapters _GovStack Namespaces_, _Publication Tracks_ and _Working Groups_, `metadata.yml` and `toc.yml`, with placeholders for the remaining chapters and resources.
- Chapter _Compiling Publications_: repository layout, `metadata.yml`, `authors.yml` and `toc.yml`, compilation profiles and their checks, stable requirement identifiers, and how a version is released. It replaces the placeholder `compiling_specifications.md`. (#1)
- Chapter _GovStack Records_, first named _GovStack Registry_: the records of Working Groups, teams, publications and persons, and how they are written and consulted. (#1, #8)
- Chapter _Reference Architectures_: when to write one, and the content structure of a Domain Reference Architecture. (#1)
- Chapters _GovStack Guides_ and _Use cases_ as drafts, and _Terminologies_ as a placeholder. (#1)
- Content of _GovStack Publications_: the publication types, their scope and their namespaces. (#1)
- Chapter _Decision Records_: when to write an Architectural Decision Record (ADR) or a Technical Decision Record (TDR), their format and status, and how a Working Group discusses and decides them. Issue templates for both. (#4)
- Chapter _Technical Community_ and the _Technical Community Handbook_, covering membership, activities and onboarding. (#2)
- _Working Groups_: the _Guests_ role, for attendees who are not members of the Technical Community. (#2)
- _GovStack Namespaces_: the anatomy of an identifier, rules for forming one, person identifiers, how to request an identifier, and retired namespaces. (#1)
- _Compiling Publications_: subsections in `toc.yml`. (#3)
- _Compiling Publications_: file names use `snake_case`, and requirement files use `kebab-case`. (#9)
- `introduction/terminology.yml`, with 14 terms on architecture and reference architectures. (#1)
- _Working Group Handbook_, charter template and publication proposal template. (#1)
- Decision records `PROC-ADR-1`, on the name of the role that represents a Working Group, and `PROC-ADR-2`, on the future of Reference Use Cases. (#1)
- `.github/CODEOWNERS`: changes to `metadata.yml` need the approval of the Editorial Committee. (#1)
- `authors.yml`: the authors of this version. (#2)

### Changed

- **BREAKING:** The publication was renamed from GovStack Meta-Specification to GovStack Process. Its identifier changed from `govstack:core:meta-specification` to `govstack:process`, and its URL path from `/meta-specification` to `/process`. (#1)
- **BREAKING:** `metadata.yml` uses `abstract`, `urn` and `owner_group` instead of `description`, `publication_id` and `working_group`, and each version has `release_date` and `short_description`. (#1)
- **BREAKING:** Namespace classes are singular: `govstack:specs:` became `govstack:spec:`. `govstack:core:` was retired. (#1)
- _Publication Tracks_ was rewritten to cover every publication type, not only specifications. The Technical Committee approves proposals and obsoleting, in place of the Governance Committee, and the Editorial Committee approves and publishes releases. (#1)
- _Working Groups_ was rewritten around roles, the charter, the lifecycle and work on publications. Tools, support and budgeting moved to the _Working Group Handbook_. (#1)
- _Working Groups_: members of a Working Group must be members of the Technical Community. (#2)
- _Working Groups_: decisions about a publication are recorded as ADRs or TDRs in its repository. (#4)
- GovStack Registry was renamed to GovStack Records, and its repository from `govstack-registry` to `govstack-records`. (#8)
- _Overview_ states that the GovStack Process is a process document, not a specification, and has no conformance subject. (#1)
- _Scope_ lists Reference Architectures, PAERA included, separately from Guides. (#1)
- _References_ was rewritten and grouped by subject. (#1)
- The table of contents groups chapters under _Publication types_ and _Publication process_. (#3)

### Removed

- `introduction/obsoletes.md`, the list of documents this publication was meant to update. (#1)

[Unreleased]: https://github.com/GovStackWorkingGroup/govstack-process/compare/756e486...development
[1.0-draft]: https://github.com/GovStackWorkingGroup/govstack-process/compare/2ebd8ea...756e486

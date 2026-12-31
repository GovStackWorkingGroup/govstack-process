---
title: GovStack Publications
---

GovStack has several types of publications. This chapter sets out what kinds of document it publishes, what is the scope for each, and how they relate to one another.

## Publication Types


| Type | Scope | Publications | Namespace | Described at |
|---|---|---|---|---|
| Reference Architectures | Describes relationships among the entities of some environment | PAERA, the GovStack Architecture, Domain Reference Architectures | govstack:ra | [Reference Architectures](/chapters/reference_architectures) chapter |
| Specifications | Describe requirements, design, behavior, or other expected characteristics of the entity | Specification Framework, Building Block Specifications, Cross-Functional Requirements | govstack:spec | [Specification Framework](govstack:spec) |
| Guides | Provide guidance on how to implement a GovStack offering in a specific context. | Implementation Playbook, Service Patterns, implementation guides | govstack:guide | [Guides](/chapters/guides) chapter |
| Terminologies | Define the terms shared across GovStack publications, and the rules for writing them | Crafting GovStack Terminologies, shared terminologies | govstack:terminology | [Terminologies](/chapters/terminologies) chapter |

Other publication types whose scope is under evaluation to be included:
- [Reference Use Cases](https://govstack.gitbook.io/use-cases): Provide examples in which define a set of high-level steps to accomplish a specific task. GovStack already has several of them. 
- [Service Patterns](https://specs.govstack.global/service-patterns): Now considered a Guide but describing how they fit within our offerings and the process for publishing them is under evaluation.

In general, GovStack Specifications are normative artifacts that can be complied against, while Reference Architectures and Guides are the informative documents.

## The rules every publication follows

The [Specification Framework](govstack:spec) applies to every GovStack publication, not only to specifications. It states its rules as requirements, and the GovStack compiler checks every publication against them:

- Its **core** holds the rules every publication follows: the files of its repository, its metadata, its authors, its table of contents and its pages.
- It has one **extension** for each type of publication, with the rules of that type. The extension of a publication follows from its namespace (see `govstack_namespaces.md`).

| Publication type | Extension |
|---|---|
| Building Block Specifications | `building-block` |
| Cross-Functional Requirements | `cross-functional-requirements` |
| Specification Framework | `specification-framework` |
| Reference Architectures | `ra` |
| Guides | `guides` |
| Terminologies | `terminologies` |
| GovStack Process | `process` |

Reference architectures, guides and this publication stay informative or procedural. They follow the framework in their form only, and no software is assessed against them.

This publication sets which types of publication exist, how they are identified, who owns them, and how they are proposed, reviewed, recorded and retired. The framework sets what their repositories contain, and how they are checked, compiled and released. What a reference architecture or a guide contains is set in the chapter of this publication on its type.

## Related chapters

The chapters that follow this one describe each publication type. The chapters under *Publication
process* describe how a publication of any type is owned, proposed, identified, written and
recorded:

- `govstack_working_groups.md` describes the Working Groups that own publications.
- `publication_tracks.md` sets out the lifecycle each publication moves through.
- `govstack_namespaces.md` sets the rules for identifiers.
- `writing_pages.md` sets out what a page may contain.
- `govstack_records.md` records the identifiers issued and the versions released.

What a repository needs for compilation and release is set in the Specification Framework, chapter
[Compiling Publications](govstack:spec#compiling-publications).

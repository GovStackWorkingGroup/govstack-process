---
title: Implementation Guides and profiles
status: proposed
date: 2026-12-01
decision-makers:
  - Technical Committee
consulted:
  - Architecture Committee
  - Architecture Working Group
  - Working Groups that own Building Block specifications
informed:
  - All Working Groups
  - GovMarket
---
<!-- markdownlint-disable-next-line MD025 -->
# Implementation Guides and profiles

## Context and Problem Statement

GovStack has two concepts for adapting a Building Block to a particular country, region, sector or regulation. They were defined separately and do not refer to each other.

### Implementation Guides

The GovSpecs 2.0 strategy (section 7.4.3, *Creation of implementation guidelines*) introduced Implementation Guides. The GovStack Process describes them in `chapters/guides.md`, 7.2.2:

> Implementation Guides will live inside the specification sets for individual building blocks. They will explain how to deploy a block in practice, cover default configurations, reference integrations, and compliance checkpoints. A single specification may ship with several guides: one generic pattern, plus region-specific versions that address legislation such as eIDAS for identity or PSD2 for payments. Countries adopting GovStack will treat these guides as required deliverables; lessons learned and local extensions will flow back into the shared repository, sharpening the guidance for the next adopter.

ARCH-ADR-1 (`govstack:ra:architecture`) considered Implementation Guides as the home for domain-level guidance, and recorded that "implementation guides still lack a formal description or definition". It chose Reference Architectures instead.

The description mixes two kinds of content:

* **Informative:** how to deploy a Building Block, default configurations, reference integrations, lessons learned.
* **Normative:** "compliance checkpoints", "required deliverables", region-specific versions that address legislation, and "local extensions".

Yet `chapters/govstack_publications.md` classes Guides as informative publications, and `chapters/govstack_namespaces.md` gives `govstack:guide:` no conformance subject. The description also says Implementation Guides "live inside the specification sets for individual building blocks", while the namespace table makes them separate publications under `govstack:guide:`.

### Profiles

The Specification Framework (`govstack:spec`) uses **profile** for a separate specification that `extends` a Building Block specification and narrows it for one context, such as a national profile:

* *Functionalities and Extensions* lists the profile among the mechanisms that are not an extension: "A whole specification is narrowed for one context, such as a country". The narrowing "is decided by someone other than the Working Group, for one context".
* *Versioning and Change Documentation*, *Extended specifications*: "a specification can itself be extended by a profile". It sets how the profile's version follows the specification it extends.
* *Requirements*, *Mutability*: a Building Block specification "may itself be extended by a national or sectoral specification", and each requirement's mutability says what the extending specification may do with it.
* ARCH-ADR-6 (`govstack:spec`, variation points): a national profile may narrow an `EXTENSIBLE` variation point, by raising its `min` or listing the options it accepts. It may not add options.
* ARCH-ADR-7 (`govstack:spec`, core and extensions) separates the profile from the extension. An extension is part of the Building Block specification, written by its Working Group, and adds a capability a software solution may claim. A profile is a separate specification, written for one context, that selects and constrains.

The Specification Framework does not define the term in its terminology, and its chapters disagree. *Functionalities and Extensions* says a profile only narrows. But *Mutability* lets any extending specification mark an inherited requirement `INAPPLICABLE`, which switches it off. A software solution that conforms to a profile that uses `INAPPLICABLE` may not conform to the Building Block specification the profile extends.

### How other standards use "profile"

| Source | What a profile is | Conforming to the profile means conforming to the base |
|---|---|---|
| ISO/IEC TR 10000, ISO 19106 | A set of base standards, or parts of them, with the clauses, classes, options and parameters chosen to do a particular job. ISO 19106 has a class that is a pure subset, and a class that adds extensions the base standard allows | Yes |
| HL7 FHIR | A set of constraints on base resources (cardinality, value sets, required elements), with any extensions it declares. National profiles, such as US Core, are the common case | Yes |
| OpenID4VC High Assurance Interoperability Profile, IHE integration profiles | A selection among the options of several base specifications, so that the parties of one ecosystem interoperate | Yes |
| ISO/IEC TR 14143-4 | Not called a profile. A *RUR Collection* is a subset of reference user requirements, selected for one evaluation, which is what a procurement cites | Yes |

They share one rule: a profile selects from and constrains what its base allows, and does not broaden it. Several of them let one profile span more than one base specification.

### Other uses of "profile" in GovStack

| Term | Where | Meaning | Relation to this record |
|---|---|---|---|
| Conformance profile | Architecture Working Group discussion of ARCH-ADR-7 | The core and the extensions of one specification | Superseded: ARCH-ADR-7 calls them the core and extensions, laid out as modules under `modules/` |
| Role conformance profile | Earlier work on the publication model | What a Building Block meets to perform a role in a Domain Reference Architecture | Covered by an extension of the Building Block specification (ARCH-ADR-7) |
| Compilation profile | `chapters/compiling_publications.md`, `chapters/govstack_namespaces.md` | The set of checks the compiler applies to a publication type | Unrelated. It shares the word |
| Data profiles | `chapters/reference_architectures.md`, Part 5, *Interfaces and data profiles* | How a domain uses Building Block APIs and schemas | Descriptive. A Reference Architecture carries no requirements, so it is not a profile in the sense above |

### The question

How do Implementation Guides and profiles relate? Should the profile complement the Implementation Guide, replace it as a term, or become part of it? And what exactly is a profile?

## Decision Drivers

* **Normative and informative stay apart.** GovStack separates publications that can be complied against (`govstack:spec:`) from those that describe or guide (`govstack:ra:`, `govstack:guide:`). A Reference Architecture carries no requirements for the same reason.
* **Conformance to a profile implies conformance to the base.** A country can then require its profile without losing GovMarket's listing against the Building Block, and a software solution conformant to the profile is still an instance of the Building Block.
* **Countries need both.** A country needs a normative adaptation it can cite in law or procurement, and informative help to deploy. Neither should be lost.
* **One term per meaning.** "Profile" already has four other uses in GovStack. Adding a fifth meaning, or leaving the existing one undefined, makes every use ambiguous.
* **Established vocabulary.** The term should mean what it means in ISO, HL7 and OpenID usage, which implementers and buyers already know.
* **Few publication types.** A new type costs a chapter, a namespace, a compilation profile and an owner.
* **The Implementation Guide is already promised.** The strategy and the Guides chapter refer to it, and Working Groups may have started writing guides.

## Considered Options

* **Option 1:** Leave things as they are: Implementation Guides stay loosely defined, and the profile stays a term of the Specification Framework only
* **Option 2:** Complement: a profile is a normative specification, an Implementation Guide is an informative guide, and a guide may accompany one or more profiles
* **Option 3:** Replace: retire "Implementation Guide" and publish region-specific adaptations as profiles
* **Option 4:** Append: define the Implementation Guide as a guide that may carry a profile as a normative part

## Decision Outcome

*To be completed by the Technical Committee.*

The author recommends **Option 2**. It is the only option that keeps normative and informative content in publications of the matching type, gives countries a normative instrument they can cite, and keeps the deployment guidance that Implementation Guides were meant to hold.

### Definitions proposed under Option 2

* **Profile:** a specification that extends one or more GovStack specifications and adapts them to a context, such as a country, a sector or a domain, by selecting from and constraining what they allow. A software solution that conforms to a profile conforms to every specification the profile extends.
* **Implementation Guide:** a guide that explains how to deploy one or more Building Blocks in practice, for a context or in general: default configurations, reference integrations, operational practice and lessons learned. It carries no requirements. When the context has a profile, the guide names it and explains how to meet it.

### What a profile may and may not do

A profile may:

* require extensions that the specification it extends leaves to the software solution to claim (ARCH-ADR-7)
* accept only some options of a variation point, or raise its `min` (ARCH-ADR-6)
* raise a `RECOMMENDED` requirement to `REQUIRED`
* tighten an `EXTENSIBLE` requirement, or fix a parameter the specification leaves open, such as an identifier format, a language or a trust anchor
* replace how a `REPLACEABLE` requirement is met, keeping its external contract
* add requirements of its own that do not contradict the specification it extends

A profile may not:

* relax or remove a `REQUIRED` requirement, including by marking it `INAPPLICABLE`
* add options to a variation point
* change the behaviour that a core or extension requirement specifies

A procurement that cites "Wallet 2, core and the `remote-presentation` extension, accepting option `vc`" states a conformance target. It becomes a profile only when it is published with an identifier, to be reused.

### Consequences

* `chapters/guides.md`, 7.2.2, is rewritten with the definition of the Implementation Guide. "Compliance checkpoints", "required deliverables" and "local extensions" move to the profile, which the guide references. The statement that guides "live inside the specification sets" is replaced by their place under `govstack:guide:`.
* `chapters/govstack_publications.md` lists profiles among Specifications, and Implementation Guides among Guides.
* `chapters/govstack_namespaces.md` gives profiles a namespace (see *Open questions*).
* The GovStack Process terminology gains **profile** and **Implementation Guide**. The Specification Framework terminology gains **profile**, with the same definition.
* The Specification Framework aligns *Functionalities and Extensions*, *Versioning and Change Documentation* and *Requirements*, *Mutability*, with the definition. `INAPPLICABLE` is not available to a profile.
* GovMarket may list a software solution's conformance to a profile next to its conformance to the Building Block specification.
* "Compilation profile" is renamed, for example to "compilation checks", so that "profile" has one meaning in GovStack publications.
* ARCH-ADR-1 can record that Implementation Guides are now defined.

### Open questions

1. **`INAPPLICABLE`.** Is it removed from profiles only, or kept for a different kind of extending specification whose software solutions do not claim conformance to the base? The author recommends removing it from profiles. Otherwise, "conforms to the Wallet profile of country X" no longer means "is a GovStack Wallet".
2. **More than one base.** May one profile extend several Building Block specifications, for example a national digital identity profile over the Wallet, Identity and Consent Building Blocks? ISO, OpenID and IHE profiles show this is common.
3. **Namespace and ownership.** Do profiles live under `govstack:spec:profile:<name>`, in a namespace of the country or organisation that owns them, or both? Who may publish a profile under the GovStack namespace, and through which publication track?
4. **GovMarket.** Does GovMarket list conformance to profiles, and to which: only those published under the GovStack namespace, or any published profile?
5. **Existing guides.** Which of the guides already written, or in progress, contain normative content that would move into a profile?

### Confirmation

Confirmed by the Technical Committee, after consulting the Architecture Committee and the Working Groups that own Building Block specifications. Implemented in `chapters/guides.md`, `chapters/govstack_publications.md`, `chapters/govstack_namespaces.md` and the GovStack Process terminology, and in the Specification Framework's terminology and its chapters on functionalities and extensions, versioning and requirements.

## Pros and Cons of the Options

### Option 1: Leave things as they are

* Good, because nothing changes now
* Bad, because the Implementation Guide stays undefined, as ARCH-ADR-1 already recorded
* Bad, because an informative publication type keeps promising "compliance checkpoints" and "required deliverables" that it cannot carry
* Bad, because two GovStack publications describe the same need, adapting a Building Block to a context, with two unrelated concepts
* Bad, because the Specification Framework's chapters keep disagreeing on whether a profile may broaden what it extends

### Option 2: Complement

* Good, because each kind of content lives in a publication type that matches it: requirements in a specification, guidance in a guide
* Good, because a country can cite a profile in law or procurement, and a software solution conformant to it keeps its conformance to the Building Block
* Good, because the term means what it means in ISO, HL7 FHIR and OpenID usage
* Good, because Implementation Guides keep the purpose the strategy gave them, and finally get a definition
* Good, because it fits ARCH-ADR-6 and ARCH-ADR-7, which already treat the profile as a separate specification that selects and constrains
* Neutral, because a country that wants both writes two publications, a profile and a guide. A guide without a profile, or a profile without a guide, remains possible
* Bad, because the Guides chapter must be rewritten, and profiles need a namespace, an owner and a publication track

### Option 3: Replace

* Good, because there is one concept, under a well-known name
* Good, because every adaptation to a context becomes citable and testable
* Bad, because a profile carries requirements, and the deployment guidance the Implementation Guide was meant to hold (default configurations, reference integrations, lessons learned) has no requirements to carry. That guidance loses its home, or is forced into requirements language
* Bad, because it breaks the promise of the strategy and of the Guides chapter, which Working Groups may already be following
* Bad, because guides with no normative content, such as a generic deployment pattern, would have to be published as specifications

### Option 4: Append

* Good, because a country gets one publication for its context
* Good, because the term Implementation Guide is kept
* Bad, because one publication mixes normative and informative content, against the separation that the namespaces and publication types draw. `govstack:guide:` has no conformance subject
* Bad, because the compiler, GovMarket and the publication tracks would have to handle a guide that can be complied against
* Bad, because the normative part would version with the guide's informative text. Editorial changes to the guidance would change the version of the requirements a country cites
* Bad, because "profile" would mean a part of a guide here, and a whole specification in the ISO, FHIR and OpenID usage that implementers know

## More information

* `chapters/guides.md`, 7.2.2 *Implementation Guides*
* `chapters/govstack_publications.md` and `chapters/govstack_namespaces.md`
* `chapters/reference_architectures.md`, Part 5
* GovSpecs 2.0 Strategy 2025–2027, section 7.4.3, *Creation of implementation guidelines*
* ARCH-ADR-1 (`govstack:ra:architecture`), *Leave this at the level of Implementation Guides*
* Specification Framework (`govstack:spec`): *Functionalities and Extensions*, *Versioning and Change Documentation* (*Extended specifications*), *Requirements* (*Mutability*), ARCH-ADR-6 and ARCH-ADR-7
* ISO/IEC TR 10000-1, *Information technology — Framework and taxonomy of International Standardized Profiles*
* ISO 19106:2004, *Geographic information — Profiles*
* ISO/IEC TR 14143-4, *Information technology — Software measurement — Functional size measurement — Part 4: Reference model*
* HL7 FHIR, *Profiling FHIR*
* OpenID Foundation, *OpenID4VC High Assurance Interoperability Profile*
* IHE, *IT Infrastructure Technical Framework*, integration profiles

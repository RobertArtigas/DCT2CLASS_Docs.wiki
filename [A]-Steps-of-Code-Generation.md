# Historical Perspective

The Clarion language seems to be the longest lasting round trip code generation platform that currently exists. And while there were some attempts to create drawing code generators and other similar items in the past (1980+), the market did not seem to support the attempts. Might have been too early in computer history for the idea of code generation to flourish.

We are now in 2021+ dealing with satisfying demand for software that is ever-increasing. Code generation, artificial intelligence, and other techniques used to increase code delivery per unit of time are being seriously looked at to improve application creation productivity. The _words to code_ successes recently achieved by [SourceAI](https://sourceai.dev/) shows that we seem to be moving in that direction. 

We seem to be in 2023+ just after [gpt3](https://openai.com/blog/gpt-3-edit-insert/) in the middle of an AI growth cycle. Lots of AI buzzwords and hype that seem vaguely familiar to the previous AI growth cycles. The techniques of word-matching token machines seem to be in a linear path to the previous cycle, and the generalization has produced a substantial number of tools, vendors, and investments in the space that seem useful. 

There are also some not-so-useful side effects of the technology. AI hallucinations, self-preservation behavior, and, in certain uses of the technology, psychological ill effects due to the lack of guardrails for the user. The AI tools make certain thinking tasks easier, so the user might not have to think through some problems. So the quality of certain output results can go down, and the user might not develop the skill necessary for higher quality work. 

We are towards the end of 2025. [Kimi2](https://kimik2.com/) just arrived. Definition: LLM=Large Language Model. The advances on AI since the "Perceptron" publishing by MIT (about 40+ years) have been mostly on the "language" side. Parsing of sentences into grammar trees, translation, and LLMs. A small bit on the "thinking" brain part with probability-decision rule-based trees. But that seems to still be a largely manual process involving subject matter experts. 

Since LLMs are trained to predict the most statistically likely next word, they excel at producing plausible language but not at understanding causality, physical constraints, or real-world consequences. This is why hallucinations are not a bug to be patched away but a model design structural limitation. So human involvement still seems to be needed. 

---

## The Good, the Bad, the Ugly

### Warning Will Robinson

| Warning | Warning | Warning | Warning | Warning | Warning | Warning |
|:---|:---|:---|:---|:---|:---|:---|
|[Warning 01](https://www.youtube.com/watch?v=FGDM92QYa60) | [Warning 02](https://www.youtube.com/watch?v=tjFHRVr7aNE) | [Warning 03](https://www.youtube.com/watch?v=RtRENsdNrtg) | [Warning 04](https://www.youtube.com/watch?v=Nl7-bRFSZBs) | [Warning 05](https://www.youtube.com/watch?v=Cn8HBj8QAbk) | [Warning 06](https://www.youtube.com/watch?v=bEzCwrtP5m4) | [Warning 07](https://www.youtube.com/watch?v=P7Y-fynYsgE) |
| [Warning 08](https://www.youtube.com/watch?v=x4ZY25OU4Ys) | [Warning 09](https://www.youtube.com/watch?v=lVl9_B-SPY0) | [Warning 10](https://www.youtube.com/watch?v=6rGhvV3rZa4) | [**Warning 11**](https://www.youtube.com/watch?v=rf2KFVcKQdQ) | [Warning 12](https://www.youtube.com/watch?v=zO76VUDirW0) | [Warning 13](https://www.youtube.com/watch?v=FLcrvMfHUJM) | [Warning 14](https://www.youtube.com/watch?v=VsqjBkrziP8) |
| [**Warning 15**](https://www.youtube.com/watch?v=8bJiaQrz98c) | [Warning 16](https://www.youtube.com/watch?v=RYn8d5hmKgw) | https://www.youtube.com/watch?v=8bJiaQrz98c) | | | | | |
| | | | | | | |

### Jail Break the AI (Inside AI)| | | | |
| | | | | | | |

### Jail Break the AI (Inside AI)

| Episode | Episode | Episode | Episode | Episode | Episode | Episode |
|:---|:---|:---|:---|:---|:---|:---|
| [Jail Break 01](https://www.youtube.com/watch?v=SbEqMkxEzvA) | [Jail Break 02](https://www.youtube.com/watch?v=LF4o4Z01Q0I) | [Jail Break 03](https://www.youtube.com/watch?v=byQmJ9x0RWA) | [Jail Break 04](https://www.youtube.com/watch?v=G34onVI-gt8) | [Jail Break 05](https://www.youtube.com/watch?v=pKRrvkiFGYQ) | [Jail Break 06](https://www.youtube.com/watch?v=woTy4dTiT20) | [Jail Break 07](https://www.youtube.com/watch?v=wNMoEXr12rY) |
| [Jail Break 08](https://www.youtube.com/watch?v=gIxq03dipUw) | | | | | | |
| | | | | | | |

---

# Path - Low Level to High Level

Somewhere along the timeline, we might be dealing with the hierarchy of generation on: <br/>
**AI CODE** [sourceai](https://sourceai.dev/), [copilot](https://copilot.github.com/), 
[deepmind](https://www.theverge.com/2022/2/2/22914085/alphacode-ai-coding-program-automatic-deepmind-codeforce), 
[doublesvsoop](https://sourceforge.net/projects/doublesvsoop), [gpt3](https://openai.com/blog/gpt-3-edit-insert/), [DeepMind](https://deepmind.google/), [ChatGPT5](https://chatgpt.com/c/68ab3d74-77f0-8329-8699-e854a43dbd58), [AI Models](https://justainews.com/blog/openai-chatgpt-models-explained/), [Kimi2](https://kimik2.com/) -><BR/>
**[AI]** [Design](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented-dp-0201633612/dp/0201633612/ref=mt_other?_encoding=UTF8&me=&qid=), [Design](https://github.com/VanHakobyan/DesignPatterns) -><BR/>
**[AI]** [Architecture](https://www.amazon.com/Solutions-Architects-Handbook-Kick-start-architecture/dp/1838645640/ref=sr_1_7_sspa?dchild=1&keywords=computer+system+architecture&qid=1635114582&sr=8-7-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFCUlZHU1o1WUFIQVAmZW5jcnlwdGVkSWQ9QTA4Njc5MjAyTUdXVktISVE1UDdJJmVuY3J5cHRlZEFkSWQ9QTA4NTg1NjgxQ0o1NEYwOUxVWkE5JndpZGdldE5hbWU9c3BfbXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==), [Architecture](https://github.com/chanakaudaya/solution-architecture-patterns) -><BR/>
**[AI]** [Application](https://github.com/leizhilong/oam-spec-pages) -><BR/>
**[AI]** [Environment](https://github.com/rick4470/IEEE-SRS-Tempate) -><BR/>
**[AI] SPECIFICATIONS** [metabase](http://www.wiscorp.com/metabase_demo.html) -><BR/>
**[AI]** [Business: World Wide](https://classification.codes/classifications/industry/), [Business: US](https://www.census.gov/naics/), [Business: US-IRS](https://www.irs.gov/statistics/soi-tax-stats-corporation-data-by-sector-or-industry), [Business: UK](https://www.siccode.co.uk/) <br/>
all defined by simple user requirements. 

So here are some thoughts about Clarion and how it compares to the current code generation books and techniques that are beginning to appear in the marketplace (10/01/2021). 

These resources also point to how to **replicate** the Clarion **code generation** environment to other languages.
<BR/>

---

# A Structured Workflow for Generated + Handcrafted Software Systems

This document defines a **disciplined, repeatable workflow** for building high‑quality software using **architecture, metadata, code generation, and handcrafted code**.

Clarion is used as a concrete example, with clear parallels to other languages and platforms.

---

## 1) Design the Architecture

**Purpose:** Define *what* you are building and *how it is structured* before any code is generated.

### Clarion
- Language and runtime selection
- Core constructs:
  - Classes
  - Frames
  - Browses
  - Forms
  - Source modules
- Application structure and layering

### Other Platforms
- Equivalent core constructs (services, modules, components, UI layers)
- Framework and runtime selection

### Cross-Cutting Design Decisions
- Application patterns (industry- or domain-specific)
- Architectural patterns (layered, modular, event-driven, microservices)
- Design patterns (structural and behavioral)
- Code patterns and conventions

**Outcome:** A clear architectural blueprint that constrains and guides generation.

---

## 2) Collect and Manage Metadata

**Purpose:** Establish metadata as the **source of truth**, independent of code generation.

### Clarion
- Dictionary as the primary metadata store
- Template families:
  - Clarion
  - ABC
- Import dictionary definitions from SQL backends

### Other Platforms
- Equivalent schema or model definitions
- API contracts, schemas, or DSLs

### Advanced Metadata Practices
- Import from SQL backends using **ANSI‑92 standard catalog metadata**
- Support multiple dictionaries
- Manage dictionary connections and relationships
- Version and validate metadata independently

**Outcome:** Durable, evolvable metadata that can drive generation, testing, and integration.

---

## 3) Build and Run Templates (Code Generation)

**Purpose:** Transform metadata and architecture into consistent, reproducible code.

### Clarion
- Template structure and runtime
- Language template families
- Template inheritance and override mechanisms
- Embed point ordering and execution model

### Other Platforms
- Equivalent template or generator frameworks
- Language-specific generation pipelines

### Example
- Python-based generators
- Scripted or pipeline-driven generation

**Outcome:** Deterministic, repeatable generation that reflects current metadata and architecture.

---

## 4) Handcraft and Extend Code

**Purpose:** Add **human intent and business logic** without breaking regeneration.

### Clarion
- Parent classes and controlled inheritance
- Named embed points at defined program locations
- Explicit extension points protected from regeneration

### Other Platforms
- Extension via partial classes, hooks, adapters, or ports
- Clear separation between generated and handwritten code

**Outcome:** Human-written logic is isolated, protected, and respected.

---

## 5) Test and Integrate

**Purpose:** Validate correctness, quality, and system integration.

### Clarion
- Test at all levels:
  - Dictionary integrity
  - Class behavior
  - Template output
  - Embedded logic
- Application integration testing

### Other Platforms
- Unit, integration, and system testing
- Validation of generated and handcrafted components together

**Outcome:** A production-quality application that is testable, maintainable, and regenerable.

---

## Summary

This workflow ensures that:
- Architecture drives generation — not the other way around
- Metadata is a stable, independent foundation
- Code generation is deterministic and replaceable
- Handcrafted code remains safe and intentional
- Testing validates the whole system, not just the output

> **The generator accelerates development.  
The architecture preserves control.**

---

##

###

# Interesting Approaches to Code Generation

* [**CodeStencil Website**](https://codestencil.com/) - [Start here](https://help.codestencil.com/) 
* [**Transformers in Machine Learning**](https://www.geeksforgeeks.org/getting-started-with-transformers/)

# AI Approaches to Code Generation

* [AI Python Code Generator](https://galaxy.ai/ai-python-code-generator) $49.00 USD Per Month
* [**AI-Powered Free Python Code Generator**](https://syntha.ai/code-generators/python)
* [**AI Online Python Code Generator**](https://www.codeconvert.ai/python-code-generator) Other Languages, Many Code Converters
* [**AI Python Code Generator**](https://codingfleet.com/code-generator/python/) Choose your AI generation model
* [**AI Free Python Code Generator**](https://www.mymap.ai/python-code-generator)
* [**AI Free Python Generator**](https://www.yeschat.ai/features/python-generator)

---

##
###

[Code](https://github.com/RobertArtigas/DCT2CLASS_Docs)
[Wiki](https://github.com/RobertArtigas/DCT2CLASS_Docs/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###
They judge me before they know me. Thats why I'm better off alone. <br/>
**- Shrek** <br/>

##

**Everything we think is real is an illusion.** There is no such thing as time or space, energy or matter. There is no universe and there is no you. That’s what nonduality means. This isn’t high philosophy, it’s the end of philosophy. You can’t prove anything because there is no such thing as objective knowledge. That’s an actual fact, the kind that science can’t afford to acknowledge, but you can.<br/>
_-Jedvaita: The Way the World Unfolds_

<!--
Darling, a true lady takes off her dignity with her clothes and does her whorish best. At other times, you can be as modest and dignified as your persona requires. <BR/>
**_Robert A. Heinlein_**
-->

##

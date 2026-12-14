# Astra Compiler design (release 0.1)

This is the design of the Astra Compiler, written before any code. Release 0.1 of this repository is this document.

| | |
| --- | --- |
| Language | Astra 1.1, [SDEscobedo/astra-language-specification](https://github.com/SDEscobedo/astra-language-specification) (README and `grammar/astra-1.1.ebnf`) |
| Status | Draft for maintainer review |
| Code | None. The first code release starts from this design. |

In this document "the spec" means the Astra 1.1 README, "the grammar" means `grammar/astra-1.1.ebnf`, and "C1" to "C12" are the constraints of spec section 13.

## Parts

1. [Architecture](01-architecture.md): goals, the pipeline, the implementation language, packages, command line, versioning (issue #2).
2. [Front end](02-front-end.md): lexer, parser, syntax tree and diagnostics (issue #3).
3. [Internal model](03-internal-model.md): resolution, catalogs, units, time, frames, the model and its scientific data (issue #4).
4. [Output stages](04-output-stages.md): the stage interface and each planned stage, from three.js pages to LaTeX (issue #5).
5. [Conformance and roadmap](05-conformance-and-roadmap.md): tests, partial-implementation profiles and the release plan (issue #6).

## Decisions that need the maintainer

Each part ends with its open questions. The ones that shape the whole design are:

- **Implementation language:** TypeScript on Node.js and in the browser ([Architecture, section 4](01-architecture.md#4-implementation-language)).
- **First output stage after the JSON model:** the three.js scene page ([Output stages, section 4](04-output-stages.md#4-order-of-work)).
- **Where astronomical data comes from:** fetched from cited sources at compile time and kept in a lock file with its provenance, never written into the compiler from memory ([Internal model, section 6](03-internal-model.md#6-scientific-data)).

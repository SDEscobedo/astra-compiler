# 1. Architecture

## 1. What the compiler does

The Astra Compiler reads an Astra script, checks it against Astra 1.1, builds a model of the space, the observer and the products the script describes, and hands that model to one output stage per product. It is a **full implementation** in the sense of spec section 14: every script that follows the spec is accepted, and every product type (scene, image, video, diagram) has a stage.

## 2. Goals and non-goals

Goals:

- **Follow the spec exactly.** The grammar and constraints are the definition of a valid script. When the compiler and the spec disagree, the compiler is wrong.
- **Plain-English messages.** Astra is written for people who are not programmers, so every error names the line and column and says what to write instead.
- **Reproducible products.** The same script, compiler version and data lock file give the same products.
- **Traceable science.** Every astronomical value in a product carries its source (section 6 of [Internal model](03-internal-model.md)).
- **Pluggable outputs.** A new format is a new stage; the front end and the model do not change.
- **One code base for the command line, libraries and browsers,** so that interactive tools can check and run Astra as a person types.

Non-goals for the first code releases:

- Host-language functions (spec section 9 allows them as an extension). The compiler accepts only functions in mathematical notation until there is a design for running foreign code safely.
- Its own rendering engine. Scenes use three.js; images and videos are rendered from the scene stage.
- Geometries other than `euclidean`, which is the only one in 1.1.

## 3. The pipeline

```
 script.astra
     │
     ▼
 ┌──────────┐  tokens   ┌──────────┐  syntax tree  ┌──────────────┐  Astra model  ┌────────────────┐
 │  lexer   │ ────────▶ │  parser  │ ────────────▶ │ checker and  │ ────────────▶ │ output stages  │ ─▶ products
 └──────────┘           └──────────┘               │  resolver    │               └────────────────┘
                                                   └──────┬───────┘
                                                          │ asks for
                                                   ┌──────▼───────┐
                                                   │ catalogs and │ ◀── data lock file
                                                   │ data sources │ ──▶ cited sources (JPL Horizons, …)
                                                   └──────────────┘
```

| Stage | Reads | Produces | Described in |
| --- | --- | --- | --- |
| Lexer | text | tokens with positions | [Front end](02-front-end.md) |
| Parser | tokens | syntax tree, syntax diagnostics | [Front end](02-front-end.md) |
| Checker and resolver | syntax tree, catalogs | Astra model, semantic diagnostics | [Internal model](03-internal-model.md) |
| Catalogs and data sources | constant and component names | object descriptions and values with provenance | [Internal model](03-internal-model.md) |
| Output stages | Astra model, product settings | files | [Output stages](04-output-stages.md) |

Each step is a pure function of its inputs except data sources, which may use the network. A run stops before the output stages if any step reported an error (spec section 14, "Errors").

## 4. Implementation language

**Proposal: TypeScript, compiled to standard ES modules, running on Node.js 22 or newer and in current browsers.**

| Option | For | Against |
| --- | --- | --- |
| **TypeScript** | Same language as three.js, the main scene target, and as AstraSolaris, the first partial implementation; runs in the browser, so an interactive editor can check scripts as they are typed; published on npm; types catch model mistakes early | Fewer scientific libraries than Python; time scales and frames need a library chosen with care |
| Python | Astropy, SPICE wrappers and Matplotlib for diagrams; familiar to astronomers | Does not run in the browser without a heavy runtime; a three.js stage would emit JavaScript from Python |
| Rust | Fast; compiles to WebAssembly | Slower to change while the language and design are young; speed is not the limit here |

Time-scale and frame conversions use an established, cited library (for example a port of the IAU SOFA routines) chosen and recorded when that code is written, never hand-written constants.

## 5. Packages

The repository becomes a pnpm workspace. Package names are fixed at the first code release.

| Package | Contents |
| --- | --- |
| `syntax` | lexer, parser, syntax tree, syntax diagnostics |
| `model` | checker, resolver, units, time, frames, the Astra model |
| `catalog` | reserved constants, components and properties of each type, data sources and the lock file |
| `stage-json`, `stage-threejs`, `stage-svg`, `stage-latex`, `stage-terminal`, `stage-image`, `stage-video` | one package per output stage |
| `cli` | the `astra` command |
| `conformance` | the Astra 1.1 conformance suite |

The browser build includes `syntax`, `model` and the stages that do not need Node.js.

## 6. Command line and library

Command line:

| Command | Does |
| --- | --- |
| `astra check <file>` | reports every diagnostic; exit code 0 when there is no error |
| `astra compile <file> [--out <dir>] [--stage <id>]` | checks, then writes every product; `--stage` overrides the stage chosen from the script |
| `astra model <file>` | prints the Astra model as JSON |
| `astra stages` | lists the stages, with the products and settings each one supports |
| `astra data update <file>` | fetches the data the script needs and refreshes the lock file |

Library:

```ts
parse(text: string): { tree: Script; diagnostics: Diagnostic[] }
check(tree: Script, options): Promise<{ model?: AstraModel; diagnostics: Diagnostic[] }>
compile(text: string, options): Promise<{ products: Product[]; diagnostics: Diagnostic[] }>
```

`check` and `compile` are asynchronous because data sources may fetch.

## 7. Versioning

- The compiler follows semantic versioning. Release 0.1 is this design. 1.0 is the first release that passes the whole Astra 1.1 conformance suite.
- Each release lists the Astra versions it supports. A script's version line (spec section 11.10) names one of them, or the run stops (C1). A script without a version line is read as the newest supported version.
- Until 1.0, each release is a **partial implementation** (spec section 14): it lists the statements, settings and products it supports and reports the others as errors, never ignoring them.

## Open questions

1. Is TypeScript the right language for the maintainer?
2. Should the npm packages be published under a scope, and which?

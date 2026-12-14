# Astra Compiler

A compiler for **Astra**, the language for astronomy and astronautics simulation, modeling and visualization.

The language is specified in [SDEscobedo/astra-language-specification](https://github.com/SDEscobedo/astra-language-specification). This compiler implements **Astra 1.1**, whose formal grammar is in [`grammar/astra-1.1.ebnf`](https://github.com/SDEscobedo/astra-language-specification/blob/master/grammar/astra-1.1.ebnf) there. Nothing in this repository defines the language: where the compiler and the specification disagree, the specification is right.

## Status

| Release | Contents | Status |
| --- | --- | --- |
| 0.1 | Design document, no code | In progress |

The design comes before any code. It lives in [`docs/design/`](docs/design/) once it is written, and it covers the architecture, the front end, the internal model, the output stages, conformance tests and the roadmap.

## What the compiler is for

An Astra script describes a space with its objects, an observer and the products to make, in sentences close to plain English. The compiler reads a script, checks it against the specification, builds a model of the space, the observer and the products, and hands that model to an output stage for each product: a three.js page for a 3D scene, an image, a video, an SVG diagram or LaTeX.

## Related projects

- [SDEscobedo/astra-language-specification](https://github.com/SDEscobedo/astra-language-specification): the Astra language.
- [SDEscobedo/AstraSolaris](https://github.com/SDEscobedo/AstraSolaris): the Solar System model. Its terminal and its script tool are a partial implementation of Astra: they run the observer actions that the model supports.

## License

[MIT](LICENSE)

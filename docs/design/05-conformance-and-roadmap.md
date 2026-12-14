# 5. Conformance and roadmap

## 1. Conformance suite

The compiler is tested against Astra 1.1 with a suite kept in its own package, so other implementations can use it too.

```
conformance/astra-1.1/
  valid/<case>/script.astra       a script that follows the spec
  valid/<case>/model.json         the Astra model it must produce (data from a fixed lock file)
  invalid/<case>/script.astra     a script that breaks one rule
  invalid/<case>/expected.json    the diagnostic it must produce: code, line, column
```

Cases come from:

- **every example in the spec**, so the spec and the compiler cannot drift apart;
- **every grammar rule**, with at least one valid and one invalid line;
- **every constraint C1 to C12**, with a script that breaks it;
- **every reference rule** of spec section 2.3, including ambiguous and relative references.

A case that fails because the spec is unclear becomes an issue on the specification repository, not a guess in the compiler.

## 2. Golden tests for stages

Each stage has golden files: a small script, its lock file, and the exact output expected. `json`, `svg`, `latex` and `terminal` outputs are compared as text. `threejs` is checked by loading the page in a headless browser and reading the scene graph. `image` and `video` are compared with a pixel tolerance.

## 3. Partial-implementation profiles

A **profile** is a machine-readable list of the statements, settings and products an implementation supports (spec section 14). The compiler can check a script against a profile (`astra check --profile <file>`), and each stage's `supports` is a profile.

The first profile describes the **Solar System terminal** of SDEscobedo/AstraSolaris, an interactive partial implementation of Astra: each line typed into the terminal is read as an observer action. Its reference is `docs/astra-1.0.md` in that repository.

| Astra 1.1 | Terminal command | Notes |
| --- | --- | --- |
| `goto <object>` | `goto <object>` | same meaning |
| `jump to <object>` | `jump to <object>` | same meaning |
| `show <object>`, `hide <object>` | `show <object>`, `hide <object>` | same meaning |
| `around` (current target) | `around` | the terminal turns by 90° |
| `zoom`, `zoom in` | `zoom` | the terminal zooms by a factor of 1.5 |
| `zoom out` | `-zoom` | the terminal halves the zoom |
| `set orientation target to <object>` | `target <object>` | |
| `set date to <date>` (space) | `date <date>` | |
| `around <object>`, `… by <angle>`, `zoom to <object>`, `… by <factor>`, positions, other settings | none | not supported by the terminal |

The terminal's other commands (`mode`, `link`, `view … from …`, `approach`, `away`, `-around`, the display commands, `load xyz`, `unload`, `closest`, `clear`) are extensions of the Solar System model in the sense of spec section 14. The `terminal` stage emits only the commands in this table.

## 4. Roadmap

| Release | Adds | Done when |
| --- | --- | --- |
| 0.1 | this design | the maintainer accepts it |
| 0.2 | workspace, lexer, parser, syntax tree, diagnostics, `astra check` for syntax | every grammar and front-end constraint case of the suite passes |
| 0.3 | resolver, catalogs for the reserved constants with their data queries, lock file, units, time, frames, the Astra model, `json` stage | every valid case produces its model; every invalid case its diagnostic |
| 0.4 | `threejs` scene stage, static and dynamic spaces, observer sequences | the spec's scene examples render and their golden tests pass |
| 0.5 | `svg` and `latex` diagram stages | diagram golden tests pass |
| 0.6 | `terminal` stage and the AstraSolaris profile | scripts in the profile run in the Solar System model |
| 0.7 | `image` and `video` stages | the spec's Venus example produces an image like the spec's picture |
| 0.8 | `gravitate`, after its integrator is designed | gravity cases pass |
| 1.0 | full Astra 1.1 | the whole conformance suite passes |

Each release before 1.0 is a partial implementation and says what it supports.

## Open questions

1. Should the conformance suite move to the specification repository, so that it belongs to the language rather than to this compiler?

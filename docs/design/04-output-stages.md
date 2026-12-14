# 4. Output stages

An output stage turns the Astra model into the files of one product. Stages are independent of each other and of the front end, so a new format is a new stage.

## 1. The stage interface

```ts
interface Stage {
  id: string                          // "threejs", "svg", "latex", …
  products: ProductType[]             // which of scene, image, video, diagram it makes
  formats: string[]                   // values of `set format to …` it answers to
  supports: Capabilities              // statements, settings and actions it can show
  defaults: { stepDuration?: Seconds; zoomFactor?: number; aroundAngle?: Radians }
  emit(model: AstraModel, product: ProductModel, context: StageContext): Promise<OutputFile[]>
}
```

- `supports` lists what the stage can represent. Before emitting, the compiler compares it with what the script uses and reports anything unsupported as an error with its line (spec section 14). A diagram stage, for example, cannot show `vision_type infrared`.
- `defaults` fill what the spec leaves to the implementation: a step's duration, the factor of a bare `zoom`, the angle of a bare `around`, the distance of a position without one.
- `context` gives the output directory, the file name from `set file`, and the provenance to cite.

## 2. Choosing a stage

1. If the command line names a stage (`--stage`), use it.
2. Otherwise, if the output block has `set format`, use the stage that answers to that format and makes that product type.
3. Otherwise use the default stage of the product type (section 3).

Stages are registered in a table built into the compiler. External stages are packages that export a `Stage` and are named in a project configuration file; they are listed by `astra stages` with the built-in ones.

## 3. Planned stages

| Stage | Product types | Output | Notes |
| --- | --- | --- | --- |
| `json` | all | the Astra model as JSON | for tests, debugging and other tools |
| `threejs` | scene (default) | a self-contained HTML page with a JavaScript module and three.js | the observer's sequence and the processes run as an animation on one timeline; `controller` chooses how a person can move; data and its sources travel in the page |
| `svg` | diagram (default) | SVG | objects, orbits and auxiliary objects (`axis`, `plane`, `angle`, `label`) drawn to scale or schematically, with labels |
| `latex` | diagram | a standalone `.tex` file with a TikZ figure | for papers; the same drawing as `svg`, with LaTeX labels |
| `image` | image (default) | PNG or JPEG | renders the `threejs` page in a headless browser at the observer's position and `resolution` |
| `video` | video (default) | MP4 or WebM | renders the `threejs` page frame by frame over the timeline at the `frame rate`, then encodes the frames |
| `terminal` | scene | a script of Solar System terminal commands for SDEscobedo/AstraSolaris | maps the observer actions the terminal supports (see [Conformance](05-conformance-and-roadmap.md#3-partial-implementation-profiles)); anything else is reported as unsupported |

`image` and `video` reuse `threejs`, so there is one scene renderer to keep right.

## 4. Order of work

1. **`json`**, with the model: it makes every later test possible.
2. **`threejs`**: the scene is the heart of Astra and the base of `image` and `video`.
3. **`svg`** and **`latex`**: diagrams need no renderer and serve papers and teaching.
4. **`terminal`**: lets Astra scripts drive the Solar System model.
5. **`image`**, then **`video`**: they need a headless browser and an encoder in the toolchain.

## Open questions

1. Is the scene stage the right first target after `json`, or would the maintainer rather start with diagrams?
2. Should the `terminal` stage replace the script compiler that AstraSolaris has today, once it exists, or live beside it?

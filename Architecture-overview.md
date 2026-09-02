# Architecture overview: from text file to pixels

gcode-preview takes a G-code file — the plain-text move-by-move instructions a slicer produces for a 3D printer — and turns it into an interactive 3D rendering in a browser canvas. This page is the map: what the pipeline stages are, which file owns what, and where to read next. If you only read one page before touching the code, read this one.

![Pipeline diagram: the GCodePreview facade orchestrates Parser (text to commands), Interpreter (commands to polyline Paths), Job (paths, state, layers, tool buckets), ObjectsManager (paths to line or tube meshes), and SceneManager (scene, cameras, render loop), ending at the canvas via WebGLRenderer](images/pipeline-overview.svg)

## The pipeline at a glance

| Stage | File | Consumes | Produces |
|---|---|---|---|
| `GCodePreview` | `src/gcode-preview.ts` | your G-code (string or stream) | a populated `Job` + a drawn scene |
| `Parser` | `src/parser/gcode-parser.ts` | raw text | `GCodeCommand[]` + thumbnail metadata |
| `Interpreter` | `src/interpreter.ts` | `GCodeCommand[]` | `Path` polylines inside a `Job` |
| `Job` / `Path` | `src/job.ts`, `src/path.ts` | paths as they finish | indexed layers, tool buckets, bounding box |
| `ObjectsManager` | `src/objects-manager.ts` | `Path[]` | `LineSegments2` / `BatchedMesh` objects |
| `SceneManager` | `src/scene-manager.ts` | a `Job` + those objects | frames on the canvas |

## Stage by stage

### GCodePreview — the front door

`GCodePreview` is the class users instantiate and the only orchestration layer. It owns one instance of everything below and exposes two entry points:

- **`processGCode(gcode)`** — parse everything, interpret everything, then render progressively.
- **`processGCodeStream(stream)`** — read a `ReadableStream` chunk by chunk; each chunk is parsed and interpreted *immediately* (`splitChunk` in `src/helpers/split-chunk.ts` keeps partial last lines out of the parser until their newline arrives), and rendering happens at the end.

It also wires up the optional extras: the dev GUI and FPS stats (`devMode`), and drag-and-drop (`droppable`). The public API surface is deliberately tiny — exactly `GCodePreview`, `GCodeCommand`, `Job`, `Parser`, `SceneManager` — and is pinned by tests (`src/__tests__/public-api.ts`).

### Parser — text to commands

A hand-rolled, single-pass tokenizer (no regex) walks each line and produces `GCodeCommand { gcode, params, comment }` objects — `G1 X10.5 E0.2` becomes `{ gcode: 'g1', params: { x: 10.5, e: 0.2 } }`. Two design points worth knowing:

- **Garbage stops at the door.** Parameters that don't parse to a finite number are *dropped*, not passed through as `NaN`. Everything downstream can then safely write `x ?? state.x` without NaN-poisoning the job state.
- **Parsing is additive.** Calling `parseGCode` again with the next chunk only tokenizes the new lines; thumbnails embedded in slicer comments (`thumbnail begin … end`) are accumulated across chunks into `parser.metadata.thumbnails`.

### Interpreter — commands to geometry-ready paths

The interpreter executes commands against a `Job`, tracking printer state (position, tool, units) and appending points to the current `Path`. Dispatch is a handler registry: a `Map` from lowercase gcode (`g1`, `t0`) to a handler function, each living in its own module under `src/interpreter/commands/` (`linear-move`, `arc-move`, `home`, `set-units`, `select-tool`). Supporting a new command means writing a handler module and registering it in the map (`g0`/`g1` moves, `g2`/`g3` arcs, `g20`/`g21` units, `g28` home, `t0`–`t7` tool select; unknown commands are skipped).

The central decision happens per move: **`e > 0` means extrusion, anything else is travel**. Whenever a move's type differs from the current path's, the path is finished and a new one starts — so a `Path` is always a run of same-type moves, which is exactly the granularity the renderer wants. `G2`/`G3` arcs don't survive as curves: a dedicated `ArcTessellator` (`src/arc-tessellator.ts`) flattens them into short chords right here, choosing the segment count so no chord deviates more than 0.05 mm from the true arc (configurable via the interpreter's `arcChordTolerance` option), so everything downstream deals only in polylines.

Un-homed axes are assumed to be at 0 (files that never issue `G28`/absolute positioning still render), and only *extrusion* points grow the bounding box — travel moves can wander far outside the printed object.

### Job, Path, and the indexers — the data model

![Job data model: a Job owns paths in print order, printer State, and a bounding box; each added path flows through TravelTypeIndexer, LayersIndexer, and ToolIndexer; a Path holds its type, tool, layer index and flat vertices, and can produce tube or line geometry](images/job-data-model.svg)

`Job` is the in-memory model of the print. `paths` holds every `Path` in print order; everything else is an *index* over that list, maintained incrementally by three indexers as each path is added:

- **`TravelTypeIndexer`** — splits into travels vs extrusions.
- **`LayersIndexer`** — detects layers: a new `Layer` opens when an extrusion path's Z rises by more than a tolerance (default 0.05 mm), and each path gets stamped with its `layerIndex`. Layer *height* is derived from the Z delta, not assumed.
- **`ToolIndexer`** — buckets extrusion paths per tool (`T0`–`T7`), which is what makes per-tool coloring cheap later.

The indexers are **self-pruning**: one that discovers it doesn't apply (e.g. `LayersIndexer` on a vase-mode print whose Z rises continuously) throws, removes itself, and the job keeps working — it simply reports `isPlanar === false` and has no layers.

One subtle method makes streaming work: `resumeLastPath()` pops the most recent path back out of every index so the next chunk's commands can keep appending to it. A path that spans a chunk boundary ends up as one path, not two.

### ObjectsManager — paths become three.js objects

Everything that turns `Path`s into renderable objects lives here, in one of two modes:

- **Lines** (default, fast): all segments of many paths are packed into one big vertex buffer (`packLineVertices`) feeding a single `LineSegments2` with screen-space line width. The per-layer brightness gradient rides on vertex colors here.
- **Tubes** (`renderTubes: true`, realistic): each path becomes an `ExtrusionGeometry` — a bead-shaped prism — and all geometries of a tool are merged into one `BatchedMesh` so the whole tool draws in a single call. The full math is on [How tube geometry works](How-tube-geometry-works).

The ObjectsManager also owns per-tool materials and colors (with a hot-pink fallback when a tool has no configured color), the top-layer / last-segment highlight overlays, the layer-range clipping planes, the build-volume grid and bounding-box helpers, and the **Z-up → Y-up conversion**: G-code is Z-up, three.js is Y-up, so the two containing groups (`Extrusions`, `Travel Moves`) are rotated −90° about X. Geometry itself is always built in G-code coordinates.

It is deliberately *incremental*: `renderPaths` can be called repeatedly with a growing prefix of the job's paths and will only build objects for paths it hasn't rendered yet. That property is what progressive rendering leans on.

### SceneManager — the stage crew

The SceneManager owns what surrounds the objects: the `Scene`, the camera (perspective or orthographic, hot-swappable), the `WebGLRenderer`, `OrbitControls`, camera persistence to `localStorage`, and the continuous `requestAnimationFrame` loop that redraws as you orbit. Most appearance properties you set on it (`extrusionColor`, `lineWidth`, `renderTubes`, …) are pass-throughs to the ObjectsManager; what it keeps for itself is the *layer-range logic* — converting "show layers 10–50" into Z clipping bounds — and the render orchestration below.

### Progressive rendering

A big file can produce hundreds of thousands of paths, and building all their geometry in one go would freeze the tab. `renderAnimated()` therefore spreads geometry creation over ~60 animation frames: each frame hands the ObjectsManager a larger prefix of `job.paths`, the ObjectsManager builds only the new ones, and the model visibly "prints itself" as it loads. Highlights (top layer, last segment) are only applied on the final full pass, since the top layer doesn't exist until the end.

## Two render modes, one mental model

| | Lines | Tubes |
|---|---|---|
| Object type | `LineSegments2` (fat lines) | `BatchedMesh` of `ExtrusionGeometry` |
| Geometry cost | ~2 vertices per segment | ~5 vertices per path point |
| Looks like | slicer preview | actual extruded plastic |
| Layer clipping | three.js clipping planes | shader `discard` on world Y |
| Gradient / highlights | vertex colors | per-tool materials |

Both modes agree on physical placement: G-code Z is the *top* of the deposited bead, so lines are drawn at the bead's mid-height and tubes occupy `[Z − lineHeight, Z]` — which is why layer clipping cuts both at the same heights.

## Where to read next

- **[How tube geometry works](How-tube-geometry-works)** — the math of turning polylines into bead-shaped meshes: cross-sections, miter joins, frames, buffers, and contributor advice.
- **Arc tessellation (G2/G3)** — `src/arc-tessellator.ts` and `src/interpreter/commands/arc-move.ts` (wiki page planned).
- **Layer detection and the self-pruning indexers** — `src/indexers.ts` (wiki page planned).
- **Parsing and streaming** — `src/parser/gcode-parser.ts`, `src/helpers/split-chunk.ts` (wiki page planned).
- **API reference** — [gcode-preview.web.app/docs](https://gcode-preview.web.app/docs) (TypeDoc, generated from source).
- **Usage and quick start** — the [README](https://github.com/xyz-tools/gcode-preview#readme).

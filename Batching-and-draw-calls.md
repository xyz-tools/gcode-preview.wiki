# Batching and draw calls

A sliced print is tens of thousands of individual moves. The natural object-oriented rendering — one three.js `Mesh` per `Path` — would be unusably slow, and almost none of that slowness would come from the GPU. This page explains how gcode-preview keeps the object count tiny: one `BatchedMesh` per tool color in tube mode, packed `LineSegments2` buffers in line mode, and the buffer-packing trick with its measured receipts. All of it lives in `src/objects-manager.ts`.

## Why draw-call count matters

Every visible object in a three.js scene costs a **draw call**: the CPU walks the scene graph, culls, sorts, binds the object's material and buffers, uploads its uniforms, and asks the GPU to draw. That per-object overhead is paid every frame, whether the object holds 12 triangles or 12 million — and the continuous render loop (orbiting, zooming) redraws every frame.

GPUs are throughput machines: they would much rather draw one 5-million-triangle mesh than 50 000 hundred-triangle meshes. With one object per path, a big print means tens of thousands of draw calls per frame, and the frame time is spent on the CPU *submitting* work while the GPU idles — the classic "CPU-bound renderer".

![Comparison: one mesh per path produces tens of thousands of draw calls per frame and the CPU starves the GPU; batching merges all paths of a tool into one BatchedMesh, giving roughly one draw call per tool](images/draw-calls.svg)

The fix is the same in both render modes: **merge everything that shares a material into one object**. The material is the boundary because a draw call can only use one — which is exactly why the batching granularity below is "per tool color".

## Tube mode: one `BatchedMesh` per tool

When `renderTubes` is on, `ObjectsManager.renderPaths()` buckets the extrusion paths by tool number (`Map<toolIndex, Path[]>`) and hands each bucket to `renderExtrusionTubes()`:

1. **One material per tool**, cached in `getOrCreateToolMaterial(toolIndex, color)` — the custom lighting `ShaderMaterial` from `colorMaterial.ts`, seeded with the current clipping uniforms. Recoloring a tool later mutates this material's uniform; no geometry is touched.
2. **One `ExtrusionGeometry` per path** — the bead-shaped prisms described in [How tube geometry works](How-tube-geometry-works).
3. **One `BatchedMesh` per bucket** — `createBatchMesh()` sums the vertex counts, constructs `BatchedMesh(geometries.length, maxVertexCount, undefined, material)`, and `addGeometry()`s every path into it. (`addInstance?.()` is called optional-chained: the method doesn't exist on the older three.js versions the library still supports, where `addGeometry` alone suffices.)

The result: a single-color print renders all its extrusions in about one draw call; an 8-tool print in about eight. `renderer.info.render.calls` (visible in the dev GUI) tells you the real number.

Highlight overlays (top layer, last segment) get their own small batch with a **non-cached** material — deliberately, so recoloring a tool can never bleed into a highlight, and vice versa (`renderExtrusionsInColor`, `createHighlightMaterial`).

## Line mode: one `LineSegments2` per batch

Line mode has the same shape with different primitives: all paths of a batch are packed into a single `LineSegmentsGeometry` rendered by one `LineSegments2` with a `LineMaterial` (three.js "fat lines" — real screen-space width, unlike 1px `gl.LINES`). Travels get one batch, each tool's extrusions get another.

Per-layer shading doesn't break the batch either: the brightness gradient rides on **vertex colors** (`packLineColors`, a grayscale multiplier per segment endpoint), which the shader multiplies against the material's base color. Changing the extrusion color is still a one-line `material.color` write — the ramp reapplies itself, no rebuild.

## The `packLineVertices` tale

Merging thousands of paths into one geometry means building one big position buffer, and *how* you build it matters as much as building it at all.

`LineSegmentsGeometry` wants independent segments — six floats (two endpoints) per segment, interior points duplicated:

![A four-point path expands into three independent segments, each contributing six floats to a flat Float32Array; interior points appear twice, and the buffer is sized up front and filled in place with a cursor](images/pack-line-vertices.svg)

The obvious implementation pushes numbers onto a plain JavaScript array and lets `setPositions()` convert it. That pays three hidden costs:

1. **Repeated growth** — a plain array doubles and copies as it grows; a 650k-float model reallocates many times.
2. **Boxed storage** — a JS number array is not a compact float buffer; the engine may store heap-allocated doubles with pointer indirection.
3. **The final copy** — `setPositions()` still has to copy the whole array into a `Float32Array` at the end.

`packLineVertices()` instead does a **counting pass first** — `segments = Σ ceil((path.vertices.length − 3) / 3)` — allocates `Float32Array(segments × 6)` once, and fills it in place with a cursor. The receipt, from the comment in the source:

> Sized up front and filled in place. Pushing onto a plain array instead makes it grow repeatedly and leaves setPositions to copy the whole thing into a Float32Array, which **measured ~4× slower on a 650k float model**.

Two physical corrections are baked in during the same copy, for free: `z − lineHeight / 2` (G-code Z is the *top* of the bead, so the line is drawn at the bead's mid-height — otherwise the layer clipping plane cuts it) and a small `y − 0.1` nudge. `packLineColors` walks the identical segmentation so positions and colors always line up.

The tube pipeline applies the same discipline one level down: `ExtrusionGeometry` pre-sizes and cursor-fills all its buffers too (see [the buffer section](How-tube-geometry-works#buffer-layout-indexing-and-uvs) of the tube page).

## Batching meets progressive rendering

Progressive rendering (`renderAnimated()`) draws the model over ~60 animation frames, passing a growing prefix of `job.paths` each frame. That interacts with batching in two ways worth knowing:

- **Dedup is the contract.** `takeUnrendered()` filters each call against a `Set` of already-drawn paths, so overlapping prefixes are safe and each path is built exactly once. `claimPaths()` is the same mechanism used by highlights to say "I drew this one, skip it in the tool batch."
- **Batches are per call, not global.** Each frame's *new* paths become their own `BatchedMesh` / `LineSegments2`. A fully loaded scene therefore holds roughly `frames × tools` objects — on the order of a hundred, not one per tool. That is still hundreds of times fewer than per-path objects, and it is the price of showing the model "printing itself" instead of freezing the tab. A full re-render (e.g. after a settings change) rebuilds into fewer, larger batches.

Rebuild-triggering property changes (line width, tube toggle) are **debounced 100 ms** (`requestRebuild`): dragging a slider fires a change per pixel, and without coalescing each one would discard and rebuild every geometry in the scene. Cheap changes (colors, lights, clipping) never rebuild — they mutate materials in place.

## Measuring it yourself

Enable `devMode: true` and open the *Render Info* folder: `renderer.info.render.calls` and `.triangles` update live, and `lastRenderTime` tracks the full-render cost. Orbit the camera while watching `calls` — that number is what this whole page is about keeping small. For before/after comparisons, use a large real-world file: allocation and draw-call effects only show up at scale.

## Where to look

| What | Where |
|---|---|
| Batching, packing, dedup, debounce | `src/objects-manager.ts` |
| Tube geometry being batched | `src/extrusion-geometry.ts` via `Path.geometry()` |
| The per-tool shader material | `src/helpers/colorMaterial.ts` |
| Progressive rendering driver | `src/scene-manager.ts` → `renderAnimated()` |
| Tests | `src/__tests__/objects-manager.ts` |

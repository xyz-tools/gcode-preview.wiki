# How tube geometry works

When *render tubes* is enabled, every extrusion path is turned into a solid 3D mesh by `ExtrusionGeometry` (`src/extrusion-geometry.ts`). This page explains the math behind it — and, just as importantly, the 3D-printing physics that motivated each decision: where the nozzle tip is, how molten plastic actually leaves it, and what shape it takes once deposited.

**Where it sits in the pipeline:** the interpreter turns G-code into `Path` objects (polylines of `(x, y, z)` points). `Path.geometry()` hands those points to `ExtrusionGeometry`, which produces a `THREE.BufferGeometry`; the `ObjectsManager` (`src/objects-manager.ts`) then merges all geometries of the same tool color into a single `BatchedMesh`.

## The physical model: what a nozzle actually deposits

Everything in `ExtrusionGeometry` follows from three physical facts about FDM printing:

1. **G-code coordinates are nozzle-tip coordinates.** When a slicer emits `G1 X10 Y20 Z0.4 E1.2`, the `Z0.4` is where the *tip of the nozzle* is — not the middle of the plastic it leaves behind.
2. **The bead is squashed, not round.** Molten filament is forced out of the nozzle and immediately pressed between the flat nozzle face above and the previous layer (or the bed) below. The result is a flattened, roughly oval bead that is much wider than it is tall — typically something like 0.4–0.6 mm wide but only 0.2 mm high.
3. **The bead hangs *below* the nozzle.** Since the nozzle tip rides along the top of the fresh bead, the plastic occupies the space from the previous layer's top surface up to the nozzle: the interval `[Z − layerHeight, Z]`.

![Side view of a nozzle depositing a bead: the nozzle tip at the G-code Z coordinate coincides with the top of the freshly deposited bead, whose bottom rests on the previous layer at Z − lineHeight](images/bead-deposition.svg)

Each of these facts maps directly to a decision in the code:

| Physical fact | Geometry decision |
|---|---|
| Bead is wide and flat | Cross-section scaled by `lineWidth` horizontally, `lineHeight` vertically |
| Nozzle tip = top of bead | Every vertex shifted down by `lineHeight / 2` |
| Beads stack layer on layer | Bead bottom lands exactly on the previous layer's top, so layers render flush with no gaps |

## The cross-section: a diamond, not a circle

`ExtrusionGeometry` sweeps a ring of `radialSegments` vertices along the path. The constructor defaults to 8 segments, but the real-world caller — `Path.geometry()` in `src/path.ts` — hardcodes **4**. So each "tube" is a prism whose cross-section is a 4-vertex diamond: one vertex at the top of the bead, one at the bottom, one at each side.

![Left: a real bead cross-section, a flattened oval about three times wider than tall. Right: the 4-vertex diamond ExtrusionGeometry uses, with lineWidth as its horizontal diagonal and lineHeight as its vertical diagonal, overlaid on the real bead outline](images/tube-cross-section.svg)

Why a diamond is the right cheap approximation of a squashed bead:

- Its **silhouette matches**: widest at mid-height, tapering toward top and bottom — exactly how a deposited bead meets its neighbors. A circular tube of diameter `lineWidth` would be 3× too tall; one of diameter `lineHeight` would leave gaps between adjacent lines.
- Its **footprint is honest**: the side vertices sit at exactly `± lineWidth / 2`, so adjacent beads printed at the slicer's line spacing visually touch, the way real walls fuse together.
- It is the **minimum geometry** that does this: 4 vertices per ring instead of the 9+ a smooth tube needs. On a model with millions of path points, radial segment count is the single biggest multiplier on vertex count.

Combined with the shading trick described below, the diamond reads as a rounded bead at normal zoom levels.

### Ring parameterization and the shared trig cache

The ring is parameterized the same way as a classic tube: vertex `j` sits at angle `θⱼ = 2πj / radialSegments`, and its direction in the ring plane is

```
ringNormal(j) = cos(θⱼ)·N + sin(θⱼ)·B
```

where `N` and `B` are the two axes of the ring plane (see [Sweeping the ring](#sweeping-the-ring-along-the-path)). Two implementation details are worth knowing:

- **The trig tables are cached and shared.** `sin(θⱼ)` and `cos(θⱼ)` depend only on `radialSegments`, and every geometry in a job uses the same value. `ringTrig()` computes them once into `Float64Array`s stored in a module-level `Map`, and every `ExtrusionGeometry` instance reads from the same arrays. They are documented as read-only — never mutate them.
- **The cosine is negated** (`cos[j] = -cos(θⱼ)`). This rotates the ring half a turn, which controls where vertex `j = 0` — the *seam*, the duplicated vertex where the ring closes on itself — ends up. For a horizontal print move this puts the seam on the vertical axis of the bead. With 4 segments the shape is identical either way (vertices land on `±N` and `±B` regardless); only the seam and the UV wrap location move.

Each ring actually stores `radialSegments + 1` vertices: the first and last are at the same position but carry different UV coordinates, which is the standard way to let a texture wrap around a closed ring.

### Anisotropic scaling: extrusion width ≠ layer height

A round tube would offset each vertex by `radius · ringNormal`. Because a real bead is squashed, `ExtrusionGeometry` instead scales the offset **per world axis** in `generateSegment`:

```js
vertex.x = P.x + lineWidth  * normal.x * 0.5;
vertex.y = P.y + lineWidth  * normal.y * 0.5;
vertex.z = P.z + lineHeight * normal.z * 0.5;
```

X and Y (the bed plane) get half the *extrusion width*; Z gets half the *layer height*. These are exactly the two knobs a slicer exposes: how wide a line the nozzle lays down, and how much the bed drops between layers. For a typical `0.6 × 0.2` mm line this squashes the ring 3:1, matching the real bead.

Note the squash is applied in **world axes**, not ring axes. For horizontal moves — the overwhelming majority of print moves, since plastic is deposited layer by layer — the ring plane contains the world Z axis and the result is exactly the diamond pictured above. For moves with a vertical component (spiral/vase mode, non-planar printing) the ring is tilted, so its vertices sample the width and height scales at intermediate angles and the cross-section comes out between the two extremes. That is an accepted approximation: those moves are rare, and the true shape of a bead extruded on a slope is not well-defined anyway.

### G-code Z is the *top* of the bead

After the offset above, every stored Z is shifted down by half the line height:

```js
vertices[vertexCursor++] = vertex.z - lineHeight * 0.5;
```

This is the "nozzle-tip coordinates" fact from the physical model made concrete. The path point `P` is where the nozzle tip was, and the nozzle tip rides on the *top surface* of the bead it deposits. Without this shift, the bead would be rendered centered on the nozzle position — half of it floating *above* the nozzle, where in reality there is a solid brass nozzle, not plastic. A first layer printed at `Z 0.2` with 0.2 mm layer height would float with its centerline at 0.2 mm and its top at 0.3 mm instead of sitting on the bed.

With the shift, the bead occupies `[Z − lineHeight, Z]`: top surface at nozzle height, bottom resting on the previous layer — so consecutive layers stack flush, just like the physical print.

This convention matters elsewhere too: the layer-range clipping planes and the line-mode renderer (`packLineVertices` in `objects-manager.ts`) apply the same half-height convention, so both render modes clip at the same physical heights.

## Sweeping the ring along the path

### Corner tangents: the angle bisector (miter joins)

A print path is a polyline: the nozzle moves in straight segments and changes direction at each point. At each such corner the code must decide which plane the ring lies in. `computeCornerAngles(i)` computes the corner tangent as the normalized sum of the normalized incoming and outgoing directions:

```
t = normalize( normalize(Pᵢ − Pᵢ₋₁) + normalize(Pᵢ₊₁ − Pᵢ) )
```

This is the **angle bisector** of the corner — the same construction as a miter join in 2D line rendering. Placing the ring perpendicular to the bisector lets the two adjoining segments share one ring, so segments connect watertight with no gap and no overlap — mirroring the physical reality that the bead is *continuous* through a corner (the extruder doesn't stop and restart), at the cost of only one ring per path point instead of two.

![Top view of a path corner: incoming and outgoing direction vectors at point P, their angle-bisector tangent t, and the shared ring plane perpendicular to t where the two tube segments meet exactly](images/miter-join.svg)

Endpoints fall out of the same formula for free: `points[i - 1] || P` makes the missing neighbor equal to `P` itself, its difference normalizes to the zero vector (three.js's `normalize()` leaves a zero-length vector unchanged rather than producing NaN), and the tangent degenerates to just the outgoing (or incoming) direction.

One subtlety: a true miter join would also *stretch* the ring in the bisector plane by `1 / cos(θ/2)` (the miter factor) so the tube walls stay parallel to each segment. `ExtrusionGeometry` keeps the ring at its nominal size, so very sharp corners pinch the bead slightly instead of spiking outward. That is visually safer — and arguably closer to reality, since slicers reduce flow through sharp corners precisely to avoid the blob a naive miter would represent.

### Building the ring plane: an orthonormal frame without Frenet

Given the tangent `t`, the code needs two perpendicular axes `N` and `B` spanning the ring plane. Earlier versions used three.js's `Curve.computeFrenetFrames()`; the current code inlines a cheaper construction:

1. Pick the world axis (`x`, `y` or `z`) along which `|t|` has the **smallest** component — the axis "most perpendicular" to the tangent. This guarantees the next cross product is well-conditioned (never crossing two near-parallel vectors).
2. `v = normalize(t × axis)`
3. `N = t × v`
4. `B = t × N`

Two cross products later, `{t, N, B}` is an orthonormal frame. For any horizontal move the selected axis is world Z, which makes `N` vertical and `B` horizontal in the bed plane — exactly the axes the diamond wants: its height vertex pair aligned with gravity and layer stacking, its width vertex pair lying in the bed plane.

**Known tradeoff:** this frame is computed independently at every point, with no continuity constraint between consecutive rings (unlike *rotation-minimizing frames*). When the tangent crosses a region where the "smallest axis" choice flips, the frame can rotate abruptly and the ring twists between two consecutive rings. Because printing is layer-by-layer, real paths are almost entirely horizontal, all horizontal moves pick the same axis, and the twist is rarely visible — but it is a real limitation to keep in mind for steep non-planar paths.

## Shading: smooth normals on a faceted prism

The per-vertex normal written to the `normal` attribute is the **un-squashed ring direction** `cos·N + sin·B` — not the true face normal of the diamond prism.

This is the trick that makes 4 radial segments viable: with smooth radial normals, lighting varies continuously around the bead exactly as it would on a round tube, so the renderer shades the 4-sided prism as if it were smooth — the way an actual glossy plastic bead catches light on its curved surface. If the true face normals were used, each of the four faces would be flat-shaded and the print would look like it was made of ribbon, not extruded filament. The cost is that the normals are technically wrong for the squashed shape (a true ellipse normal is not the radial direction either) — invisible in practice under the simple diffuse lighting of `colorMaterial.ts`.

## Buffer layout, indexing and UVs

All buffers are **pre-allocated at exact size** from the path topology and filled in place with cursor variables — growing plain JS arrays and letting three.js copy them into typed arrays afterwards was measurably slower on large models:

```
ringSize    = radialSegments + 1                                // seam vertex duplicated
vertexCount = (points.length + 1) * ringSize                    // +1: see "quirks" below
uvCount     =  points.length      * ringSize
indexCount  = max(0, points.length − 1) * radialSegments * 6    // 2 triangles per quad
```

- **Index width is chosen dynamically:** `Uint16Array` when `vertexCount ≤ 65535`, `Uint32Array` above. Indices only ever reference the geometry's own vertices, so the widest needed value is `vertexCount − 1`.
- **Triangulation:** between consecutive rings, each of the `radialSegments` quads is split into two triangles. (Heads-up when reading the code: in `generateIndices` the loop letters swap roles — `j` walks *rings along the path* and `i` walks *around the ring*, the opposite of `generateSegment`.)

![Two rings of five vertices each, drawn as two rows; one quad between them is highlighted and split by its diagonal into triangles (a, b, d) and (b, c, d), with the index formulas for a, b, c, d shown](images/quad-triangulation.svg)

- **UVs:** `u = i / points.length` runs along the path, `v = j / radialSegments` wraps around the ring. The duplicated seam vertex is what allows `v` to reach exactly 1.0.

### Allocation discipline

Beyond the buffer pre-sizing and the shared trig cache, all temporary vectors (`tangent`, `cornerNormal`, `cornerBinormal`, `cross`, `nextDirection`, `vertex`, `normal`, `uv`) are hoisted out of the per-point loop and reused. `computeCornerAngles` runs once per point; allocating fresh `Vector3`s there meant hundreds of thousands of short-lived objects on a real model. The returned `N`/`B` are shared scratch — `generateSegment` must consume them before the next call, and callers must never store references to them.

## Known quirks

- **A duplicate, unindexed closing ring.** `generateBufferData()` calls `generateSegment(points.length − 1)` one extra time after the main loop, appending a second copy of the last ring — that is the `+ 1` in the `vertexCount` formula. `generateIndices()` never references it, so it is allocated and written but not rendered. It is a vestige of the closed-loop geometry support that was removed (PR #348).
- **Attribute counts differ.** Because of that extra ring, the `position`/`normal` attributes hold one more ring than the `uv` attribute (`(points.length + 1) · ringSize` vs `points.length · ringSize`). Harmless for rendering since the extra ring is unindexed, but surprising if you inspect the buffers.
- **`radialSegments` is effectively always 4.** The constructor accepts any value (default 8), but `Path.geometry()` passes 4 unconditionally.
- **Paths need at least 2 points.** `Path.geometry()` returns `null` (with a console warning) for anything shorter.

## Advice for contributors

`ExtrusionGeometry` is the hottest code in the library: it runs once per path point, and a real print file has hundreds of thousands to millions of points. Micro-decisions that are irrelevant elsewhere (one allocation, one redundant `sqrt`) are multiplied by that count here. If you touch this file, keep the following in mind.

### Performance ground rules

- **No allocations inside the per-point or per-ring-vertex loops.** Every temporary (`vertex`, `normal`, `tangent`, …) is hoisted and reused; keep it that way. A single `new Vector3()` inside `generateSegment` means millions of short-lived objects and visible GC pauses on large files.
- **Keep the buffer-size formulas in sync with what you write.** The typed arrays are pre-allocated to *exact* size from `ringSize`, `vertexCount`, `uvCount` and `indexCount`. If you change the topology (extra rings, different seam handling, per-face vertices), update the formulas in the same commit. This failure is **silent**: writing past the end of a typed array does not throw, it just drops the write — the symptom is missing or corrupted geometry far from the code you changed, with no error in the console.
- **Mind the 16-bit index boundary.** The index array is `Uint16Array` below 65 536 vertices and `Uint32Array` above. If your change increases vertices per point, more geometries will cross that line — correctness is handled automatically, but memory and upload size double for those.
- **The `ringTrig` tables are shared and read-only.** Every geometry instance gets the *same* `Float64Array`s. Never write to them, and never hand them to code that might. If you need per-instance trig values, copy first.
- **`computeCornerAngles` returns shared scratch.** The `N`/`B` vectors it returns are module-lifetime temporaries, overwritten on the next call. Consume them immediately; storing a reference (in an array, a closure, a promise) gives you values from a *different corner* later. This is the easiest bug to introduce in this file.
- **Think before raising `radialSegments`.** It is the single biggest multiplier on total vertex count. Going from 4 to 8 doubles every buffer in every geometry in the scene. If you make it configurable, the trig cache and buffer formulas already cope — but benchmark the worst-case model, not the benchy.

### Correctness pitfalls

- **The Z convention is shared by three places.** "G-code Z is the top of the bead" (`− lineHeight / 2`) is applied independently in `ExtrusionGeometry`, in `packLineVertices` (line mode), and assumed by the layer-clipping planes — all in `objects-manager.ts`. Change the convention in one place and layer clipping will slice tubes and lines at different heights. Grep for `lineHeight` before touching it.
- **The loop letters swap meaning.** In `generateSegment`, `i` is the path point and `j` walks around the ring; in `generateIndices` it is the *opposite*. Read twice, edit once.
- **The normals are intentionally "wrong".** They are smooth radial directions, not the diamond's face normals — that is what makes 4 segments look round. "Fixing" them to true face normals is a visual regression, not a bug fix. If you change the cross-section, check the shaded result in the demo, not just the wireframe.
- **Endpoints rely on three.js zero-vector behavior.** The `points[i - 1] || P` trick produces a zero-length vector whose `normalize()` is a no-op in three.js (it guards with `|| 1`). Replacing it with your own normalization that divides by length will produce NaN vertices at every path start and end — and NaN in one vertex poisons the whole mesh's bounding sphere.
- **Degenerate inputs exist in real files.** Slicers emit consecutive duplicate points and zero-length segments; those give zero-length tangents mid-path, which currently degrade gracefully the same way endpoints do. If you add math that divides by a segment length, guard it.
- **Don't bake the coordinate swap into the geometry.** Geometry is built in G-code coordinates (Z up); the scene applies the Z-up → Y-up rotation on the parent group. Axis-swapping inside `ExtrusionGeometry` will look correct in isolation and break clipping, the build volume, and line mode.
- **Remember the vestigial closing ring** when reasoning about buffer contents: `position`/`normal` hold one more ring than `uv`, and the last ring is unindexed. If your change removes or starts using it, update `vertexCount` and the UV loop together.

### How to verify a change

1. **Unit tests:** `npm test` — `src/__tests__/extrusion-geometry.ts` asserts buffer sizes, vertex values and index integrity, and the repo enforces 100% per-file coverage by default, so new branches need new cases.
2. **Look at it.** Run the demo app, load a preset (the benchy for general shape, the arcs preset for curved paths, the vase preset for continuous Z moves), switch to tube rendering, and orbit close to corners, path starts, and the first layer. Toggle line mode and confirm both modes sit at the same heights.
3. **Measure, don't guess.** The dev GUI (`devMode: true`) shows `renderer.info` (triangles, draw calls, geometries) and last-render time; for generation-time changes, compare wall-clock time on a large real-world file before and after, not on a toy fixture — allocation effects only show up at scale.
4. **Exercise layer clipping.** Set a start/end layer range and confirm tubes are cut exactly at layer boundaries — this is the first thing the Z convention breaks.

## Where to look

| What | Where |
|---|---|
| The geometry class | `src/extrusion-geometry.ts` |
| The only production caller (`radialSegments = 4`) | `src/path.ts` → `Path.geometry()` |
| Batching into `BatchedMesh` per tool color | `src/objects-manager.ts` → `renderPathsAsTubes()` |
| The lighting shader these normals feed | `src/helpers/colorMaterial.ts` |
| Tests (100% per-file coverage is the repo default) | `src/__tests__/extrusion-geometry.ts` |

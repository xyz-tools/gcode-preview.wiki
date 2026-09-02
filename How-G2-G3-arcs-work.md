# How G2/G3 arcs work

`G2` (clockwise) and `G3` (counter-clockwise) tell a printer to move along a circular arc instead of a straight line. Firmwares execute them natively, and tools like ArcWelder deliberately rewrite runs of tiny `G1` moves back into arcs to shrink files. gcode-preview has to draw them — but everything downstream of the interpreter ([tube geometry](How-tube-geometry-works), [line packing](Batching-and-draw-calls)) only understands straight segments. So arcs are **tessellated**: converted into a polyline that stays visually faithful to the true curve.

All the math lives in one class, `ArcTessellator` (`src/arc-tessellator.ts`). The G2/G3 command handler (`src/interpreter/commands/arc-move.ts`) is just routing: it resolves the start position, decides travel vs extrusion, and forwards each tessellated point into the current path via an emit callback — a callback rather than a returned array, so arc-heavy files don't allocate a throwaway point object per segment.

## What an arc command actually says

```gcode
G2 X50 Y20 I10 J0        ; clockwise arc to (50, 20), center 10 mm right of the start
G3 X50 Y20 R25           ; counter-clockwise arc to (50, 20) on a 25 mm radius
G2 X50 Y20 Z5 I10 J0     ; helical: same arc, climbing to Z5 along the way
```

Two ways to describe the circle:

- **I/J mode** gives the center directly, as an offset from the start point.
- **R mode** gives only the radius — the center has to be recovered geometrically, and that is where the first interesting math lives.

## R mode: recovering the center

Both endpoints must sit on the circle, so the center lies on the **perpendicular bisector of the chord** between them. Pythagoras on the half-chord gives its distance from the midpoint:

![Chord between start and end points, its perpendicular bisector, and the two candidate centers at distance h above and below the midpoint, with r = max(r, d/2), h squared = r squared minus d squared over 4, and center = midpoint plus or minus h times the chord perpendicular](images/arc-r-mode.svg)

In code (following RepRapFirmware's `DoArcMove`):

```ts
const minR = Math.sqrt((deltaX / 2) ** 2 + (deltaY / 2) ** 2);
r = Math.max(r, minR);                       // any smaller radius can't bridge the chord
const hSquared = r * r - dSquared / 4;
let hDivD = Math.sqrt(hSquared / dSquared);  // h, normalized by the chord length
if (!cw) hDivD = -hDivD;                     // G3 puts the center on the other side
i = deltaX / 2 + deltaY * hDivD;             // …and from here on it's I/J mode
j = deltaY / 2 - deltaX * hDivD;
```

Two edge cases are handled explicitly:

- **The `minR` clamp.** A slicer can emit a radius slightly too small for its own chord (rounding); clamping to the half-chord distance keeps `hSquared` non-negative, so no NaN can appear downstream.
- **R mode cannot describe a full circle.** If start equals end, the chord has zero length, the center is anywhere, and the division by `dSquared` explodes. The arc is flagged degenerate and only the endpoint is emitted. (In I/J mode, start == end is *valid* and means a full 2π circle.)

## Sweep: how far around the circle

With a center in hand, the sweep is plain `atan2` bookkeeping: the start angle is `atan2(-j, -i)` (pointing from the center back at the start), the end angle is `atan2` toward the endpoint, and the difference — flipped for clockwise arcs — is wrapped by adding 2π when negative. A whole circle (I/J mode, start == end) is special-cased to exactly 2π.

## How many segments? The chord-tolerance rule

This is the heart of the tessellator. Drawing an arc as chords always cuts corners — literally. The question is how big a corner you can cut before someone sees it, and the answer is the **sagitta**: for an angular step `t` on a circle of radius `r`, the worst-case gap between chord and arc is `h = r · (1 − cos(t/2))`.

![Left: a true arc with its emitted polyline of chords hugging it. Right: zoom on a single chord showing the sagitta gap, with the formulas h = r(1 − cos(t/2)), t = 2·acos(1 − tol/r), and the 22.5-degree cap](images/arc-chord-tolerance.svg)

The tessellator inverts that formula: given a tolerance (default **0.05 mm**), the coarsest step that still respects it is

```
t = 2 · acos(1 − tolerance / r)
```

capped at 22.5° per segment so a full circle never gets fewer than 16 segments (below that cap, tiny circles would render as squares even though every chord technically met the tolerance). The tolerance is defined in millimeters, so inch-mode arcs convert the radius before applying it, and the tolerance is configurable through the interpreter: `new GCodePreview({ ... })` builds a default `Interpreter`, but `InterpreterOptions.arcChordTolerance` swaps in a tessellator with your own value.

The property that makes this scheme good: for small steps, `t ≈ 2·√(2 · tol / r)`, so the segment count grows with the **square root** of the radius rather than linearly. A previous implementation cut arcs into fixed ~0.5 mm chords, which made the point count proportional to arc *length* — a big smooth curve got thousands of points it didn't visually need, while its chords were far more accurate than anyone could see. Chord tolerance spends points exactly where curvature demands them: tight arcs get dense sampling, sweeping ones stay light, and every arc looks equally smooth.

## Helical arcs: Z along the way

An arc that also changes Z (spiral ramps, vase-mode-ish moves) is handled by linear interpolation: the Z distance is split evenly across the segments and accumulated per point. Two hard-won corrections live in this small piece of code, preserved as comments:

- `zDist = (z ?? start.z) - start.z` — the subtraction was once reversed, so a helical arc climbing Z1 → Z3 walked its intermediate points *down* and snapped to Z3 only at the endpoint, leaving a visible spike.
- `??`, not `||` — `Z0` is a legitimate target, and `|| start.z` treated it as "no Z given", turning a descent to Z0 into a flat arc. This is only safe because the parser drops non-finite parameters at the boundary; `||` was accidentally rejecting `NaN`, which `??` does not.

The same `??` rule guards the endpoint: an arc ending exactly on `X0`, `Y0` or `Z0` used to silently keep the previous coordinate.

## Defensive guards

Real-world G-code is hostile, and the tessellator's guards each trace back to an actual failure:

- **Degenerate arcs emit only the endpoint.** R-mode full circles (division by zero) and absurd offsets near `Number.MAX_VALUE` (radius overflow to Infinity) both used to run the segment loop unbounded until the vertex array hit its length limit and threw — aborting the whole job for one bad line. Now `Number.isFinite(totalSegments)` gates the loop, and the exact endpoint is always emitted regardless, so the toolpath stays connected.
- **A retracting arc is a travel move.** The handler applies the same `e > 0` rule as linear moves; the older, looser check classified an arc with negative E (a retraction) as extrusion, rendering phantom filament and stretching the bounding box.
- **Un-homed axes are resolved to 0** before tessellating, same as every other move, so files that never home still render.

## Advice for contributors

- The chord tolerance is defined **in millimeters** — anything you add that feeds lengths into the step formula must convert inch-mode values first (the radius conversion in `tessellate` is the pattern to follow).
- The tessellator is a pure function of `(start, move, units)` — keep it that way. Path bookkeeping, state updates and bounding-box growth belong in the `arc-move` handler; that split is what makes the math testable in isolation (`src/__tests__/arc-tessellator.ts`).
- To see arcs in the flesh, load the demo's **arcs** preset (`demo/gcodes/screw.gcode`) — it's dense with helical G2/G3 moves. For visual regressions, orbit close and look for flat facets (tolerance too coarse) or spikes at arc endpoints (Z interpolation bugs).
- Emitted point counts are performance: every extra point becomes a ring of tube vertices or a line segment downstream. If you tune the tolerance or the cap, watch `renderer.info` triangles on an arc-heavy file, not just the visual.

## Where to look

| What | Where |
|---|---|
| All the arc math | `src/arc-tessellator.ts` |
| The G2/G3 command handler | `src/interpreter/commands/arc-move.ts` |
| The `arcChordTolerance` option | `src/interpreter.ts` → `InterpreterOptions` |
| Tests | `src/__tests__/arc-tessellator.ts`, `src/__tests__/interpreter/` |
| Arc-heavy demo file | `demo/gcodes/screw.gcode` (the *arcs* preset) |

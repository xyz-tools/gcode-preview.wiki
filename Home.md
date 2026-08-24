# Welcome 👋

This wiki collects deep dives into the internals of gcode-preview: the math, the algorithms, and the performance work behind rendering G-code in the browser.

New to the codebase? Start with the architecture overview, then follow your curiosity.

## [Architecture overview: from text file to pixels](Architecture-overview)

The full pipeline at a glance. What happens between `processGCode()` and pixels on the canvas, which file owns what, and how the pieces talk to each other.

## [How tube geometry works](How-tube-geometry-works)

How extrusion paths become bead-shaped 3D meshes. Cross-sections, miter joins, coordinate frames, buffer layouts, and advice for contributors touching that math.

## [Batching and draw calls](Batching-and-draw-calls)

Why the renderer stays fast. One merged mesh per tool color, the vertex-packing trick with its measured receipts, and how batching plays with progressive rendering.

---

Looking for usage docs instead? See the [README](https://github.com/xyz-tools/gcode-preview#readme) and the [API reference](https://gcode-preview.web.app/docs).

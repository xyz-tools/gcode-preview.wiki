gcode-preview 3.0 restructures the library around a small, pinned public API. This page walks through every change you may hit coming from 2.x, with before/after snippets for the common patterns.

> **Status:** 3.0 is currently in prerelease (`3.0.0-alpha.5`). Details may still shift before the final release; this page tracks the latest alpha.

## All breaking changes at a glance

Each item links to the section that shows how to migrate.

- The UMD bundle/browser global and deep package imports are removed → [Migrating from UMD to ESM](#migrating-from-umd-to-esm)
- `init()` factory and the `WebGLPreview` export are removed → [Creating a preview](#creating-a-preview)
- `canvas` is required; the `targetId` option is removed → [Creating a preview](#creating-a-preview)
- `processGCode()` is now async and renders progressively → [Loading G-code is now async](#loading-g-code-is-now-async)
- State accumulates across loads; call `clear()` before a new file → [Loading G-code is now async](#loading-g-code-is-now-async)
- All render settings and three.js objects moved to `preview.sceneManager` → [Render settings moved to sceneManager](#render-settings-moved-to-scenemanager)
- Options `toolColors` and `nonTravelMoves` are removed; `allowDragNDrop` is now `droppable` → [Removed and renamed options](#removed-and-renamed-options)
- The debug GUI, the stats panel and `devMode` are removed → [The debug GUI is gone](#the-debug-gui-is-gone)
- `parseGCode()` returns `{ metadata, commands }`; layers moved to `job.layers` with a new shape → [Reading layers, state, and parse results](#reading-layers-state-and-parse-results)
- `state.x/y/z` can be `undefined` before homing; `t` is now `tool`; `setInches()` is replaced by `state.units` → [Reading layers, state, and parse results](#reading-layers-state-and-parse-results)
- `parser.lines` is empty unless you pass `keepLines: true` → [Reading layers, state, and parse results](#reading-layers-state-and-parse-results)
- The build volume is a live object, and invalid dimensions clamp instead of throwing → [Build volume](#build-volume)
- Canvas screenshots need a fresh render: `preserveDrawingBuffer` is now `false` → [Rendering behavior to be aware of](#rendering-behavior-to-be-aware-of)
- Alpha only: `saveCamera()`, `loadCamera()` and `clearCamera()` are removed, and the camera is no longer persisted → [Camera persistence is up to the app](#camera-persistence-is-up-to-the-app)
- The model is no longer re-centered on the build volume → [Rendering behavior to be aware of](#rendering-behavior-to-be-aware-of)
- three.js r166 through r185 is required (was r159) → [Environment requirements](#environment-requirements)
- TypeScript `moduleResolution: "node"` (`node10`) is no longer supported → [Environment requirements](#environment-requirements)
- Low-level geometry methods like `renderLayer` and `addLineSegment` are no longer public → [Removed methods](#removed-methods-if-you-were-reaching-deep)

## The big picture

Three changes drive almost every migration step.

First, the old `WebGLPreview` class was split in two. `GCodePreview` orchestrates parsing, streaming, and the job; `SceneManager` owns everything visual. Constructor options are spelled the same as before, but changing a render setting *after* construction now goes through `preview.sceneManager`.

Second, rendering is progressive and asynchronous by default. `processGCode()` returns a promise and reveals the model layer by layer, and `processGCodeStream()` can draw a file live while it downloads.

Third, the public surface is now pinned by tests to exactly five exports: `GCodePreview`, `SceneManager`, `Parser`, `Job`, and `GCodeCommand`. Internal helpers that leaked out of 2.x (like `renderLayer` or `addLineSegment`) are gone from the surface.

## Creating a preview

The `init()` factory and the `WebGLPreview` export are gone. Use a named import and the constructor:

```js
// 2.x
import * as GCodePreview from 'gcode-preview';
const preview = GCodePreview.init({
  canvas: document.querySelector('canvas'),
  extrusionColor: 'hotpink'
});

// 3.0
import { GCodePreview } from 'gcode-preview';
const preview = new GCodePreview({
  canvas: document.querySelector('canvas'),
  extrusionColor: 'hotpink'
});
```

`canvas` is now required. The deprecated `targetId` option was removed.

## Loading G-code is now async

`processGCode()` returns a `Promise<void>` that resolves when the progressive render animation completes. State also accumulates across calls now, so call `clear()` before loading a new file:

```js
// 2.x
preview.processGCode(gcode);

// 3.0
preview.clear();
await preview.processGCode(gcode);
```

To render a file live as it downloads, stream it instead:

```js
const stream = (await fetch(url)).body.pipeThrough(new TextDecoderStream());
await preview.processGCodeStream(stream);
```

Two optional callbacks fire during streaming: `preview.onJobUpdated = (job) => ...` as commands fold in, and `preview.onStreamEnd = () => ...` when the stream finishes. The `liveRenderInterval` option (default 250 ms) throttles how often the live view redraws.

## Render settings moved to `sceneManager`

Everything visual that used to live directly on the preview object (colors, `renderTubes`, `lineWidth`, `buildVolume`, `scene`, `camera`, `controls`, `render()`, `resize()`, and friends) is now on `preview.sceneManager`:

```js
// 2.x
preview.extrusionColor = ['#ff0000', '#00ff00'];
preview.renderTubes = true;
preview.topLayerColor = '#40BFBF';
preview.render();

// 3.0
preview.sceneManager.extrusionColor = ['#ff0000', '#00ff00'];
preview.sceneManager.renderTubes = true;
preview.sceneManager.topLayerColor = '#40BFBF';
preview.sceneManager.render();
```

`processGCode()`, `clear()`, `dispose()`, `parser`, and `job` stay on the preview itself.

## Removed and renamed options

| 2.x | 3.0 |
|---|---|
| `targetId` | Removed. Pass `canvas`. |
| `allowDragNDrop` | Renamed to `droppable`. |
| `debug` | Removed, along with the debug GUI it enabled. See below. |
| `toolColors` | Removed. Pass an array to `extrusionColor`; the index is the tool number. |
| `nonTravelMoves` | Removed. The interpreter now classifies moves itself. |
| `buildVolume: {x, y, z}` | Same shape, plus an optional `smallGrid` flag. |

## The debug GUI is gone

The `lil-gui` debug panel and the three.js FPS/stats panel are removed, together with the `devMode` option that gated them and the `DevModeOptions` type ([PR #528](https://github.com/xyz-tools/gcode-preview/pull/528)). 2.x called the option `debug`; there is no 3.0 equivalent.

They were debug aids for developing this library rather than something it offers consumers, and keeping them meant the library mutated the host document and bundled `lil-gui` for everyone, enabled or not.

Two practical consequences:

- **`lil-gui` is no longer a dependency of any kind.** Remove any script tag or import-map entry you added for it on this library's behalf.
- **Nothing is appended to the document any more.** 3.0 touches only the canvas you pass it.

If you want an FPS counter, `SceneManager.onFrameRendered` fires after every rendered frame and can drive your own:

```js
import Stats from 'three/examples/jsm/libs/stats.module.js';

const stats = new Stats();
document.body.appendChild(stats.dom);
preview.sceneManager.onFrameRendered = () => stats.update();
```

## Reading layers, state, and parse results

Parsed data moved from the parser and preview onto the `Job`:

```js
// 2.x
preview.parser.layers.length;
preview.layers;

// 3.0
preview.countLayers;        // shortcut
preview.job.layers;         // full data: { z, height, paths }
```

`parseGCode()` now returns `{ metadata, commands }` instead of `{ layers, metadata }`. Layer objects changed shape too: `{ layer, commands, lineNumber, height }` became `{ z, height, paths }`.

Printer state is on `preview.job.state`, and position is modeled honestly now: `x`, `y`, and `z` are `undefined` until the printer is homed or positioned, with a new `isHomed` flag to check. The `t` field was renamed to `tool`, and a `units` field (`'mm'` or `'in'`) replaces the old `setInches()` method.

Raw source lines are no longer kept by default. Pass `keepLines: true` if you read `parser.lines`; `parser.lineCount` still counts either way. Thumbnails are unchanged: `preview.parser.metadata.thumbnails['220x124']` works as before.

## Build volume

The build volume is now a live object. Assigning to its dimensions redraws it, and assigning a plain object (or `undefined`) to the property swaps or removes it:

```js
preview.sceneManager.buildVolume.x = 220;       // redraws automatically
preview.sceneManager.buildVolume = undefined;   // hide it
```

Invalid dimensions no longer throw. Negative values clamp to zero, and a volume with a zero footprint simply isn't drawn.

## Rendering behavior to be aware of

A few differences will show up on screen or in integrations even when your code compiles fine.

**Screenshots.** The WebGL context is created with `preserveDrawingBuffer: false` (it was `true` in 2.x). If you capture the canvas with `toDataURL()`, render a frame first in the same tick.

**Gradient and highlight colors.** The bottom-to-top brightness gradient is back (it briefly disappeared in early alphas), implemented as a grayscale vertex-color multiplier. It applies to line rendering by default and stays off for tubes and single-layer mode, matching 2.x. `topLayerColor` and `lastSegmentColor` work again as overlay draws; set them to `undefined` to turn them off.

**Model placement.** 2.x re-centered the geometry on the build volume. 3.0 keeps the model at its real G-code coordinates and aims the orbit controls at the volume center instead, so the exact framing differs from 2.x.

**Parser correctness.** Retracting arc moves are now classified as travel, non-moving `G0`/`G1` commands are skipped, arc Z interpolation was fixed, and non-finite coordinates are rejected at the parser boundary. Non-planar files no longer throw: the job sets `isPlanar` to `false`, disables layer indexing, and logs a warning.

## Camera persistence is up to the app

> **3.0 alpha change:** Implemented in [PR #547](https://github.com/xyz-tools/gcode-preview/pull/547).

Like 2.x, gcode-preview 3.0 never reads or writes `localStorage`. The camera always starts at `initialCameraPosition`. Earlier 3.0 alphas restored a saved camera on construction and had `sceneManager.saveCamera()`, `loadCamera()` and `clearCamera()`. All of that is removed. The automatic restore made the constructor throw when storage was blocked ([#542](https://github.com/xyz-tools/gcode-preview/issues/542)) or held malformed JSON ([#543](https://github.com/xyz-tools/gcode-preview/issues/543)), and a stale saved camera could override `initialCameraPosition`.

If you're coming from 2.x, nothing changes. If you called these methods on an alpha, persist the camera in your app instead. Wrap storage access in `try/catch`, because even reading `localStorage` throws when site data is blocked, and validate what you read back:

```js
const KEY = 'my-app:camera';

function saveCamera({ camera, controls }) {
  try {
    localStorage.setItem(KEY, JSON.stringify({
      position: camera.position.toArray(),
      target: controls.target.toArray()
    }));
  } catch {}
}

function restoreCamera({ camera, controls }) {
  try {
    const { position, target } = JSON.parse(localStorage.getItem(KEY)) ?? {};
    const ok = (v) => Array.isArray(v) && v.length === 3 && v.every(Number.isFinite);
    if (!ok(position) || !ok(target)) return;
    camera.position.fromArray(position);
    controls.target.fromArray(target);
    controls.update();
  } catch {}
}

restoreCamera(preview.sceneManager);
window.addEventListener('pagehide', () => saveCamera(preview.sceneManager));
```

Read `sceneManager.camera` and `sceneManager.controls` when you save, not once up front. Toggling `orthographic` replaces both objects. Old alpha keys (`cameraPosition`, `cameraRotation`, `cameraZoom`, `cameraTarget`) are ignored now, so you can remove them.

## Environment requirements

three.js support moved from `^0.159.0` to `>=0.166.0 <0.186.0` (r166 through r185). `lil-gui` is no longer used at all, and Node 22 is supported.

> **TypeScript 6 change:** Part of [PR #548](https://github.com/xyz-tools/gcode-preview/pull/548), currently awaiting merge.

TypeScript projects should use `moduleResolution: "bundler"` (frontend apps) or `"node16"`/`"nodenext"` (Node). Legacy `moduleResolution: "node"` (`node10`) still resolves the package root through its `types` field, but it is no longer tested or supported: TypeScript 6 deprecates it and TypeScript 7 removes it. If your `tsconfig.json` still has `"moduleResolution": "node"`, switching to `"bundler"` is usually all a bundled app needs.

## Migrating from UMD to ESM

> **3.0 packaging change:** Implemented in [PR #510](https://github.com/xyz-tools/gcode-preview/pull/510), currently awaiting merge. These steps describe the intended 3.0 package; earlier alpha releases may still include UMD.

3.0 is ESM-only. The UMD file `dist/gcode-preview.js` and its `GCodePreview` browser global are removed. Replace classic script tags and global access with module imports.

### With a bundler

Import from the package root and use the constructor:

```js
import { GCodePreview } from 'gcode-preview';

const preview = new GCodePreview({
  canvas: document.querySelector('canvas')
});
await preview.processGCode('G1 X10 Y10 E1');
```

Deep package imports such as `gcode-preview/dist/gcode-preview.es.js` are no longer exported. Replace them with `gcode-preview`. The only additional public package path introduced by this packaging change is `gcode-preview/package.json`. CommonJS consumers must use asynchronous `import('gcode-preview')` rather than `require('gcode-preview')`.

### In a browser without a bundler (including CodePen)

Remove the old UMD script and three.js global script. Copy the **entire `dist` directory** from the new package to your site, preserving any chunk subdirectories. Serve a supported three.js ES module build with its accompanying files as well. For example, with the package distribution at `/vendor/gcode-preview/dist/` and the three.js build directory at `/vendor/three/build/`:

```html
<canvas id="preview" width="800" height="600"></canvas>

<script type="importmap">
{
  "imports": {
    "three": "/vendor/three/build/three.module.js",
    "gcode-preview": "/vendor/gcode-preview/dist/gcode-preview.es.js"
  }
}
</script>
<script type="module">
  import { GCodePreview } from 'gcode-preview';

  const preview = new GCodePreview({
    canvas: document.querySelector('#preview')
  });
  await preview.processGCode('G1 X10 Y10 E1');
</script>
```

Put the import map before module scripts. Serve the page over HTTP(S). In CodePen, place the import map and module script in the HTML panel and use absolute HTTPS URLs for hosted files; remove the old UMD URLs from external scripts. Pin those URLs to the package and three.js versions you intend to use.

The direct URL to `dist/gcode-preview.es.js` in this import map is intentional: browser URL loading is distinct from the deep *package imports* blocked by `exports`.

`three` remains a runtime dependency and needs a browser import-map entry. `lil-gui` is not used by 3.0 at all, so remove any `lil-gui` script or import-map entry you added for this library.

## Removed methods, if you were reaching deep

These 2.x members are no longer public. Geometry building is internal now, handled by the objects manager:

`renderLayer`, `doRenderExtrusion`, `drawBuildVolume`, `setInches`, `addLineSegment`, `addArcSegment`, `addLine`, `addTubeLine`, `addThickLine`, `maxLayerIndex`, `minLayerIndex`, `currentToolColor`, `inches`.

If you depended on one of these for something the new API can't do, please [open an issue](https://github.com/xyz-tools/gcode-preview/issues). The pinned API is intentionally small, and real use cases are how it grows.

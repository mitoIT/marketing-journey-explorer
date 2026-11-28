# Scene spec: clouds, crags and mountain goats (current: v0.14.1)

Source: the "low-poly snowcapped peaks", "volumetric-looking clouds" and "mountain goats" sections of `assets/journey-template.html`. All procedural, no external assets.

## Clouds
- `cloudTexture(seed, style)` paints a 384 px canvas per cloud sprite and fades its edge with a radial mask (no square edges).
  - `cu` (cumulus): flat-ish base row, middle row, billowing tower, ~46 small "cauliflower" bumps along the silhouette and inner highlight puffs. Each puff is lit from the upper left (warm white) with a cool blue-grey core shadow; a blue underside gradient is overlaid and the bottom is softened.
  - `wisp` (cirrus): long soft bezier streaks, blurred.
- Texture sets: 4 cumulus variants, 2 wisp variants (`CLOUD_TEX`).
- Layers (`CLOUD_KINDS`): `sea` (cloud sea below the route), `mid`, `near` (rush past the camera) and `high` (wispy cirrus at y 62–120, y-flattened to 0.34, slow drift). Puff counts per cluster: 7 / 6 / 5 / 3, scaled by the quality tier's `cloudPuff`.
- Each puff gets a random brightness (0.94–1.0), warm tint on top puffs and cool tint on low puffs.
- Quality tiers cap cloud counts per kind (`clouds: { sea, mid, near, high }`); the lowest tier drops `high`.

## Crags and mountain goats
- Rocky **crags** (`peakList`, `crag: true`) stand close to the route: |x| 38–50, radius 21–29, height 56–78, almost no snow (0.93). They are tagged `'fore'`, so low quality tiers hide them (and their goats).
- **Goats** (`makeGoat`, `placeGoats`, `tickGoats`): low-poly, faces +z. Body, rump, neck, head with swept-back horns, beard, ears, tail, four two-segment legs with hooves. Coat `#e3d9c4`, legs `#a89b84`, fog off on the goat materials so they stay readable in the haze.
- Placement: per crag 2 goats (1 on the middle tier). Each gets a climbing path of 22 samples on the side facing the route at relative height 0.55–0.9, found by **raycasting the actual crag mesh** (so feet follow the roughened surface). Paths with overhangs (normal.y < 0.1) are skipped. Goat scale 2.9–3.3 (half the earlier size, so they read as small distant specks that you notice as you fly by).
- Behaviour: walks up the path at 0.5 body-lengths/s, down at 0.75, rests 2.5–6.5 s at each end (looks around, grazing nods). Diagonal gait (each leg swings ±0.55 rad, knee lifts 0.9 rad on the forward swing). The goat orients to the slope normal blended 35% toward world-up, faces its travel direction, and bobs slightly while walking.
- Goats are children of their crag mesh, so they flatten away with the mountains in the 2D view; `tickGoats` skips hidden crags and the 2D view. `window.__journey.goats` exposes world positions and screen coordinates for debugging.

## Tuning knobs
Goat count per crag (`per`), scale `S`, path heights (`t0`, `t1`), speeds in `tickGoats`, crag spacing/size in the crag loop, `CLOUD_KINDS` (counts, sizes, `flat`, `op`), puff counts and the blob/bump counts in `cloudTexture`.

## Ambient owls
Other snowy owls fly through the scene at random (`makeAmbientOwls`, `spawnAmbient`, `tickAmbientOwls`).
- Same model as the hero via `makeOwl(lite, seed)`: `lite` uses ~40% of the body/head feathers, 3 covert rows, 6 primaries per layer; each owl gets its own `seed` so the barring differs. Scale 0.88–1.21.
- Count by quality tier: 5 / 3 / 0 (the lowest tier has none). Hidden in the 2D view and under reduced motion (they never spawn).
- Each owl idles 3–20 s, then spawns relative to where the camera is looking (so it works when the route is flown in reverse) and flies one pass: **toward** the camera from 160–210 ahead (40%), **away** along the route (30%), or **across** the route high (7–13 above) or low (7–13 below), clear of the boards (30%). Lateral offset 14–28, speed 9–15, lazy S-weave, banking into the weave, flap/glide cycles, feet tucked, head tilted down. Despawns when it is >60 behind, >260 ahead, >48 to the side or older than 40 s.
- `window.__journey.ambient` / `spawnAmbient(i)` expose state and force a spawn for debugging.

## Mobile and performance (iPhone Safari)
**Why the page failed on iPhone and what fixed it**
- `CanvasRenderingContext2D.roundRect` does not exist before iOS 16 and the board/ad posters call it, which threw and stopped the whole scene. A small polyfill (plus `Array.prototype.flatMap`) now runs first.
- The scroll track was sized in `dvh`, unsupported before iOS 15.4 (the page had nothing to scroll). It is now sized in px from `innerHeight`.
- `backdrop-filter` also gets the `-webkit-` prefix (Safari < 18).
- iPhone Safari exposes neither `deviceMemory` nor `connection`, so the old detection treated an iPhone as a mid-range desktop. Detection now recognises iOS (including iPadOS reporting as a Mac) and phone-sized touch screens.

**Quality tier 3 ("phone")** is chosen automatically for iOS / coarse-pointer phones (`isPhone()`: width ≤ 900 or height ≤ 540); iPads and other iOS devices get tier 2. Force a tier with `?quality=high|mid|low|phone` (or 0–3). Tier 3: pixel ratio ≤ 1.25, no antialiasing/tone mapping/fog, 4/4/2 sea/mid/near clouds and no cirrus, low-poly peaks with no crags (so no goats), **no ambient owls**, lite hero owl (240/110 feathers, 5×2-segment feather geometry, 3 covert rows, 6 primaries), poster canvases at 0.75 scale, anisotropy 1, a **30 fps cap**, and the adaptive-quality check tolerates the cap. Every tier now also sets `ambient`, `owlLite`, `boardScale`, `boardWin`, `aniso`, `fpsCap`.

**Measured on an iPhone 14 profile (Chromium emulation, 390×664 @3x), first view, before → after:** draw calls 575 → 284, triangles ~124k → ~25k, textures 32 → 13, geometries 519 → 238, render target 585×996 → 487×830, no goats/ambient owls. With the lazy portrait card only (one board at a time): ~125 calls, ~16k triangles.

**Boards are lazy.** Board descriptors are built up front (cheap). Meshes and canvas textures are created only while the owl is within `boardWin[0]` steps (one new board per frame) and disposed (geometry, materials, textures) beyond `boardWin[1]`, per the three.js guidance that resources are never freed automatically and each uncompressed 1024² texture costs ~4–6 MB.

**Deferred extras.** Ambient owls (+0.7 s) and goats (+1.2 s) are built after the first frame so the scene appears sooner.

**Portrait phones** (aspect < 0.85) have no room for side boards: only the current step's information card is shown, hanging below the ring (10.4 wide, drawn on top of the rail, no billboards). Landscape phones keep the left card / right billboard layout. The layout rebuilds when the device rotates. The first-person view no longer reserves room for the bottom sheet (`viewShiftY()` is 0) and the swipe hint reads "Swipe up to fly to the next step".

**Verifying without a phone:** Playwright with the `iPhone 14` / `iPhone 14 landscape` device descriptors on Chromium, dispatching DOM `TouchEvent`s for swipes (CDP `synthesizeScrollGesture` does not emit them); `window.__journey.gpu` reports draw calls, triangles, textures and geometries. Real-device testing on iOS Safari is still needed (WebKit was not available in the build environment).

**Ideas taken from the three.js manual** (threejs.org/manual, fetched while writing this): fewer meshes/nodes cut draw-call overhead (optimize-lots-of-objects); dispose geometries, materials and textures yourself (how-to-dispose-of-objects, cleanup); do not blindly use `devicePixelRatio` (responsive); avoid rendering more often than needed (rendering-on-demand, hence the 30 fps cap); keep the viewport meta tag correct for mobile (faq).

## Floating perch branches
`makeBranch(seed)` builds a low-poly floating tree branch with an **upright trunk** and a **horizontal limb** the owl rests on. The trunk (3.8 tall, thick cut base, thin broken top with a needle crown) stands 2.1 units to one side of the ring's centre so it fits inside the 3.2-unit ring; the limb (4.2 long, tapering, pale cut end, needle spray) grows out of it at perch height (`PERCH_Y` = -0.92 below the gate centre) and passes under the owl at the centre. Three side twigs with needle sprays (two off the trunk, one rising from the limb) add shape. Gnarled jittered 7-sided cylinders, two barks and two greens, baked into 4 meshes by `mergeGroup`. One perch sits under the **first** gate with the trunk on the left; the **last** gate's perch is mirrored (`scale.x = -1`) with the trunk on the right. Branches bob and sway gently, are hidden in the 2D view and only drawn within 2.6 steps of the start / 3.6 of the end. See `owl-spec.md` for the perched pose.

## Holograms (boards)
`makeHolo(canvas, theme, pw, ph)` builds every board (information card, journey panel, optional ad): a two-sided `MeshBasicMaterial` face with a transparent poster canvas (`holoFrame` draws a 74%-opaque navy panel, grid, type-coloured header, glowing border and bright corner brackets), an additive scanline overlay (`SCAN_TEX`), an additive glow plane, a faint additive light cone widening up from a small emitter (dark-metal disc with a glowing ring) below the panel. The panels are steady: no flicker, glitch or moving scanlines (the scanlines are static at 10% opacity). The current step's holograms glow a bit more. `drawInfoBoard` (activity), `drawJourneyBoard` (route strip, description, next steps) and `drawAdPoster` share the look. Shared textures (`GLOW_TEX`, `SCAN_TEX`) are never disposed with a board.

## Startup resilience (v0.13.1)
Because a load that never finishes cannot be debugged remotely, the page now degrades instead of dying:
- **Boot stages** (`__bootStage`: graph, renderer, mountains, clouds, owl, boards, first frame). If the loading card is still up after 9 s it says so, names the last stage and offers **"Open the light version"** (`?quality=phone&safe=1`).
- **Safe mode** (`?safe=1`): forces tier 3, locks quality, no ambient owls. If startup **throws**, the page retries once automatically in safe mode (http/https/file only); a second failure shows the error card with the stack.
- **Per-feature guards:** boards, goats, ambient owls and the perch branches run through `guard(name, fn)` each frame, which disables that one feature after an error and logs a warning, so the render loop keeps going; cloud and branch construction and `buildBoardLayout()` are wrapped in try/catch.
- **WebGL context loss** (iOS drops the context under memory pressure): after 4 s without a restore the card "The graphics context was lost" appears. The boot card is re-attached to the page if it was already removed, so late errors are always visible.
- Syntax is checked as ES2019 and no runtime API newer than iOS 15 is used at load; `roundRect` and `flatMap` are polyfilled.

## Performance pass (v0.14.0)
Measured with `window.__journey.census` (visible renderables per feature), `.gpu` (draw calls, triangles, textures, geometries, programs), `.perf` (CPU ms of the update half of a frame) and `window.__stages` (startup stages), in Chromium (desktop 1200×750, and the iPhone 14 profile). Draw calls, first view, before → after:

| tier | draw calls | textures | geometries |
|---|---|---|---|
| high (0) | 1224 → 509 | 57 → 22 | 937 → 406 |
| mid (1) | 951 → 398 | 43 → 20 | 789 → 330 |
| low (2) | 543 → 218 | 29 → 20 | 453 → 177 |
| phone (3) | 374 → 113 | 12 → 13 | 327 → 93 |

What changed:
- **`mergeGroup(root, unify?)`** bakes the static meshes of a rigid part into one mesh per material (or a single vertex-coloured mesh). Owls: wing tips (18 primaries → 2), tail (9 → 1), ear tufts, eyes+beak (9 → 3), each foot (9 → 3): about 96 meshes → 34 per owl. Goats: about 27 → 10 each (body, head, each lower leg vertex-coloured; upper legs stay single meshes). Perch branches: 54 → 4. Holograms: 8 → 6.
- **Shared owl assets:** textures, bump map and materials are built once (`owlAssets`) and reused by the hero and all ambient owls.
- **Branches** are only in the frame within 2.6 steps of the start / 3.6 of the end.
- **Gate and rail culling:** in first-person, gates, rail tubes, cones and their labels farther than `gateWin` steps from the owl are hidden (7 / 6 / 5 / 4 by tier); the 2D view always shows everything.
- **Instanced clouds:** every cloud puff is a camera-facing quad in two instanced draws (far layer `renderOrder` -10 for sea and cirrus, near layer +10 for mid and near clouds) from one 3×2 texture atlas, with a billboard vertex shader, exponential fog matching the scene (`1 - exp(-d²·z²)`), tone mapping and colour-space output. Puffs are re-sorted back-to-front every 8 frames. Replaces ~310 `Sprite`s on the high tier. The random sequence is unchanged, so the cloud layout is the same.
- **Async shader compile:** `renderer.compileAsync(scene, camera)` runs before the first frame where the browser supports parallel shader compilation (the slow part on iPhones), and the loading card is removed only after a frame has really been drawn (4 s fallback).
- Triangle counts are unchanged except for the culled gates; the feather geometry is the same.
Not done (candidates): FXAA on tiers without MSAA, merging the remaining per-gate meshes, instancing the ambient owls' feather rows, minifying the app script.

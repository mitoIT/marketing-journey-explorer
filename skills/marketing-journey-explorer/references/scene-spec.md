# Scene spec: clouds, crags and mountain goats (current: v0.10.0)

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

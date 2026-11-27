# Owl spec (current: v0.3.0)

Source: `makeOwl()` and the "wing cycle" block in the animation loop of `assets/journey-template.html`. Procedural: three.js primitives, convex-hull underlays and generated feather meshes. The owl faces **-z**, the flight direction. The chase camera is behind it, so the back, wings and tail are what you see; the face shows during the barrel roll, in the 2D map and when the camera orbits.

## Look (snowy owl, tier 2: procedural semi-realistic)
Everything is generated in code; no external assets, so the template stays a single file (~0.8 MB).
- **Feathers:** real feather meshes (`featherGeo`: curved, tapered, rounded tip, smooth normals), textured with canvas-generated barb/bar textures (`plain`, `chev`, `spot`, `band`, `tail`) and a shared bump map (`bumpScale` 1.2).
- **Body:** smooth cream underlay + ~620 instanced feathers shingled in overlapping rows (tilt 0.38 rad). Brown chevron barring is mostly on the back/flanks (`chev` on ~50% of dorsal feathers); the belly is mostly clean white.
- **Head:** smooth skull + ~300 small feathers, tilted down (`head.rotation.x` = -0.26, easing to -0.66 while hovering so it stays level as the body flares back). Pointy ear tufts: three narrow dark-tipped feathers per side (lengths 0.62/0.50/0.42), leaning outward. Facial-disc feathers radiate away from the beak; none cover the eyes. Crown carries chevron flecks. Yellow emissive eyes with black pupils, lids and glints; small black beak. Head rotation.y is 0 plus a gentle ±0.2 sway.
- **Wings:** three hinged segments (root → mid → tip). Root/mid are cream hull underlays covered with 4 overlapping instanced rows of covert/secondary feathers (`wingRows`); the trailing two rows carry the dark bars. The tip has 9 long primaries in two layers (banded upper, spotted lower), width 0.25.
- **Tail:** 9 fanned feathers with three dark cross-bars, alternately lifted 0.012 for layering.
- **Legs:** smooth feathered ellipsoids with shaggy feather tufts and dark talons.
- **Backlit glow:** feather materials add a warm fresnel rim (`vec3(1,.58,.22) * pow(1-|N·V|, 2.2) * 0.55`) via `onBeforeCompile`, plus a tiny amber emissive, echoing the orange rim light in the reference photo.
- Overall scale 1.1.

## Animation
- `hovS` is an eased 0→1 "standing still" factor (from `idle = 1 - ss(2, 10, speed)`, rate 3.5/s).
- **Hover** (`hovS` = 1): wing amplitude 0.62, 1.7 Hz, dihedral base 0.82 so wings beat between ~0.2 and ~1.4 rad (near vertical to flat); tail fanned wider (x scale 1.4) and dropped (+0.42 rad); claws reaching down and slightly forward (+0.45 rad hip, talons pointing down); body tilted well back (nose up 0.85 rad ≈ 49°) like a landing flare.
- **Cruise** (`hovS` → 0): calm flap, amplitude 0.28 at 1.5 Hz, legs swept back with claws up (-2.1 rad hip), body leaning forward (-0.26 rad).
- **Fast scroll**: `hard` raises amplitude to 0.85 and frequency to 3.4 Hz with wing sweep; it overrides hover tail/dihedral.
- **Reversal barrel roll**: when `facing` flips, a 0.9 s eased 360° roll about the flight axis (`shipBank.rotation.z`), direction follows the new facing, with a wing-beat burst (`hard += 0.7·sin(π·t)`). A 1.15 s cooldown prevents jitter retriggering. Skipped under `prefers-reduced-motion` and on the first frame. The rig's yaw still turns 180° so the camera swings to follow.
- Wings are mirrored with `shoulder.scale.x = ±1`; segments lag in phase (-0.75, -1.5 rad) so the beat ripples outward.

## Tuning knobs
`ROLL_SECS`, hover amplitude/frequency in the `let amp = ...` line, `dih`, tail and feet rotations, feather counts (`coat` count, `wingRows` rows, `NF`), `bumpScale`, rim-glow strength, material emissive values.

## Navigation / pacing (first-person view)
One scroll gesture (wheel notch, trackpad swipe, touch swipe, arrow/Page/Space key) is one command, handled by `command(dir)`:
- Facing the way you scrolled: `flyTo(step ± 1)` tweens the scroll position over `FLIGHT_SECS` (3.2 s, sine ease) so the owl flies slowly to the neighbouring step and stops there. Multi-step jumps (dots, Home/End) scale the duration.
- Facing the other way: the owl only turns around (`heading` flips, yaw turn plus barrel roll, no movement). Scroll again to fly.
- Gestures while flying or rolling are ignored; trackpad inertia counts as one gesture (140 ms pause = new gesture). Ends of the journey ignore further gestures in that direction.
- The 2D map view keeps normal scrolling, and the heading follows the scroll direction there.
- Yaw smoothing rate is 3.2/s (slower turns). Tune pace with `FLIGHT_SECS`, `ROLL_SECS`.

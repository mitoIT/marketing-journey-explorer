# Owl spec (current: v0.12.0)

Source: `makeOwl()` and the "wing cycle" block in the animation loop of `assets/journey-template.html`. Procedural: three.js primitives, convex-hull underlays and generated feather meshes. The model faces **-z**. At rest the owl hovers **facing the camera** (flapping, claws down, tilted back as if about to land), so its eyes and ear tufts are the focus. While flying away from the camera you see its back, wings and tail.

## Look (snowy owl, tier 2: procedural semi-realistic)
Everything is generated in code; no external assets, so the template stays a single file (~0.8 MB).
- **Feathers:** real feather meshes (`featherGeo`: curved, tapered, rounded tip, smooth normals), textured with canvas-generated barb/bar textures (`plain`, `chev`, `spot`, `band`, `tail`) and a shared bump map (`bumpScale` 1.2).
- **Body:** slim (`bodyG.scale.x` 0.86; head 0.92, wing shoulders at ±0.44, hips at ±0.17). Smooth cream underlay + ~620 instanced feathers shingled in overlapping rows (tilt 0.38 rad). Brown chevron barring is mostly on the back/flanks (`chev` on ~50% of dorsal feathers); the belly is mostly clean white.
- **Head:** smooth skull + ~300 small feathers, tilted down (`head.rotation.x` = -0.26, easing to -0.66 while hovering so it stays level as the body flares back). Pointy ear tufts: three narrow dark-tipped feathers per side (lengths 0.62/0.50/0.42), leaning outward. Facial-disc feathers radiate away from the beak; none cover the eyes. Crown carries chevron flecks. Yellow emissive eyes with black pupils, lids and glints; small black beak. Head rotation.y is 0 plus a gentle ±0.2 sway.
- **Wings:** three hinged segments (root → mid → tip). Root/mid are cream hull underlays covered with 4 overlapping instanced rows of covert/secondary feathers (`wingRows`); the trailing two rows carry the dark bars. The tip has 9 long primaries in two layers (banded upper, spotted lower), width 0.25.
- **Tail:** 9 fanned feathers with three dark cross-bars, alternately lifted 0.012 for layering.
- **Legs:** smooth feathered ellipsoids with shaggy feather tufts and dark talons.
- **Backlit glow:** feather materials add a warm fresnel rim (`vec3(1,.58,.22) * pow(1-|N·V|, 2.2) * 0.55`) via `onBeforeCompile`, plus a tiny amber emissive, echoing the orange rim light in the reference photo.
- Overall scale **0.55** (half the earlier size; the hero uses `0.55 * (1 + 0.2·mapBlend) * kEff`, ambient owls `0.55 * 0.8–1.1`).

## Animation
- `hovS` is an eased 0→1 "standing still" factor (from `idle = 1 - ss(2, 10, speed)`, rate 3.5/s).
- **Hover** (`hovS` = 1): wing amplitude 0.62, 1.7 Hz, dihedral base 0.82 so wings beat between ~0.2 and ~1.4 rad (near vertical to flat); tail fanned wider (x scale 1.4) and dropped (+0.42 rad); claws reaching down and slightly forward (+0.45 rad hip, talons pointing down); body tilted well back (nose up 0.85 rad ≈ 49°) like a landing flare.
- **Cruise** (`hovS` → 0): calm flap, amplitude 0.28 at 1.5 Hz, legs swept back with claws up (-2.1 rad hip), body leaning forward (-0.26 rad).
- **Fast scroll**: `hard` raises amplitude to 0.85 and frequency to 3.4 Hz with wing sweep; it overrides hover tail/dihedral.
- **Turn-around pivot** (replaces the old barrel roll): when `facing` flips the owl simply yaws round, banking into the turn (`bankWant` from yaw rate) with a short wing-beat burst (`hard += 0.7·sin(π·t)`, `ROLL_SECS` 0.9 s). The side alternates left, right, left… (`rollDir` flips each turn; a 0.06 rad nudge to `yaw` picks the shortest-path side). No roll; reduced motion snaps the turn.
- Wings are mirrored with `shoulder.scale.x = ±1`; segments lag in phase (-0.75, -1.5 rad) so the beat ripples outward.

## Tuning knobs
`ROLL_SECS`, hover amplitude/frequency in the `let amp = ...` line, `dih`, tail and feet rotations, feather counts (`coat` count, `wingRows` rows, `NF`), `bumpScale`, rim-glow strength, material emissive values.

## Navigation / pacing (first-person view)
State: `camHeading` (±1, the way the camera looks; +1 = forward along the journey by default) and `heading` (the way the owl faces). At rest `heading = -camHeading`, i.e. the owl faces the camera.
One scroll gesture (wheel notch, trackpad swipe, touch swipe, arrow/Page/Space key, dot click) calls `launch(dir, target)`:
- **dir === camHeading** (forward by default): the owl turns away from the camera (a simple pivot, `TURN_DELAY` 450 ms), flies to the neighbouring step and the camera stays put.
- **dir !== camHeading** (backward by default): the owl already faces that way, so it dives straight toward the screen while the camera swings round (`camHeading` flips) to chase it.
- On landing the owl turns back to face the camera (`heading = -camHeading`, another pivot).
- Flights tween the scroll position over `FLIGHT_SECS` (3.2 s, sine ease; multi-step jumps scale the duration). Gestures while flying are ignored; trackpad inertia counts as one gesture (140 ms pause = new gesture). The ends of the journey ignore further gestures in that direction.
- The camera follows the rail tangent along `camHeading` (`camYaw`, eased 2.4–5 /s, slower for big swings). The 2D map view keeps normal scrolling and the owl simply points the way it moves.
- Tune with `FLIGHT_SECS`, `TURN_DELAY`, `ROLL_SECS`; yaw smoothing is 3.2/s.

## Perched pose (start and end of the journey)
At the first and last step, when the owl is not flying (and not in the 2D view), `perch` eases from 0 to 1 (rate 2.6/s) and the owl settles on a floating branch; it eases back to 0 the moment a flight starts, so the wings unfold as it takes off.
- **Wings fold** back along the body: each wing's `shoulder` (Euler order `YXZ`) rolls -1.45 rad about the span and sweeps back -1.45·side rad, and `root.scale` becomes (0.38, 1, 0.6), so the long wing reads as a short folded one. Flap amplitude, dihedral and sweep are multiplied by `1 - perch`.
- **Body** pitches upright (`shipBank.rotation.x` → 1.0); **feet** rotate to -1.0 so the legs hang vertically in world space and grip the branch; the tail hangs; the **head** levels out and slowly looks around (±0.65 rad at 0.35 rad/s). The owl floats up and down with the branch.

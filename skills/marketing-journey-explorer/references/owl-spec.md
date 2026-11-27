# Owl spec (current: v0.1.0)

Source: `makeOwl()` and the "wing cycle" block in the animation loop of `assets/journey-template.html`. Low-poly, flat-shaded, built from three.js primitives and convex hulls. The owl faces **-z**, the flight direction. The chase camera is behind it, so the back, wings and tail are what you see; the face shows during the barrel roll, in the 2D map and when the camera orbits.

## Look (snowy owl)
- Body: icosahedron scaled (0.58, 0.56, 1.0), per-face vertex colours: mostly white `#fbf9f5`, sparse brown barring (`#5a4638`, `#a08a76`) mainly on the back.
- Head: round skull, no ear tufts, flecked crown, yellow emissive eyes (`#f2c21b`) with black pupils and glints, small black beak. Head rotation.y is 0 plus a gentle ±0.2 sway.
- Wings: three hinged segments (root → mid → tip). Root and mid are white hulls with a few brown spots. The tip has 8 long fingered primaries (white/cream alternating) with dark cross-bars at 50% and 74% of their length.
- Tail: 7 fanned feathers with dark bars at 45/70/90%.
- Legs: feathered white, black talons.
- Warm backlit glow: white materials have a small amber emissive (0.14–0.26) to echo the orange rim light of the reference photo.
- Overall scale 1.1.

## Animation
- `hovS` is an eased 0→1 "standing still" factor (from `idle = 1 - ss(2, 10, speed)`, rate 3.5/s).
- **Hover** (`hovS` = 1): wing amplitude 0.62, 1.7 Hz, dihedral base 0.82 so wings beat between ~0.2 and ~1.4 rad (near vertical to flat); tail fanned wider (x scale 1.4) and dropped (+0.42 rad); claws reaching down and slightly forward (+0.45 rad hip, talons pointing down); body tilted well back (nose up 0.85 rad ≈ 49°) like a landing flare.
- **Cruise** (`hovS` → 0): glide, small amplitude 0.10 at 0.75 Hz, legs swept back with claws up (-2.1 rad hip), body leaning forward (-0.26 rad).
- **Fast scroll**: `hard` raises amplitude to 0.85 and frequency to 3.4 Hz with wing sweep; it overrides hover tail/dihedral.
- **Reversal barrel roll**: when `facing` flips, a 0.65 s eased 360° roll about the flight axis (`shipBank.rotation.z`), direction follows the new facing, with a wing-beat burst (`hard += 0.7·sin(π·t)`). A 0.9 s cooldown prevents jitter retriggering. Skipped under `prefers-reduced-motion` and on the first frame. The rig's yaw still turns 180° so the camera swings to follow.
- Wings are mirrored with `shoulder.scale.x = ±1`; segments lag in phase (-0.75, -1.5 rad) so the beat ripples outward.

## Tuning knobs
`ROLL_SECS`, hover amplitude/frequency in the `let amp = ...` line, `dih`, tail and feet rotations, feather count `NF`, material emissive values.

# WORKFLOW data schema

All user content lives in `const WORKFLOW = { ... }` inside `assets/journey-template.html`.

```js
const WORKFLOW = {
  title: "Lead Nurture: Form Fill → MQL Handoff",   // heading + browser title
  kicker: "Marketo-style smart campaign · sample",   // small line above the title
  nodes: [ { id, type, label, description, pos?, countdown? }, ... ],
  edges: [ { from, to, label? }, ... ],
  tour:  [ "id", ... ],                              // optional
  billboards: { mode, count, seed, ads: [ ... ] }     // optional
};
```

## nodes[]
| field | notes |
|---|---|
| `id` | unique string used by edges and tour |
| `type` | `trigger` \| `action` \| `email` \| `wait` \| `decision` \| `outcome` (extend in `TYPES`) |
| `label` | short name shown above the hoop and as the panel title |
| `description` | longer text shown in the side panel for the active step |
| `pos` | optional `[x,y,z]` to place a hoop by hand; omit for auto-layout (depth runs into the screen, branches fan left/right) |
| `countdown` | `wait` nodes only: seconds for the 3-2-1 ring timer when the owl lands (default 3) |

## edges[]
`from`, `to` are node ids. `label` is optional text on the rail (e.g. "Yes"/"No"). For a decision, the **first** edge listed is the **left** lane, the second the right.

## tour[] (optional)
Explicit order the owl visits hoops while scrolling. Keep it flowing forward; after finishing a branch lane the owl banks across to the sibling lane at the same depth. Omit for auto order (shorter branches first, merge gates only after all inputs are shown).

## billboards (optional)
Floating ad signs beside the rail in the first-person view (hidden in the 2D map). Each sign has a front and back face, a soft glow and little hover thrusters.
```js
billboards: {
  mode: "random",   // "random": scatter `count` ads along the hops (plus any ads pinned to a step) | "data": only ads that have a `step`
  count: 4,         // random mode: number of signs (capped at N-1 hops)
  seed: 11,         // random mode: stable layout; change for a different one
  enabled: true,    // false turns billboards off
  ads: []           // empty = built-in sample ads (SAMPLE_ADS in the template)
}
```
**ads[]** (this is where customer data gets mapped):
| field | notes |
|---|---|
| `step` | node id: pin the sign beside that gate (slightly ahead of it). Omit to let it fill a random slot |
| `side` | `"left"` \| `"right"` (with `step`); auto if omitted, and flipped automatically if that side is blocked |
| `brand` | small brand name, top right of the poster |
| `headline`, `body` | poster text (wrapped to 3 and 2 lines) |
| `cta` | button label, bottom left |
| `audience` | small "For: …" line, bottom right (e.g. a segment name) |
| `theme` | hex colour for the poster gradient, frame and glow |
| `image` | optional image URL drawn on the right of the poster (needs CORS or a data: URL) |

Placement is automatic: signs keep ≥ 8 units from every rail and gate and ≥ 15 from each other, trying lateral offsets of 14, 17, 21, 26 on both sides. Layout is deterministic for a given `seed` and journey.

Mapping customer data later: build one `ads[]` entry per (segment/offer, step) pair, set `mode: "data"` to show only those, or keep `"random"` to also scatter filler signs.

## TYPES
```js
const TYPES = { trigger: { name: "Trigger", color: "#22c55e", shape: "hexagon" }, ... };
```
Shapes: `hexagon`, `box`, `envelope`, `clock`, `diamond`, `gem`.

## TUNE
`gateGap` (distance between gates), `laneGap` (branch separation), `gateRadius`, `chaseDist`, `chaseHeight`, `scrollPerStep` (viewport heights per step), `mapHalfH` (2D zoom).

## Views
First-person chase-cam flight, and a 2D side view (button or `V`): journey left→right, Yes/No lanes stacked, drag to pan, +/− or Fit to zoom. Both share the same data and selected step.

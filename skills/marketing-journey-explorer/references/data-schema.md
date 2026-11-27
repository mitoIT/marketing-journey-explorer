# WORKFLOW data schema

All user content lives in `const WORKFLOW = { ... }` inside `assets/journey-template.html`.

```js
const WORKFLOW = {
  title: "Lead Nurture: Form Fill → MQL Handoff",   // heading + browser title
  kicker: "Marketo-style smart campaign · sample",   // small line above the title
  nodes: [ { id, type, label, description, pos?, countdown? }, ... ],
  edges: [ { from, to, label? }, ... ],
  tour:  [ "id", ... ]                               // optional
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

## TYPES
```js
const TYPES = { trigger: { name: "Trigger", color: "#22c55e", shape: "hexagon" }, ... };
```
Shapes: `hexagon`, `box`, `envelope`, `clock`, `diamond`, `gem`.

## TUNE
`gateGap` (distance between gates), `laneGap` (branch separation), `gateRadius`, `chaseDist`, `chaseHeight`, `scrollPerStep` (viewport heights per step), `mapHalfH` (2D zoom).

## Views
First-person chase-cam flight, and a 2D side view (button or `V`): journey left→right, Yes/No lanes stacked, drag to pan, +/− or Fit to zoom. Both share the same data and selected step.

# WORKFLOW data schema

All user content lives in `const WORKFLOW = { ... }` inside `assets/journey-template.html`.

```js
const WORKFLOW = {
  title: "Lead Nurture: Form Fill → MQL Handoff",   // heading + browser title
  kicker: "Marketo-style smart campaign · sample",   // small line above the title
  nodes: [ { id, type, label, description, pos?, countdown? }, ... ],
  edges: [ { from, to, label? }, ... ],
  tour:  [ "id", ... ],                              // optional
  activity: { <nodeId>: { status, tone, fields, events, payload } },   // optional: per-step data for the information boards
  billboards: { enabled, info, mode, count, seed, ads: [ ... ] }      // optional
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

## activity (optional): information boards
One floating information board per step, beside the hoop (first-person view only, hidden in the 2D map). It is keyed by **node id**, so customer data maps straight onto steps. Every field is optional; steps without an entry get no board.
```js
activity: {
  welcome: {
    status: "Clicked", tone: "good",                                    // header chip; tone = good | warn | bad | info
    fields: [["Subject", "Welcome to Northwind: your guide is inside"], ["Template", "Welcome v3"]],   // [label, value] rows
    events: [                                                           // timestamped rows; `at` = ISO date-time (shown like "Mar 2, 9:41 AM")
      { label: "Sent", at: "2026-03-02T09:15:00" },
      { label: "Opened", at: "2026-03-02T09:41:12" },
      { label: "Clicked", at: "2026-03-02T09:43:30", detail: "northwind.io/pricing" }
    ]
  },
  form: {
    status: "Submitted", tone: "good",
    events: [{ label: "Submitted", at: "2026-03-02T09:14:07" }],
    payload: { first_name: "Ava", email: "ava.chen@northwind.io", company: "Northwind" }   // key/value block in monospace
  }
}
```
Rendering rules: header shows the step number, label, node type and the status chip. Body order is `fields`, then `events`, then `payload`. About 7 rows fit; the rest end in "+N more". Long values wrap to 2 lines (fields) or are cut with "…" (payload). Suggested content per step type:
- **Email:** Subject, Template; events Sent / Opened / Clicked (+ `detail` = clicked link); status "Opened" / "Clicked" / "Bounced" (`bad`).
- **Form fill / trigger:** Form name; event Submitted; `payload` = the submission fields.
- **Wait:** Wait length; events Started / Ended. **Decision:** Rule and Result. **Action:** the field changed, record id, owner.

Behaviour: boards for the other steps float to the **right** of the route, smaller and slightly further out. The board (pop-up card) for the step the owl is at flies up and over the hoop to float on the **left** of the ring, grows and glows so it is readable, then returns to the right when the owl moves on. Boards keep clear of rails, gates, crags and each other (an idle board falls back to the left if the right is blocked).

## billboards (optional)
```js
billboards: {
  enabled: true,    // false = no billboards at all
  info: true,       // false = hide the information boards (activity data stays)
  mode: "data",     // ad billboards: "data" = only ads that name a `step` | "random" = also scatter `count` ads along the hops
  count: 4, seed: 11,   // random mode
  ads: []           // optional ad billboards; empty = built-in sample ads (only used in "random" mode)
}
```
**ads[]** (optional ad billboards, separate from the information boards): `step` (node id to pin beside), `side`, `brand`, `headline`, `body`, `cta`, `audience`, `theme` (hex), `image` (URL; needs CORS or a data: URL). They use the larger 9-unit ad sign and keep ≥ 8 from rails/gates and ≥ 15 from other signs.

## TYPES
```js
const TYPES = { trigger: { name: "Trigger", color: "#22c55e", shape: "hexagon" }, ... };
```
Shapes: `hexagon`, `box`, `envelope`, `clock`, `diamond`, `gem`.

## TUNE
`gateGap` (distance between gates), `laneGap` (branch separation), `gateRadius`, `chaseDist`, `chaseHeight`, `scrollPerStep` (viewport heights per step), `mapHalfH` (2D zoom).

## Views
First-person chase-cam flight, and a 2D side view (button or `V`): journey left→right, Yes/No lanes stacked, drag to pan, +/− or Fit to zoom. Both share the same data and selected step.

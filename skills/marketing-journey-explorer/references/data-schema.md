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
  billboards: { enabled, info, mode, seed, ads: [ ... ] }             // optional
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

## activity (optional): the information hologram on the left of every ring
Every ring has a fixed **information hologram** (card) to its left (first-person view only; the 2D map keeps its own step panel). The lower-third step card is hidden in first-person view. `activity` is keyed by **node id**, so customer data maps straight onto steps. Every field is optional; a step without an entry shows its `description` on the card instead.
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
Rendering rules: header shows the step number, label, node type and the status chip. Body order is `text` (description fallback), `fields`, `events`, then `payload`. About 7 rows fit; the rest end in "+N more". Long values wrap to 2 lines (fields) or are cut with "…" (payload). Suggested content per step type:
- **Email:** Subject, Template; events Sent / Opened / Clicked (+ `detail` = clicked link); status "Opened" / "Clicked" / "Bounced" (`bad`).
- **Form fill / trigger:** Form name; event Submitted; `payload` = the submission fields.
- **Wait:** Wait length; events Started / Ended. **Decision:** Rule and Result. **Action:** the field changed, record id, owner.

Layout: cards and billboards are **static**. Each ring has its information card at lateral 8.8 to the left and a billboard at 8.8 to the right (4 units ahead of the gate, 1.8 up, angled slightly inward). **Split decisions:** steps whose ring has a sibling at the same depth (two rings side by side, e.g. the two branches after a decision) get **no billboard**, only their information card. Boards keep clear of rails, gates, crags and each other, so if a side is blocked (e.g. by a neighbouring branch lane) the board moves further out or to the other side. The card for the step the owl is at brightens slightly. Boards are hidden in the 2D map.

## billboards (optional): the journey hologram on the right of every ring
All boards are **holograms**: a translucent projected panel with a glowing edge and corner brackets, a faint grid, scanlines that crawl up the panel, a slight flicker (with an occasional brief glitch), a soft glow, and a small emitter with a light cone underneath. They are readable from both sides.

The hologram to the **right** of each ring shows **journey information for that step**, built automatically from the graph (no extra data needed):
- header: step label, node type and "STEP n OF N", plus the activity `status` chip if there is one
- a route strip with one dot per stop in flight order (flown = filled, here = large and glowing, ahead = hollow, coloured by node type)
- the step's `description`
- NEXT: the outgoing edges with their labels (e.g. "Yes → Content Email 2", "No → Resend: New Subject"), or "END OF JOURNEY"

```js
billboards: {
  enabled: true,    // false = no holograms at all
  info: true,       // false = hide the information holograms on the left (activity data stays)
  mode: "journey",  // right-hand hologram: "journey" = journey info (an ad where one is pinned) | "random" = random sample ads instead | "data" = only pinned ads, nothing elsewhere
  seed: 11,         // random mode: change for a different assignment
  ads: []           // optional ads. { step: "welcome", ... } pins an ad (same hologram style) to that ring's right side; un-pinned ads / the built-in samples feed "random" mode
}
```
**ads[]** entries: `step` (node id), `brand`, `headline`, `body`, `cta`, `audience`, `theme` (hex), `image` (URL; needs CORS or a data: URL). Split-decision steps (two rings side by side) get no right-hand hologram. In portrait on phones only the current step's information hologram is shown, below the ring.

## TYPES
```js
const TYPES = { trigger: { name: "Trigger", color: "#22c55e", shape: "hexagon" }, ... };
```
Shapes: `hexagon`, `box`, `envelope`, `clock`, `diamond`, `gem`.

## TUNE
`gateGap` (distance between gates), `laneGap` (branch separation), `gateRadius`, `chaseDist`, `chaseHeight`, `scrollPerStep` (viewport heights per step), `mapHalfH` (2D zoom).

## Views
First-person chase-cam flight, and a 2D side view (button or `V`): journey left→right, Yes/No lanes stacked, drag to pan, +/− or Fit to zoom. Both share the same data and selected step.

---
name: marketing-journey-explorer
description: Turn a marketing automation, customer journey, lead-nurture flow or any step-by-step workflow into a single interactive HTML page where a snowy owl flies through each step as a glowing wind hoop (the owl hovers facing you; scroll forward and it turns and flies to the next step, scroll backward and it dives toward the screen while the camera swings to chase). Use when the user wants to visualize, present or explore a journey, campaign flow, funnel or automation as an interactive 3D page.
---

# Marketing Journey Explorer

Produces one self-contained HTML file (three.js is inlined, works offline). Each workflow step is a hoop on a rail across an alpine sky; decisions split the rail into left/right lanes. The owl hovers facing the camera. Each scroll gesture flies it to the neighbouring step: forward = it turns away and flies on (camera stays); backward = it dives toward the screen and the camera swings round to chase it. When the owl is still it hovers and flaps. Billowy clouds, climbing mountain goats and other owls flying by decorate the scene, and the owl starts and ends the journey perched on a floating tree branch. Every ring has a fixed information card on its left showing that step's activity (e.g. an email's subject and sent/opened/clicked times, or a form's submission time and payload, or the step description when there is no data) and a journey hologram on its right (where the step sits in the journey, its description and what comes next; ads can be pinned to steps instead). All boards are holograms. The lower-third step card is hidden in first-person view. A "2D side view" shows the same journey as a flowchart.

## Approach: template + data
`assets/journey-template.html` is a finished app. **Never regenerate or hand-edit the engine** (the inlined three.js bundle and the code below the `2) ENGINE` marker). Only replace the `WORKFLOW` object (and optionally `TYPES` / `TUNE`) in the section marked `1) WORKFLOW CONFIG`.

## Steps
1. **Gather the journey** from the user (or their pasted export/description): the ordered steps, which are decisions and what each branch does, where branches merge, and the outcomes. Ask only about what is genuinely ambiguous.
2. **Map it to the schema** in `references/data-schema.md`: nodes (`id`, `type`, `label`, `description`), edges (with Yes/No labels on decisions), an optional `tour` flight order, and optional `activity` and `billboards`. Keep labels short (they sit above the hoop); put detail in `description`. Put step-level data in `activity[nodeId]` (see the schema: `status`/`tone`, `fields`, `events` with ISO timestamps, `payload`): for an email step the subject and Sent/Opened/Clicked times, for a form step the submitted time and submission payload, for decisions the rule and result. If the user has no real data, keep or adapt the sample `activity`, or remove it for no boards. The right-hand journey hologram is generated from the graph automatically; optionally pin ads to steps with `billboards.ads[].step`, or set `mode` to `"random"` for random sample ads.
3. **Copy the template** from this skill's `assets/journey-template.html` to the user's working directory (name it after the journey, e.g. `onboarding-journey.html`).
4. **Replace the data** with a script rather than retyping the file. Locate `const WORKFLOW = {` and replace through its closing `};` (the line before the `/* Hoop-emblem types` comment) with the new object. Update `title` and `kicker`.
5. **Verify** in headless Chromium (Playwright; also with the `iPhone 14` device descriptor for the phone layout, see `references/scene-spec.md`): page loads with no console errors, the first and last steps are reachable by scrolling, branch lanes look right, and scrolling back up triggers the barrel roll. Screenshot the first-person view and the 2D view.
6. **Hand back** the file path and a one-paragraph summary of how the steps were mapped. Mention the controls: each scroll gesture (or arrow / Page key / swipe) flies the owl to the next or previous step. `V` switches to the 2D view.

## Notes
- Aim for 6–20 nodes. Beyond that the rail gets long; consider splitting into several pages.
- Node types: `trigger`, `action`, `email`, `wait`, `decision`, `outcome`. Add new types in `TYPES` (colour + shape: hexagon, box, envelope, clock, diamond, gem).
- Decisions need exactly two outgoing edges (first listed = left lane). Merge gates should only appear after all their inputs in `tour`.
- Owl appearance and animation details live in `references/owl-spec.md`; clouds, crags and the mountain goats are in `references/scene-spec.md`. Change them only when the user asks.

## Improving this skill
Make visual or engine changes to `assets/journey-template.html` first. It is also the reference example and is replaced in place on every improvement (git keeps history). In the same commit update `references/owl-spec.md` / `scene-spec.md` (and `data-schema.md` if the schema changed) and bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.

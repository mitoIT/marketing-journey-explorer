# Marketing Journey Explorer

A Claude Code plugin with one skill that turns a marketing automation, customer journey or any step-by-step workflow into a single, self-contained interactive HTML page. A snowy owl flies through each step as a glowing hoop across an alpine sky: the owl hovers facing you; scroll forward and it turns and flies to the next step, scroll backward and it dives toward the screen while the camera swings round to chase it, and when it stands still it hovers and flaps its wings. Every ring has a fixed information card on its left showing that step's activity (an email's subject and opened/clicked timestamps, a form's submission time and payload, and so on, fed from per-step data) and a journey hologram on its right (where the step sits in the journey, its description and what comes next). All boards are translucent holograms; ads can optionally be pinned to steps. A 2D side view shows the same journey as a flowchart.

## Live sample
The bundled sample is published to GitHub Pages by `.github/workflows/pages.yml` whenever the template changes on `main`:
**https://mitoit.github.io/marketing-journey-explorer/** (live once Pages is enabled; see below). Open that link in Safari or Chrome, including on a phone.

One-time setup: merge to `main`, then in the repository go to **Settings → Pages → Build and deployment → Source: GitHub Actions**, and run the workflow from the Actions tab (or push a change to the template).

## Install
```bash
/plugin marketplace add mitoIT/marketing-journey-explorer
/plugin install marketing-journey-explorer@marketing-journey-explorer
```

## Use
Ask Claude something like: "Turn this onboarding email sequence into an interactive journey page" and paste or describe the steps, decisions and outcomes. Claude copies the bundled template, swaps in your journey data, checks it in a headless browser and returns the HTML file.

## Phones
The page detects iPhone/Android and switches to a light profile (small render target, no goats or ambient owls, lazily built info cards, 30 fps). In portrait only the current step's information card is shown, below the ring. Append `?quality=high|mid|low|phone` to force a profile when testing.

## If it will not load
Open the page in **Safari/Chrome from a web link**. A downloaded `.html` opened from the Files app, Quick Look or Mail is shown as a static preview that cannot run scripts, so it sits on "Loading the journey" forever (after 8 seconds the card now says so).

A loading card that stays up shows the last startup step after 9 seconds and offers **Open the light version**. You can also add `?quality=phone&safe=1` to the page address. If startup fails the page retries once in that light mode before showing an error card with details.

## Layout
- `.claude-plugin/` plugin and marketplace manifests
- `skills/marketing-journey-explorer/SKILL.md` the skill
- `skills/marketing-journey-explorer/assets/journey-template.html` the app, and also the reference example. It is replaced in place on every improvement.
- `skills/marketing-journey-explorer/references/` data schema, owl spec and scene spec (clouds, crags, goats)

## Improving this skill
Change `assets/journey-template.html` first, update `references/owl-spec.md` (and `data-schema.md` if needed) in the same commit, and bump the version in both manifests.

## License
MIT

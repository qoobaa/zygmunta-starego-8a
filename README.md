# Zygmunta Starego 8a — interactive envelope website

**Live website:** https://kubakuzma.com/zygmunta-starego-8a/

A single-file, static, **Polish-language** 3D website built from the envelope-only SketchUp model. It contains no backend, no analytics and no external network dependencies: the GLB geometry, three.js runtime, styles and preview images are all inlined into `index.html`.

## What it does

- **Polish interface and editorial copy** (`<html lang="pl">`), including view labels, layer labels, captions, accessibility labels and messages.

- A full-screen, draggable orthographic view of the complete building envelope.
- Nine saved views matching the SketchUp scenes: overview, northeast elevation, roof-off cutaway, three floor **shells**, the 2nd-floor shell axonometric, roof plan and roof axonometric.
- Five layer switches: roof, ground floor, 1st floor, 2nd floor, and base & notes.
- Smooth camera transitions, orbit / zoom / pan, fit and zoom buttons, mouse-drag and keyboard shortcuts (`1`–`9`, `+`, `−`).
- Deep links: `?view=northeast`, `?view=cutaway`, `?view=groundPlan`, `?view=roofAxo`, etc. (legacy `?view=south` is accepted as an alias for northeast). The **Share view** button copies the current view URL.
- An editorial section below the viewer focused on the envelope: **windows, entrance, staircase, roof**.
- **True-north orientation:** world +X = east, +Y = north. The model and all view labels were globally rotated to match the north-up Google Maps screenshot and OSM footprint. The entrance façade is northeast-facing; the two-window street gable is southeast-facing. The compass in the viewer follows true north. Legacy `?view=south` redirects to `?view=northeast`.
- Four enlarged envelope snapshots: overview, cutaway, northeast elevation and roof axonometric.
- A **Download the 3D model (.glb)** link on the page.

## Scope

Envelope-only: exterior walls, 38 facade windows, entrance door, central staircase, floor slabs, hipped clay-tile roof with 16 rooflights, 1 hatch and 6 chimney stacks (4 existing capped masonry stacks plus 2 added gas-heater chimneys with small rain roofs), display base and title notes. **No apartment floor plans, room finishes, room labels or individual flat areas** appear in the website or its 3D export.

## Files

- `index.html` — the complete website (about 3.1 MB). Open it directly in a browser or upload this one file to any static host.
- This README.

The editable source lives in the project's `web/` folder:

```bash
cd web
npm install
npm run dev       # local development at http://127.0.0.1:4178
npm run build     # writes one self-contained web/dist/index.html
```

The browser code is in `web/src/main.js`, the editorial layout in `web/index.html`, and the visual system in `web/src/style.css`. The GLB exported from SketchUp is `web/src/assets/building.glb` (675 meshes, 13,942 triangles, 23 materials).

## Hosting / sharing

GitHub Pages publishes the `main` branch root of `https://github.com/qoobaa/zygmunta-starego-8a`. No build step runs there: replace `index.html` to update the live site. The site also works from a local file or from any other static host.

`deliverables/website.zip` is a convenience archive of this folder for sending the site as a file.

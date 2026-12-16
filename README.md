# Zygmunta Starego 8a — interactive building model website

**Live website:** https://qoobaa.github.io/zygmunt-starego-8a/

A single-file, static 3D website built from the final SketchUp model. It contains no backend, no analytics and no external network dependencies: the GLB geometry, three.js runtime, styles and preview images are all inlined into `index.html`.

## What it does

- A full-screen, draggable orthographic view of the complete building.
- Nine saved views matching the SketchUp scenes: overview, south elevation, roof-off cutaway, three floor plans, the 2nd-floor axonometric, roof plan and roof axonometric.
- Six layer switches: roof, ground floor, 1st floor, 2nd floor, room labels and display base.
- Smooth camera transitions, orbit / zoom / pan, fit and zoom buttons, mouse-drag and keyboard shortcuts (`1`–`9`, `+`, `−`).
- Deep links: `?view=south`, `?view=cutaway`, `?view=groundPlan`, `?view=roofAxo`, etc. The **Share view** button copies the current view URL.
- A photo-led editorial section below the viewer: building facts, the three storeys and six apartments, four enlarged drawing snapshots, and a short method note.
- A **Download the 3D model (.glb)** link on the page; the standalone asset is also at `../assets/building.glb` relative to the project workspace.

## Files

- `index.html` — the complete website (about 7.3 MB). Open it directly in a browser or upload this one file to any static host.
- This README.

The editable source lives in the project's `web/` folder:

```bash
cd web
npm install
npm run dev       # local development at http://127.0.0.1:4178
npm run build     # writes one self-contained web/dist/index.html
```

The browser code is in `web/src/main.js`, the editorial layout in `web/index.html`, and the visual system in `web/src/style.css`. The GLB exported from SketchUp is `web/src/assets/building.glb` (864 meshes, 66,654 triangles, 27 materials).

## Hosting / sharing

GitHub Pages publishes the `main` branch root of `https://github.com/qoobaa/zygmunt-starego-8a`. No build step runs there: just upload/replace `index.html`. The site also works from a local file or from any other static host.

`deliverables/website.zip` is a convenience archive of this folder for sending the site as a file.

# Knox — The Wallpaper Card

A browser-based generative wallpaper studio. Every artwork is drawn from scratch with the HTML Canvas API; it does not simply display or download a stock wallpaper.

## Run in GitHub Codespaces

This is a dependency-free static site.

1. Open the repository in Codespaces.
2. Open `index.html`.
3. Start a local web server from the terminal:

```bash
python3 -m http.server 8000
```

4. Open the forwarded port **8000** in the Ports panel.

## Included

- Six procedural art directions: Aurora Drift, Topographic Lines, Deep Space, Liquid Waves, Orbit Geometry and Chromatic Mesh.
- Six colour atmospheres.
- Live controls for detail, light intensity and texture.
- Surprise Me and random variation controls.
- PNG export for desktop, QHD, 4K, phone and square formats.
- No framework, build step, API key or external image service required.

## How it works

The artwork is generated locally with JavaScript and the Canvas 2D API. Mathematical curves, gradients, seeded randomness, layered geometry and particles combine to create each image. Export temporarily renders at the selected dimensions before saving a PNG.

## Project structure

- `index.html` — complete application, styles and generative drawing algorithms.

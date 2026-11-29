# Knox — The Wallpaper Card

A browser-based procedural wallpaper studio. The artwork is generated locally with JavaScript and the HTML Canvas API: it is not a gallery of downloaded backgrounds.

## Run it

1. Open this repository in GitHub Codespaces.
2. Open `index.html`.
3. Start a simple local web server (for example, the VS Code **Live Preview** or **Live Server** extension).
4. Open the local preview in your browser.

You can also open `index.html` directly in a modern browser.

## Included

- Five procedural art directions: Flow Field, Topographic Lines, Orbital Geometry, Cosmic Dust, and Liquid Waves.
- Five curated colour palettes.
- Adjustable detail, glow, grain, and aspect ratio.
- Random variation and Surprise Me controls.
- PNG export at the selected wallpaper dimensions.

## How the artwork is made

JavaScript draws mathematical curves, paths, orbital ellipses, particles, gradients, and texture onto an HTML canvas. Changing a setting regenerates the image from a new deterministic seed. The **Download wallpaper** action exports the canvas as a PNG.

## Project direction

This is the first working version of Knox's Wallpaper Card. Future additions can include NASA image sources with code-generated compositions, local night-sky visualisations, and map-inspired artwork.

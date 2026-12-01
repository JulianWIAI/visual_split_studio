# Multi-Folder Visual Design & Split Studio

A single-file, zero-dependency browser studio for side-by-side image comparison, synchronized split-screen slideshows, design-lens inspection, and color/co-occurrence analytics.

## Features

- **1×1, 2-Split, and 3-Split Viewports:** Compare multiple folders or photos simultaneously, or split a single folder into **2** or **3** panels by subfolder structure or sequential chunks.
- **Synchronized Split Diashows:** Configure slide duration, playback order (*Random*, *Sequential*, or *Folder Pipeline*), shorter-folder behavior (*Loop Shorter*, *Dark & Continue*, *Stop at Shortest*), and dominant color filtering.
- **Design & Composition Lenses:** Toggle rule-of-thirds and focal-anchor overlays (`📐`), Notan value/silhouette mode (`◑`), and studio background modes (`BG`).
- **Visual Matrix & Extended Stats Sheet:** Inspect top dominant colors per frame or session, per-folder Top 10 palettes (with inline editable folder names), 2-, 3-, and 4-color co-occurrence combinations, mood/thermal/contrast summaries, and one-click CSV export.
- **100% Local Processing:** Images are read locally in the browser using object URLs and an offscreen HTML5 `<canvas>`; no files are uploaded to an external server.

## Usage

1. Open `index.html` directly in a modern browser, or visit the live GitHub Pages URL once enabled.
2. Load a folder or individual images into any pane (or use **⚡ 1 Folder → 2 Panes** / **⚡ 1 Folder → 3 Panes**).
3. Pan/zoom any active frame, toggle composition overlays, or start a **Diashow** and open **Visual Matrix** to explore color and co-occurrence statistics.

## Repository Structure

```text
├── index.html   # Self-contained application (HTML, CSS, and JavaScript)
└── README.md    # Project overview and usage notes

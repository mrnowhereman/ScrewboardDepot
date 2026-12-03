# Screwboard Studio 3D

Browser-based 3D CAD tool for designing woodwind repair screwboards (Flute, Clarinet, Saxophone, Oboe, and Bassoon) with recessed holes, parts trays, raised key labels, and STL/STEP export.

## Features
- **Instrument presets**: Flute, Clarinet, Saxophone, Oboe, and Bassoon layouts with multi-language UI & board label translation (`en`, `es`, `fr`, `de`, `zh`, `ja`)
- **Interactive 3D editing**: Select/move items with snap alignment guides, add holes, hole rows, raised labels (`0.5 mm` or `1.0 mm`), dividers, and key icons, with Undo/Redo and Auto-Fit Layout
- **Live dimension editing**: Toggle 3D dimension callouts and tap them to edit board or tray dimensions inline
- **STL & STEP export**: Export binary `.stl` and solid B-rep `.step` files for 3D printing and downstream CAD editing

## GitHub Pages Setup
1. Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` to the root of your GitHub repository.
2. In the repository **Settings → Pages**, choose your branch and the root (`/`) folder, then save.

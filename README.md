# GridForArt — Browser-Local Grid Drawing & Mural Proportion Reference

[![Website](https://img.shields.io/badge/Live%20Tool-gridforart.com-f97316)](https://gridforart.com/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Browser--Local-16a34a)](https://gridforart.com/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20ES%20%7C%20FR%20%7C%20DE%20%7C%20JA-2563eb)](https://gridforart.com/)

**[GridForArt](https://gridforart.com/)** is a free, 100% browser-local grid drawing studio built for painters, portrait artists, muralists, and crafters. Reference photos are processed purely on-device using HTML5 Canvas and never uploaded to any server.

![GridForArt Browser-Local Drawing Grid Studio](assets/gridforart-01-hero-1200x630.png)

## Why This Repo Exists

This repository documents the **physical canvas & wall-scale grid proportion formulas**, standard art canvas lookup tables, and workflow presets used by [GridForArt](https://gridforart.com/), so painters, muralists, and art teachers can calculate exact square grids without fraction guesswork.

## Physical Canvas & Mural Grid Formulas

Given a target physical surface of width $W$ and height $H$ (in `cm`, `in`, `m`, or `ft`) and a reference image of pixel dimensions $P_w \times P_h$:

1. **Aspect-Ratio Lock (Zero Distortion Crop)**
   - Target surface ratio: $R_{\text{target}} = W / H$
   - Reference image ratio: $R_{\text{img}} = P_w / P_h$
   - If $R_{\text{img}} > R_{\text{target}}$, center-crop width to $P_h \cdot R_{\text{target}}$; otherwise center-crop height to $P_w / R_{\text{target}}$.

2. **Exact Square Cell Calculation**
   - Choose cell size $s$ (e.g., `2 in` on canvas or `0.25 m` on a wall):
     - $\text{Columns} = W / s$
     - $\text{Rows} = H / s$
   - Or choose column count $C$ and enforce square cells:
     - $s = W / C$, $\quad \text{Rows} = H / s = C \cdot (H / W)$

3. **Chalk-Line Coordinate Addressing (`A1` / `B2`)**
   - Column index $c \in [0, C-1]$ maps to Excel-style letters (`A`, `B`, ..., `Z`, `AA`...).
   - Row index $r \in [0, R-1]$ maps to 1-based numbers (`1`, `2`, ..., `R`).
   - Diagonal triangulation lines bisect each cell at $45^\circ$ to anchor portraits and architectural vanishing points.

## Standard Canvas & Mural Grid Cheat Sheet

| Medium / Surface | Physical Size | Recommended Cell Size | Grid Layout | Direct Preset |
|---|---:|---:|---:|---|
| Small Portrait Canvas | 8 × 10 in | 1 × 1 in | 8 × 10 | [Canvas Size Grid Calculator](https://gridforart.com/canvas-size-grid-calculator) |
| Studio Oil / Acrylic | 16 × 20 in | 2 × 2 in | 8 × 10 | [Canvas Size Grid Calculator](https://gridforart.com/canvas-size-grid-calculator) |
| Large Gallery Canvas | 18 × 24 in | 2 × 2 in | 9 × 12 | [Grid Drawing Tool](https://gridforart.com/grid-drawing-tool) |
| Indoor Feature Wall | 3 × 2 m | 0.25 × 0.25 m | 12 × 8 | [Mural Grid Maker](https://gridforart.com/mural-grid-maker) |
| US Standard Wall | 10 × 8 ft | 1 × 1 ft | 10 × 8 | [Mural Grid Maker](https://gridforart.com/mural-grid-maker) |
| Portrait Value Study | Any aspect | Square + Diagonals | Grayscale + X | [Portrait Grid Maker](https://gridforart.com/portrait-grid-maker) |
| C2C / Tapestry Crochet | Pixel chart | 1 stitch / cell | Bold 10×10 | [Crochet Grid Maker](https://gridforart.com/crochet-grid-maker) |

![Mural Grid Maker Wall Scale with A1/B2 Coordinates](assets/gridforart-03-mural-wall-scale-1280x720.png)

## Key Features (Free Forever in Browser)

- **Zero Upload Privacy**: Everything renders client-side in your browser — safe for commissioned portraits and unreleased client concepts.
- **Multiple Grid Engines**: Square/Rect, Diagonal Triangulation, Hexagonal (RPG maps), and Perspective rays.
- **Artist View Helpers**: Instant grayscale value check, contrast/brightness preview, and A1/B2 chalk-line labels.
- **18 Specialized Presets & 5 Languages**: English, Español, Français, Deutsch, and 日本語.
- **Step-by-Step Guide**: [How to Make a Grid for Drawing](https://gridforart.com/how-to-make-a-grid-for-drawing) & [Photoshop Grid Alternative](https://gridforart.com/photoshop-illustrator-grid-alternative).

## License

Documentation and formulas in this repository are released under the MIT License.

---

[![NoLogin Verified](https://nologin.tools/badges/flat.svg)](https://nologin.tools/badge/gridforart-com "Verified by NoLoginTools.org")

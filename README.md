# 3D Globe Cards

An interactive 3D globe where cards tile the sphere surface. Drag to spin, hover to lift a card, click to unfurl the entire globe into a flat scrollable card layout — then fly back.

Built with pure HTML, Three.js, and GSAP. No build step.

---

## Demo

Live on Vercel → deploy your own with the button below or open `index.html` directly in a browser.

---

## Features

- **Draggable globe** — click-drag to rotate on any axis; releases with momentum and auto-resumes spinning
- **38 cards** arranged across 5 latitude bands, each card a curved spherical patch
- **Hover effect** — card lifts off the surface with an emissive glow
- **Globe → Flat transition** — click any card and all cards animate out of the sphere and into a flat 2D grid (GSAP staggered)
- **Flat layout** — pannable by drag, scroll wheel, or touch with momentum physics
- **Back to globe** — one button animates the flat grid back onto the sphere
- **Mixed card types** — image cards (photo + tag overlay) and text cards (tag, title, description)
- **Touch support** — works on mobile and tablet

---

## Versions

| File | What it is |
|---|---|
| `index.html` | Latest — image + text textures, full transitions |
| `v1/index.html` | Colored cards only, hover + globe↔flat transitions |
| `v2/index.html` | Iterative build between v1 and final |

---

## Tech

- [Three.js r128](https://threejs.org/) — WebGL renderer, sphere patch geometry, raycasting
- [GSAP 3](https://gsap.com/) — staggered scale animations, card lift, transition choreography
- Canvas API — procedural textures for text cards and image-overlay cards
- Vanilla JS, no framework, no bundler

---

## Getting Started

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/3d-globe-cards.git
cd 3d-globe-cards

# Open in browser (no build step needed)
open index.html
# or serve locally
npx serve .
```

---

## Customisation

All the main knobs are at the top of the `<script>` block in `index.html`.

| Constant | Default | Effect |
|---|---|---|
| `GAP_LAT` | `3` | Degrees of vertical gap between latitude bands |
| `GAP_LON` | `4` | Degrees of horizontal gap between cards in a band |
| `SEG` | `24` | Mesh subdivisions per card patch (higher = smoother) |
| `bandSpecs` | 5 bands | Latitude ranges and card counts per band |
| `ITEMS` | 20 entries | Card content — swap in your own titles, images, tags |

To change the card colour, update `COL_NORMAL` (and `COL_HOVER` for the hover state).

---

## License

MIT

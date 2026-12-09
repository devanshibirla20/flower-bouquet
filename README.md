# 🌸 3D Botanical Flowers

An interactive 3D botanical garden rendered entirely in WebGL — no libraries, no frameworks, no dependencies. Just one HTML file.

**Live Demo →** *(coming soon)*

---

![WebGL](https://img.shields.io/badge/WebGL-Point--Cloud-ff69b4?style=flat-square)
![Size](https://img.shields.io/badge/Size-74KB-blueviolet?style=flat-square)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=flat-square)
![Mobile Ready](https://img.shields.io/badge/Mobile-Ready-orange?style=flat-square)

---

## Overview

Each flower is built from tens of thousands of individually placed 3D points with physically-based lighting, procedural petal surfaces, stamen filaments, gossamer connection lines, and a smooth bloom unfurl animation on every scene change. Everything runs on the GPU via raw WebGL — no Three.js, no Canvas 2D, nothing external.

---

## Flowers

| # | Species | Detail |
|---|---------|--------|
| 1 | **Lily** | Stargazer lily with crimson-pink petals, spotted markings, pollen-tipped stamens |
| 2 | **Tulip** | Goblet-form tulip with Rembrandt feathered flames and dark indigo basal eye |
| 3 | **Garden Rose** | Phyllotactic spiral cupped petals in crimson, blush and coral variants |
| 4 | **Red Spider Lily** | Lycoris radiata umbel with long recurved tepals and dramatic stamens |
| 5 | **Sunflower** | Fibonacci disc florets with golden ray petals |
| 6 | **Lavender** | English lavender with whorled verticillaster floret spikes |
| 7 | **Hydrangea** | Mophead corymb of four-sepal florets in blue and pink palettes |
| 8 | **Mixed Bouquet** | All six species arranged together in one composition |

---

## Controls

| Input | Action |
|-------|--------|
| Swipe up / down | Next / previous flower |
| Scroll | Next / previous flower |
| Drag | Rotate view |
| Pinch / Ctrl + Scroll | Zoom |
| Arrow keys | Navigate flowers |
| Keys `1` – `8` | Jump to flower |
| `Space` | Pause animation |

---

## Deploy

### Vercel (recommended)
1. Fork or clone this repo
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import this repo — click **Deploy**
4. Done. No build step, no config needed.

### Anywhere else
Just serve `index.html` as a static file. Any static host works — GitHub Pages, Netlify, Cloudflare Pages, etc.

---

## How it works

- **Geometry** — Petal surfaces are computed with a parametric arc-length integration model. Each species has hand-tuned curvature, width envelope, twist, ruffle frequency and keel parameters.
- **Rendering** — Two WebGL passes: an opaque point-cloud pass, then an alpha-blended pass for hair cilia, stamen filaments and gossamer connection lines.
- **Animation** — A vertex shader bloom unfurl transitions on every flower change. Points spiral inward from a bud anchor, stagger by height and radial distance, then ease out with a cubic overshoot.
- **Interaction** — Mouse drag and touch drag rotate via a 3×3 rotation matrix. Pinch and wheel control zoom. Swipe / scroll cycles the flower with a 1.2 s debounce.

---

## Structure

```
├── index.html     — entire app, self-contained
├── vercel.json    — static deployment config
└── README.md
```

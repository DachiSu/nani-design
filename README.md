# 🛋️ Nani Design: 3D Interior Design Studio

**A desktop app for designing a room or a whole apartment.** Furnish it with scanned 3D models, cover every surface
with scanned materials, light it with captured skies, then walk through it or render a photo-real still.

<p align="center">
  <img src="https://img.shields.io/badge/three.js-WebGPU-049EF4?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js and WebGPU" />
  <img src="https://img.shields.io/badge/Electron-desktop-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron desktop app" />
  <img src="https://img.shields.io/badge/GPU-path%20tracing-8b5cf6?style=flat-square" alt="GPU path tracing" />
  <img src="https://img.shields.io/badge/assets-90%20models%20%C2%B7%2056%20materials%20%C2%B7%2012%20skies-0f766e?style=flat-square" alt="90 models, 56 materials, 12 skies" />
</p>

<p align="center">
  <img src="assets/nani-study.webp" alt="A dark green study with a chandelier, desk and armchair, lit at night" />
</p>
<p align="center"><sub>A dark green study, path-traced at night.</sub></p>

---

## 🔍 What it does

- **Live view** with bounced light, reflections and anti-aliasing.
- **Photo mode** path-traces on the GPU and cleans the image with an AI denoiser, so a photo takes seconds.
- **Mood board:** drop in pictures of a sofa, a rug or a paint chip, Claude tags what each one is, and the app proposes
  room layouts.
- **Walk and present modes:** a first-person walk, and a slow orbit framed for 9:16 video.
- **90** models, **56** materials and **12** skies, all from free CC0 libraries (Poly Haven and ambientCG).

---

## 🖥️ Screens

| | |
|---|---|
| ![A furnished one-bedroom apartment seen from above with walls cut away](assets/nani-apartment.webp) | ![A Japandi living room in design mode with the furniture library and sofa settings](assets/nani-living.webp) |
| **Apartment**: a furnished one-bedroom, walls cut away | **Design mode**: the furniture library and sofa settings |
| ![The same living room at golden hour with the light settings open](assets/nani-evening.webp) | ![Present mode: a slow orbit of the room with a caption card](assets/nani-present.webp) |
| **Light**: the same room at golden hour | **Present mode**: a slow orbit with a caption card |

---

## 🛠 Built with

`JavaScript` · `three.js` · `WebGPU` · `three-gpu-pathtracer` · `Electron` · `Claude API`

🔒 Project showcase: the source code is private. Happy to walk through it on a call.

[Portfolio](https://dachisu.github.io/#nani) · [GitHub profile](https://github.com/DachiSu)

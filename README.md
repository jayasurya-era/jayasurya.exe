# JAYASURYA.EXE — 3D Retro RPG Portfolio

An interactive **Minecraft × Super Mario** inspired 3D side-scroller portfolio built with **Three.js**, **TypeScript**, and **Vite**.

**Live Site (GitHub Pages):** https://jayasurya-era.github.io/jayasurya.exe/

---

## Screenshots

### Level 00 · Hero & 3D World
![Hero 3D](screenshots/01-hero-3d.png)

### Level 05 · 10 Projects & Innovations Arcade
![Projects Arcade](screenshots/02-projects-arcade.png)

### Level 06 · Quantum Spacetime Interlock Law (QSIL)
![QSIL Research](screenshots/03-qsil-research.png)

### Level 08 · Goal Flagpole, Brick Castle & 3D Fireworks
![Goal Castle](screenshots/04-goal-castle.png)

---

## Features

- **3D WebGL World (`Three.js`):**
  - Custom 3D voxel Mario-style hero with blinking eyes, rosy cheeks, overall straps, puffy gloves, white-soled boots, tech backpack, and a **2-segment waving cape**.
  - Minecraft-style stepped voxel hills, rotating windmills, 2-tier trees, floating sky islands, drifting clouds, flying birds, fluttering butterflies, paved road with Go-Karts, Puducherry coastal lighthouse, green Warp Pipes with Piranha Plants, and a Level 8 Brick Victory Castle + Goal Flagpole with fireworks.
  - Real-time `PCFSoftShadowMap` shadows and a dynamic hero `PointLight`.
- **Interactive Platformer & Coin Power-Up Mini-Game:**
  - **Stand & Walk on Bricks:** Jump (`Space` / `↑`) onto `brick | ? | brick` platforms to stand, walk across, and jump higher for **Sky Bonus Coins**.
  - **Block Smashing:** Jump underneath or click **Brick Blocks** to shatter them into 3D debris, or hit **`?` Mystery Blocks** to pop out spinning 3D Gold Coins.
  - **Coin Power-Ups:** Collect **3 Coins** for *Golden Star Power*, **5 Coins** for *Mega Rainbow Trail*, and **8+ Coins** for *Mario Master*.
- **9 Scroll-Driven Levels:**
  - **Level 00 · Hero:** Puducherry 3D World & live IST clock.
  - **Level 01–04 · Journey:** Roots & Leadership (SIH Quantum Coders, Science Club President, HDFD), B.Tech CSE (RGCET), AI & 3D Lab, and Boss Stage.
  - **Level 05 · Arcade Street (10 Projects & Innovations):** Filterable grid & detail modal for *Curly Call AI*, *Cinegen AI*, *Curly Cuisine*, *Payanam*, *Worigen*, *Yāl Isai*, *Flynet*, *DevDoctor AI*, *Magical Portfolio*, and *The Last Tree*.
  - **Level 06 · QSIL Research:** *Quantum Spacetime Interlock Law* inverse-design pipeline & DOI (`10.5281/zenodo.22996262`).
  - **Level 07 · Trophy Room:** **Jayasurya – Skills** (5 categories), **6 Certifications & Achievements**, and **5 Services**.
  - **Level 08 · Player 2 · Press Start:** Interactive quest selector & contact links (`jayasurya28806@gmail.com`).
- **Retro HUD & Audio:**
  - Procedural **8-bit Web Audio API** SFX enabled by default (`SND: ON/OFF`), CRT scanlines toggle (`CRT: ON/OFF`), runtime `★ SKILL UNLOCKED` toast, and level quick-jump bar (`0–8`).

---

## Controls

| Input | Action |
| :--- | :--- |
| **Scroll / Mouse Wheel** | Move forward & backward through levels |
| **`←` `→` or `A` `D`** | Walk left / right |
| **`Space` / `↑` / `W`** | Jump onto bricks, smash blocks & catch sky coins |
| **Click Block / Canvas** | Smash floating block or jump |

---

## Tech Stack

- **3D Engine:** Three.js (`three`, `@types/three`)
- **Language:** TypeScript (strict mode)
- **Bundler:** Vite
- **Audio:** Web Audio API (procedural 8-bit SFX)
- **Deployment:** GitHub Actions → GitHub Pages

---

## Local Development

```bash
npm install
npm run dev
```

To type-check and create a production build:

```bash
npm run build
```

---

## Connect

- **Email:** jayasurya28806@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/jayasurya-m-a88401306/
- **Portfolio:** https://jayasuryaa28.github.io/magicalportfolio/
- **QSIL Research DOI:** https://doi.org/10.5281/zenodo.22996262

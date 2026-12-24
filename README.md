# Solar System Explorer

[![CI](https://github.com/karimseh/solar-sys/actions/workflows/ci.yml/badge.svg)](https://github.com/karimseh/solar-sys/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=flat&logo=three.js&logoColor=white)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

An interactive 3D solar system simulation powered by **JPL J2000 orbital mechanics**, **custom GLSL shaders**, and a decoupled **Three.js + Next.js** architecture.

<!-- Add a screenshot or GIF once captured, e.g.:
![Solar System Explorer screenshot](./docs/preview.png)
-->

## Features

- **Complete planetary system + Moon** — Sun, all 8 planets (Mercury through Neptune) with axial tilt and planetary rings, plus the Moon on a parent-relative orbit around Earth.
- **Date-aware orbital mechanics** — Initializes to the current UTC timestamp and computes planetary positions using JPL J2000 orbital elements with secular drift rates and a Newton-Raphson Kepler equation solver.
- **Real-time Earth day/night cycle** — Custom GLSL shader blends daytime surface textures with city night-lights based on the Sun vector and the IAU Earth Rotation Angle (ERA) for the simulated UTC time.
- **Custom visual shaders** — Animated solar photosphere plasma shader, 10,000-star procedural spherical starfield, and semi-transparent planetary ring geometry.
- **Interactive camera & selection** — Raycast selection on both celestial bodies and orbit paths, hover tooltips on orbits, smooth camera transitions, and planet-following OrbitControls.
- **Simulation HUD** — Collapsible, mobile-responsive controls for pause/resume, orbit visibility, speed presets (real-time up to 30 days/second), live UTC clock, and reset-to-now.
- **Scientific info panel** — Displays body classification, radius, axial tilt, rotation period, orbital period, and mean distance from parent body.

## Technical Highlights

### Astronomy Engine (`src/lib/astronomy/`)

Pure, framework-agnostic TypeScript modules covered by **24 Vitest unit tests** across 7 suites:

- **Julian time conversion** (`time.ts`) — UTC `Date` ↔ Julian Date and Julian centuries since J2000.0.
- **Secular orbital elements** (`orbital-elements.ts`, `data/jpl-planetary-elements.ts`, `data/moon-orbital-elements.ts`) — Evaluates epoch elements and century rates at any target Julian date.
- **Kepler solver** (`kepler.ts`) — Solves $M = E - e \sin E$ via Newton-Raphson iteration to `1e-12` radian tolerance.
- **3D ecliptic coordinates** (`ecliptic-coordinates.ts`, `orbit-path.ts`) — Transforms orbital-plane coordinates into heliocentric 3D ecliptic positions and samples full elliptical orbit curves.
- **Axial & Earth rotation** (`rotation.ts`) — Derives axial spin from physical rotation periods and computes Earth's sidereal orientation via the IAU Earth Rotation Angle.

### Rendering Architecture (`src/lib/solar-system/` & `src/components/solar-system/`)

- **Engine/UI separation** — `SolarSystemEngine` encapsulates WebGL rendering, `ResizeObserver`, raycasting, animation frames, and GPU resource disposal, communicating with React via lightweight callbacks.
- **Exploration scale policy** (`scene-scale.ts`) — Applies a power-law radius compression ($r \propto (R / R_\oplus)^{0.45}$) with scaled satellite orbits so every body remains visible and navigable without sacrificing relative hierarchy.
- **Custom GLSL materials** (`visuals/`) — Dedicated factories for the Sun photosphere shader, Earth day/night terminator shader, planetary rings, and procedural starfield.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript 5
- **3D & Shaders:** Three.js (WebGL, GLSL `ShaderMaterial`, `OrbitControls`, `Line2`)
- **Styling:** Tailwind CSS 4
- **Testing & Quality:** Vitest, ESLint, Prettier, Husky, lint-staged, GitHub Actions CI

## Getting Started

### Prerequisites

- Node.js 20+ (tested on Node 24)
- npm

### Installation & Local Development

```bash
git clone https://github.com/karimseh/solar-sys.git
cd solar-sys
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Scripts

| Command                | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `npm run dev`          | Start the Next.js development server                   |
| `npm run build`        | Build the production bundle                            |
| `npm run start`        | Start the production server                            |
| `npm run test`         | Run Vitest in watch mode                               |
| `npm run test:run`     | Run the full unit test suite once                      |
| `npm run lint`         | Run ESLint across the repository                       |
| `npm run typecheck`    | Run TypeScript type checking (`tsc --noEmit`)          |
| `npm run format:check` | Check Prettier formatting                              |
| `npm run check`        | Run formatting, linting, type checking, and unit tests |

## Project Structure

```text
src/
├── app/                     # Next.js App Router layout, page, and global styles
├── components/solar-system/ # React HUD: canvas host, simulation controls, info panel
├── config/                  # Site metadata and branding config
├── lib/
│   ├── astronomy/           # Pure orbital mechanics, JPL data, and Vitest test suites
│   └── solar-system/        # Three.js engine, body definitions, scale policy, GLSL shaders
└── types/                   # Shared domain types
```

## Asset Attribution

Planetary surface textures and Earth night-lights textures are credited with their original authors and licenses in [THIRD_PARTY_ASSETS.md](./THIRD_PARTY_ASSETS.md).

## License

Source code is licensed under the [MIT License](./LICENSE). Third-party textures remain under their respective licenses as documented in [THIRD_PARTY_ASSETS.md](./THIRD_PARTY_ASSETS.md).

# RIFT RACERS — Race Fast. Restore the Future.

**CMRIT × Intel Game for Good 2026 · Track 3: Humanity XP — Open Innovation**

RIFT RACERS is a browser-based, futuristic 2D side-scrolling eco-arcade racer built around a simple idea: make environmental restoration part of the race. Pilot the RIFT X1 through climate-damaged sectors, avoid hazards, collect recovery resources, and watch each environment respond as your restoration score rises.

The project combines arcade racing, adaptive game logic, environmental storytelling, and a live hardware/performance telemetry panel.

---

## The mission

The game explores climate damage and ecosystem recovery through three progressively challenging sectors:

| Sector | Environment | Restoration theme |
| --- | --- | --- |
| 01 — The Fallen City | Polluted metropolis, damaged towers, industrial smog | Clear smog and bring city infrastructure back to life |
| 02 — Toxic Wasteland | Chemical refineries and toxic reservoirs | Purify contaminated water and recover damaged land |
| 03 — The Last Green Frontier | Bio-arcology viaducts and rift pylons | Rebuild a greener ecosystem and restore bioluminescent flora |

Collect three types of resources during each race:

- **Clean Energy Cells** — increase restoration and replenish nitro.
- **Water Purification Capsules** — improve the ecosystem restoration score.
- **Bio-Seed Pods** — support the recovery of plant life.

The environment changes as restoration progresses, connecting in-game actions to visible environmental outcomes. Each completed race produces a results report with collected resources, restoration percentage, score, credits, and AI interventions.

---

## Gameplay features

- **Three playable sectors** with increasing track length, difficulty, and hazard density.
- **Three-lane racing** with acceleration, braking, lane switching, jumping, and nitro.
- **AI racing squadron** featuring VEX-04, NYX-09, and KRONOS.
- **Adaptive Eco-AI Director** that tracks player pace and restoration progress. When restoration falls behind its target trajectory, it can clear a nearby hazard and deploy a recovery cluster; it also adjusts the challenge state based on player performance.
- **Utility-scored opponent lane selection** that weighs nearby hazards, collectibles, and player proximity when choosing a lane.
- **Garage and tuning** with vehicle liveries and upgrade paths for engine, acceleration, handling, and nitro.
- **Progression system** with unlockable sectors, credits, race records, and six achievements.
- **Persistent local progress** saved in the browser with `localStorage`.
- **Procedural audio** for engine, music, and gameplay effects using the Web Audio API.
- **Responsive HUD and menus**, including pause, settings, results, and touch-oriented controls.

---

## Intel and performance telemetry

The toggleable telemetry widget (press **I**) surfaces runtime information alongside the game's adaptive systems:

- Frames per second.
- Time spent in the measured game-AI update section.
- Browser-reported logical CPU thread count via `navigator.hardwareConcurrency`.
- WebGL renderer information when the browser exposes it through `WEBGL_debug_renderer_info`.
- Eco-AI Director mode, latest decision, intervention count, and current skill index.

**Implementation note:** the current project implements its adaptive director and opponent decision-making with in-game JavaScript logic and utility scoring. The telemetry panel measures that code path and reports browser/runtime hardware information; it is not evidence of a trained neural network, a dedicated Intel AI accelerator, or an Intel-specific inference SDK integration. GPU identification may be restricted by browser privacy settings.

---

## Controls

| Action | Primary keys | Alternatives |
| --- | --- | --- |
| Accelerate | `W` | `↑` |
| Brake | `S` | `↓` |
| Move to upper lane | `D` | `→`, `Q` |
| Move to lower lane | `A` | `←`, `E` |
| Jump | `Shift` | `J`, `Z` |
| Plasma nitro | `Space` | `X`, `N` |
| Pause / resume | `Esc` | `P` |
| Toggle AI telemetry | `I` | In-game AI telemetry button |
| Mute / unmute | `M` | Audio button |

---

## Tech stack

- **HTML5** — page structure and interface.
- **CSS** — responsive layout, styling, and visual effects.
- **JavaScript (vanilla)** — game state, race simulation, opponent logic, progression, and UI.
- **HTML Canvas 2D** — real-time game rendering and visual effects.
- **Web Audio API** — procedural music and sound effects.
- **WebGL browser APIs** — optional renderer information for the telemetry display.
- **Tailwind CSS CDN** and **Google Fonts** — interface styling and typography.

The game is implemented as a self-contained `index.html` application; there is no React, Phaser, or separate backend service in this repository.

---

## Run locally

### Requirements

- Node.js and npm
- A modern desktop browser with HTML5 Canvas and Web Audio API support

### Start the game

Clone the repository and run:

```bash
git clone https://github.com/Rabia960/rift-racers-intel.git
cd rift-racers-intel
npm install
npm run dev
```

The development script serves the repository root using `npx serve .`. Open the local URL printed in the terminal.

You can also open `index.html` directly in a modern browser. An internet connection is required for the Tailwind CSS and Google Fonts CDN resources; the game itself does not use a backend API.

---

## Repository structure

```text
rift-racers-intel/
├── index.html     # Game UI, styles, Canvas renderer, simulation and logic
├── package.json   # Project metadata and local serve scripts
├── vercel.json    # Deployment configuration
└── README.md      # Project documentation
```

---

## Project context

RIFT RACERS was developed for **CMRIT × Intel Game for Good 2026**, under **Track 3: Humanity XP — Open Innovation**. It uses racing mechanics to make climate damage and restoration more interactive and memorable.

The Intel Game for Good build is maintained separately from the other RIFT RACERS implementation in this GitHub portfolio.

---

## Current scope

This repository contains a playable browser-game implementation and its local serving configuration. The telemetry and adaptive systems are implemented in JavaScript as described above. Further work could include user testing, accessibility improvements, richer environmental feedback, and deeper validation of the game's impact model.

---

## Author

**Rabia Saya**

- GitHub: [@Rabia960](https://github.com/Rabia960)
- Project repository: [rift-racers-intel](https://github.com/Rabia960/rift-racers-intel)

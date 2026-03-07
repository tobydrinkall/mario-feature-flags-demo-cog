# FullScreenMario Game Engine — Batch Devin Sessions Demo

This repo demonstrates how [Devin](https://devin.ai) can make **batch, system-wide changes** to the FullScreenMario game engine via natural language instructions. The primary target is the live game at `http://localhost:8000/index.html`, not the dashboard.

## What This Repo Is For

This is a demo environment for running Devin sessions that make real code changes to the **FullScreenMario game engine**. Devin receives natural language instructions (e.g. "make Mario jump twice as high" or "enable Hard Mode across all levels") and produces code changes, tests them against the live game, and opens PRs — all automatically.

The game is an HTML5 remake of the original Super Mario Brothers, and the engine is fully contained in `Source/FullScreenMario.js`. Changes made by Devin sessions affect all 32 levels simultaneously.

## Primary Focus: The Game

- **Game URL:** `http://localhost:8000/index.html` — this is the primary target
- **Core engine:** `Source/FullScreenMario.js` — compiled game engine containing all game logic (physics, movement, collision, rendering hooks, enemy AI, etc.)
- **Dashboard URL:** `http://localhost:8000/dashboard.html` — a separate UI layer for managing feature flags. It is **not** the target for batch Devin sessions. See [DASHBOARD_README.md](DASHBOARD_README.md) for dashboard documentation.

## How Testing Works

Changes are verified by opening `http://localhost:8000/index.html` in a browser and interacting with the live game. This is computer-tested (automated browser interaction), not dashboard-tested. Devin opens the game, performs gameplay actions, and confirms the changes behave as expected.

## What Kinds of Batch Changes This Demo Shows

- **Physics upgrades** — e.g. changing `gravity`, `jumpmod_v2` in `Source/settings/math.js` and `Source/settings/objects.js`
- **Enemy AI changes** — e.g. extending the Hard Mode mod in `Source/settings/mods.js`
- **Visual/graphics upgrades** — e.g. enabling and enhancing the Gradient Skies mod in `Source/settings/mods.js`
- **Whole-system gameplay changes** — modifications that affect all 32 levels simultaneously via the core engine or settings files

## Key Files

| File | Description |
|---|---|
| `Source/FullScreenMario.js` | Core game engine. All game logic lives here. |
| `Source/index.html` | Game entry point. Loads all game modules. |
| `Source/settings/math.js` | Physics constants (e.g. `jumpmod_v2`, `gravity`). |
| `Source/settings/objects.js` | Object/character definitions and movement constants (e.g. `walkspeed`, `maxspeed`). |
| `Source/settings/mods.js` | Game modification system (e.g. Hard Mode, Gradient Skies, Palette Swap, High Speed, Invincibility mods). |
| `Source/settings/maps.js` | Level/area definitions for all 32 levels. |
| `DASHBOARD_README.md` | (formerly README.md) Documentation for the dashboard UI. |

## Running Locally

### Prerequisites

- Node.js (v14 or higher)
- npm

### Setup

```bash
git clone <repository-url>
cd dev-mario
npm install
npm start
```

### URLs

1. **Game (primary):** http://localhost:8000/index.html
2. **Dashboard (secondary):** http://localhost:8000/dashboard.html

## Project Origins

Built on top of [FullScreenMario](https://github.com/FullScreenShenanigans/FullScreenMario) by Josh Goldberg — an HTML5 remake of the original Super Mario Brothers.

## License

MIT — See LICENSE file for details.

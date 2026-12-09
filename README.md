# Bharat Rail Simulator

A browser-based 3D train-driving simulator inspired by Indian Railways. Drive
electric locomotives, manage realistic train controls, and travel across
condensed routes built with React, Three.js, and React Three Fiber.

This is an independent hobby project and is not affiliated with or endorsed by
Indian Railways or the Ministry of Railways. Routes are game approximations,
not exact geographic recreations.

## Screenshots

| Route selection | Driver's cab |
| --- | --- |
| ![Route selection screen](docs/screenshots/title-screen.png) | ![Driver's cab and HUD](docs/screenshots/cab-view.png) |

## Features

- Six curated routes: Delhi Mainline, Bhor Ghat, Konkan Railway, Pamban Bridge,
  Gatimaan Corridor, and Bengal Suburban.
- Bharat Network mode for planning trips between available city hubs.
- Multiple locomotives and passenger/freight consists.
- Train handling with traction, regenerative and air braking, reverser, brake
  pipe, wheel slip, and emergency braking.
- Signals, speed restrictions, SPAD rules, Kavach train protection, and driver
  vigilance.
- Cab, coach, exterior, trackside, chase, and drone cameras, plus photo mode.
- Changing weather and lighting, railway ambience, station announcements, a
  driver school, journey scoring, and local driving records.

Routes and simulation details are documented under [`web/docs`](web/docs/).

## Run the Web Game

Requires Node.js 20 or newer and a modern browser with WebGL.

```bash
cd web
npm ci
npm run dev
```

Open the local URL printed by Vite. To run the simulation tests or create a
production build:

```bash
npm test
npm run build
npm run preview
```

## Controls

| Key | Action |
| --- | --- |
| `W` / `Up` | Increase traction |
| `S` / `Down` | Reduce traction, then regenerative brake |
| `Space` / `X` | Apply / release the A9 brake |
| `E` | Emergency brake |
| `F` | Change reverser while stopped |
| `H` | Sound horn |
| `C` or `1`-`6` | Change camera |
| `7` / `9` | Drone / chase camera |
| `Tab` | Open camera picker |
| `Esc` | Pause |
| `P` | Photo mode |
| `R` | Restart journey |

The title screen's **How to play** panel lists all controls and driving
instructions.

## Mobile Port

[`mobile/`](mobile/) contains a Unity 6 port of the simulation and native UI.
It is source code, not a prebuilt Android or iOS release; Unity Editor setup is
required. See [`mobile/README.md`](mobile/README.md) for its current status and
setup steps.

## Repository Layout

```text
web/       React + Vite browser game and its tests
mobile/    Unity/C# mobile port source
shared/    Shared network data, configuration, and simulation test cases
scripts/   Shared-data synchronization helpers
docs/      Screenshots and project documentation
```

## Assets and Credits

Third-party model, sound, and other asset sources and license notes are listed
in [`web/docs/ASSET_CREDITS.md`](web/docs/ASSET_CREDITS.md). License notices
shipped with individual assets are kept alongside those assets.

The separately licensed station-building model is intentionally not included
in this public source repository. The game has a procedural station-building
fallback when that optional local asset is absent.

## Description

Browser-based Indian Railways train simulator built with React, Three.js, and
Vite. Drive across six routes or plan a trip in Bharat Network mode.

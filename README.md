# Roadster Thruster Arena — fan prototype

An unofficial, fan-made 3D driving/stunt prototype built to explore one product question: *what would a game feel like if a sports car had cold-gas thrusters you could fire mid-air?* It is a weekend-style visual experiment, not a simulator of any real vehicle and not a PM case study.

**Status:** Prototype code only. **No live demo is linked from this repo** — run it locally (below). Physics, speeds, and thruster behaviour are invented for feel, not measured or modelled on a real car.

## What it is / why / how

- **What:** A Three.js arena where you drive, boost, hover-lift on underbody thrusters, do flips, and chase stunt rings/tokens.
- **Why:** To test whether thruster controls are understandable and fun within the first minute, and to practise shipping a real-time 3D interaction.
- **How:** React + Vite front end, Three.js scene/physics in `src/game/` (environment, vehicle model, physics, particles, camera, audio), HUD/controls in `src/components/`.

## Controls

| Input | Action |
|---|---|
| W / ↑ | Throttle |
| S / ↓ | Brake / reverse |
| A / D | Steering (in air: thruster gimbal / turns) |
| Shift | Rear boost thruster |
| Space | Vertical hover lift (also skips intro) |
| W / S in air | Somersaults / backflips |
| R | Reset arena |
| On-screen dock | Touch/mouse equivalents for drive, boost, and lift |

Keyboard-first; mobile and accessibility support are limited and unverified.

## Honest limitations

- No tests, no analytics, no users claimed, no performance benchmark.
- Unused server/Gemini dependencies remain from the AI Studio export scaffold; the game itself runs client-side.
- Vehicle likeness is stylised, not an accurate model.

## Trademark disclaimer

Unofficial fan prototype for personal/educational use. Not affiliated with, endorsed by, or sponsored by Tesla, Inc. or SpaceX. "Tesla", "Roadster", and "SpaceX" are trademarks of their respective owners; any reference here is nominative and descriptive only. The MIT license in this repo covers only the original code written for this prototype.

## Run locally

Requires Node.js.

```bash
npm install
npm run dev
```

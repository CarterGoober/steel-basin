# STEEL BASIN

**Built to bend. Made to survive.**

STEEL BASIN is a single-file, offline-capable 3D demolition derby game. Build a contender, enter the arena, and try to be the last vehicle still running.

## Play

Download [index.html](index.html) and open it in a modern browser. No installation, server, external libraries, or asset downloads are required. WebGL is recommended; a Canvas 2D renderer is available as a fallback. For lower-powered devices, choose **Low** in Settings.

## Features

- Four vehicles and three derby modes, plus a free-drive damage laboratory.
- Hybrid rigid-body and deformable node-beam simulation, with 425–625 nodes per vehicle.
- Persistent dents, scratches, detachable parts, loose hinges, and mechanical wheel damage.
- Independent suspension, burnouts, rollovers, and CPU drivers.
- JBeam-inspired structural inspection, elimination rules, spectator mode, and results.
- Four graphics presets and optional cinematic lobby.

## Controls

| Key | Action |
| --- | --- |
| WASD / arrow keys | Drive and steer |
| Space | Handbrake |
| W + Space | Low-speed burnout |
| C | Cycle camera |
| B | Structural frame overlay |
| J | Structural inspector |
| G | Toggle ghost body in inspector |
| Mouse drag / scroll | Orbit / zoom in inspector |
| P | Graphics settings |
| M | Toggle sound |
| Escape | Return to garage (or close settings) |

## Hosting on GitHub Pages

In Settings > Pages, choose **Deploy from a branch**, then **main** and **/ (root)**. The game does not require a build step. Once deployed, the expected URL is https://cartergoober.github.io/steel-basin/.

## Build 12 changes

- Reworked garage branding, telemetry HUD, event timer, wheel indicators, settings, inspector and results screen.
- Replaced emoji-style controls with text and CSS indicators.
- Added a favicon, visible keyboard focus, responsive layouts and selected-state accessibility labels.
- Retained the V11 gameplay and physics logic.

## Known limitations

- The structural solver is a simplified hybrid, not a full independent-node simulation comparable to BeamNG.drive.
- Build 12 was tested in headless Chromium with the Canvas fallback. WebGL and performance on physical Chromebooks were not verified in this build.

## License

No license is included. The repository owner should choose and add a license before inviting redistribution or contributions.

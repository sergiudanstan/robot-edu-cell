# Robot Educational Cell

[![CI](https://github.com/sergiudanstan/robot-edu-cell/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/robot-edu-cell/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/robot-edu-cell/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/robot-edu-cell/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/robot-edu-cell/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/robot-edu-cell)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An LR Mate 200iD/4S picks ten nylon cylinders from one Solitaire triangle and places them in the other. The page shows the program listing, the I/O lamps, the joint state and the view from the ceiling camera.

**[Launch the interactive twin](https://sergiudanstan.github.io/robot-edu-cell/)** · [Releases](https://github.com/sergiudanstan/robot-edu-cell/releases)

> Educational browser simulation. Not a real robot controller, an industrial commissioning tool, or a validated safety system.

## Learning objectives

- Follow a complete simulated pick-and-place cycle and its corresponding program steps.
- Compare joint positions, TCP coordinates and I/O states as the program advances.
- Explore the cell from different viewpoints and the virtual ceiling camera.
- Use the simulated manual mode and report as a teaching aid, not instructions for operating physical equipment.

## Architecture

```mermaid
flowchart LR
  A[Program and state] --> B[Kinematic model]
  B --> C[Three.js scene]
  A --> D[Program listing and I/O]
  B --> E[Joint state and TCP]
  C --> F[Camera views]
```


FANUC, LR Mate, R-30iB, iPendant and iRVision are trademarks of FANUC Corporation; these names are used descriptively. This is an independent educational project, not affiliated with or endorsed by FANUC.

The arm meshes are the ROS-Industrial visual meshes for the LR Mate 200iD/4S (`assets/lrmate200id4s.glb`), copyright 2012–2015 TU Delft Robotics Institute, BSD-3-Clause. The licence text is `assets/LICENSE-ros-industrial.txt`. The kinematic chain is the vendored macro `assets/lrmate200id4s.urdf.xacro` from `ros-industrial/fanuc`.

Cell dimensions are estimated from photographs. The silver frame is 1100 mm wide and 940 mm deep, shifted back so the home pose stays clear of the rear panel. A 750 mm depth could not. Castor diameter is 75 mm, which is short of the gap under the posts; that height is an estimate.

The modeled cycle lasts 24.0 s. Its computed minimum capsule clearance is 28.3 mm, between the forearm and rear panel at 0.9 s. These values apply to the simulation model only and do not certify physical equipment.

## Quick start

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. A WebGL-capable browser and network access to the pinned Three.js CDN are required; Google Fonts are also loaded externally.

| Area | Contents |
|---|---|
| `src/page.html` | Page template and UI |
| `src/js/` | Simulation, rendering and interaction modules |
| `assets/` | Licensed model and URDF reference |
| `tools/build.mjs` | Reproducible HTML generation |
| `tests/` | Logic, geometry and browser checks |

Edit the sources, then run `node tools/build.mjs`.

## Checks

- `node tests/run.mjs` checks the cycle logic.
- `node tests/robot_geometry.mjs` checks the LR Mate link frames, the 330 / 260 / 20 / 290 / 70 mm spans, and the URDF chain against `fk`. It reads `assets/lrmate200id4s.urdf.xacro`.

Both checks must exit 0. Run `node tests/run.mjs --perturb`, `node tests/run.mjs --perturb2` and `node tests/robot_geometry.mjs --perturb` separately; each must exit 1. Exit 2 indicates an incomplete check. The geometry test loads Three.js 0.186.1 from jsDelivr in memory and requires network access. It checks link frames, bounding envelopes and FK, not exact surface equivalence or physical safety.

## Local captures

The optional scripts in `tools/` generate screenshots and recordings locally. Captures are excluded from Git and must be regenerated after visual changes. Review the scripts' output settings before use.

## Development

`index.html` is generated from `src/`; CI fails if the committed copy differs from a fresh `node tools/build.mjs`. `npm ci && npm test` runs the logic tests and the headless smoke test (needs Google Chrome). The smoke test also exercises pause/resume, view selection, the I/O panel and speed control. See [CONTRIBUTING.md](CONTRIBUTING.md) for branches and releases, [SECURITY.md](SECURITY.md) for reporting vulnerabilities, and [CHANGELOG.md](CHANGELOG.md) for history.

## License and credits

Source: [MIT](LICENSE). For third-party meshes, trademarks and dependencies, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

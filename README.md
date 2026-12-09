
---

### 2. `README.md` para sa `mechDial` (Mechanical, Electrical & Industrial Tech)

```markdown
# HandleVault · `mechDial`

![HandleVault mechDial Hero Banner](assets/mechdial.svg)

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-0f766e?style=for-the-badge&logo=github)](https://handlevault-official.github.io/mechDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1d4ed8?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Mechanical, Electrical & Industrial Tech** — plan and pace preventive maintenance (PM) cycles, parts & tool checks, calibration & test runs, and uptime milestones from a single local-first interface.

## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/mechDial/](https://handlevault-official.github.io/mechDial/)
- **Favicon (`favicon.svg`):** [https://handlevault-official.github.io/mechDial/favicon.svg](https://handlevault-official.github.io/mechDial/favicon.svg)
- **Icon `152x152`:** [https://handlevault-official.github.io/mechDial/icon-152.png](https://handlevault-official.github.io/mechDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/mechDial/icon-192.png](https://handlevault-official.github.io/mechDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/mechDial/icon-512.png](https://handlevault-official.github.io/mechDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/mechDial/manifest.json](https://handlevault-official.github.io/mechDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## Table of Contents

- [How the Double-Wheel Dial Works](#how-the-double-wheel-dial-works)
- [Workflow Modes & Checkpoint Profiles](#workflow-modes--checkpoint-profiles)
- [Key Capabilities](#key-capabilities)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License & Support](#license--support)

---

## How the Double-Wheel Dial Works

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target maintenance or uptime date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to flex your **Outage & Lead-Time Buffer** (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active technical mode, anchor date, and ISO readout; tap the hub to step forward `+1` day.
4. **Copyable Maintenance & Reliability Brief** — Formats dated checkpoints into a ready-to-paste summary for PM schedules, shift logs, work orders, or reliability reviews.

---

## Workflow Modes & Checkpoint Profiles

| Mode | Pacing Focus | Computed Checkpoints |
| :--- | :--- | :--- |
| **01 PM Cycle** | LOTO permits, shutdown prep & core servicing | Permit & LOTO Prep · Bay & Utility Pre-Check · Core PM Execution · PM Completion Target |
| **02 Parts & Tools** | Spares BOM, vendor lead times & calibrated test gear | Spares & BOM Audit · Vendor & Stock Pull · Calibrated Tool Check · Parts & Tool Ready |
| **03 Calibration & Test** | Zero/span calibration, continuity/IR & loaded test runs | Sensor & Relay Cal · Continuity & IR / I/O · Loaded / Functional Run · Test Sign-Off Target |
| **04 Uptime Milestone** | Commissioning, runtime tracking & MTBF/SLA checks | Commission & Handover · Uptime Window Start · Telemetry & Fault Audit · Uptime Milestone |

---

## Key Capabilities

- **Zero-Backend, Local-First:** All state, dial positions, buffer offsets, and preferences stay local in your browser (`localStorage` under `handlevault_mechdial_v1`).
- **Self-Contained Static App:** `index.html` runs directly in modern browsers or over GitHub Pages with no Node.js or build step required.
- **PWA & Favicon Ready:** Includes `favicon.svg`, `manifest.json`, and app icons (`152x152`, `192x192`, `512x512`) for shop-floor tablets and home-screen installation.

---

## Quick Start

### Option 1: Open Live on GitHub Pages
Open [https://handlevault-official.github.io/mechDial/](https://handlevault-official.github.io/mechDial/) in any modern browser and optionally install it via your browser's **Install / Add to Home Screen** option.

### Option 2: Direct Local Browser Open
Clone or download this repository and open `index.html` directly in your browser.

```bash
git clone [https://github.com/handlevault-official/mechDial.git](https://github.com/handlevault-official/mechDial.git)
cd mechDial

## 🗂️ Project Structure

mechDial/
├── .github/
│   ├── FUNDING.yml                  # Ko-fi funding configuration (handlevaultofficial)
│   └── workflows/
│       └── static.yml               # GitHub Actions Static HTML deployment workflow
├── assets/
│   └── mechdial.svg                 # Hero banner graphic (all-lowercase filename)
├── .gitignore                       # Minimal OS and editor ignore rules
├── .nojekyll                        # Serves static files on GitHub Pages without Jekyll
├── favicon.svg                      # Vector browser tab favicon
├── icon-152.png                     # PWA icon (152x152)
├── icon-192.png                     # PWA icon (192x192)
├── icon-512.png                     # PWA icon (512x512)
├── index.html                       # Self-contained mechDial application
├── LICENSE                          # MIT License
├── manifest.json                    # Web App Manifest configuration
└── README.md                        # Project documentation

Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
Hero banner not showing in README: Confirm the file inside assets/ is named mechdial.svg (all lowercase) and contains valid static SVG markup without <script> or <foreignObject> tags.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: Support HandleVault tools on Ko-fi (see also .github/FUNDING.yml).

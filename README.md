<div align="center">

<img src="public/icon.png" alt="Noto Logo" width="120" height="120" />

# NOTO

### Offline-First Digital Handwriting & B2B Study Operating Environment
*Zero-latency Canvas 2D ink physics · Apple-style Split View · Native iPadOS, Desktop & ARM64 Kiosk*

[![Electron](https://img.shields.io/badge/Electron-v41+-47848F?style=flat-square&logo=electron&logoColor=white)](package.json)
[![Capacitor](https://img.shields.io/badge/Capacitor-v8_iOS_%2F_Android-119EFF?style=flat-square&logo=capacitor&logoColor=white)](capacitor.config.json)
[![Canvas 2D](https://img.shields.io/badge/Canvas_2D-120Hz%2F240Hz_O(1)_Ink-E34F26?style=flat-square&logo=html5&logoColor=white)](public/page.html)
[![Storage](https://img.shields.io/badge/Storage-IndexedDB_Offline--First-10B981?style=flat-square)](public/js/renderer.js)
[![Target](https://img.shields.io/badge/Hardware-iPadOS_|_ARM64_Linux_Kiosk_|_macOS-111111?style=flat-square)](main.js)

</div>

---

## Why NOTO? (Product & Market Thesis)

Students and coaching institutes lose focus on general-purpose tablets cluttered with notifications, cloud lock-in, and recurring SaaS costs. At the same time, purpose-built e-note hardware either locks institutions into closed ecosystems or struggles with laggy web canvases.

**NOTO** is a self-contained, offline-first study and handwriting environment built from first principles without heavy frontend frameworks. A single high-performance core runs natively across **iPadOS (Capacitor + WKWebView)**, **Desktop (Electron)**, and **dedicated Linux ARM64 study kiosks (Radxa CM3 / Raspberry Pi)** — with **zero cloud dependency** and **zero per-seat backend cost**.

---

## Product Capabilities

| Capability | Details |
|---|---|
| **Pro-Grade Ink Engine** | Dual-layer Canvas 2D renderer with velocity-sensitive width physics, adaptive EMA smoothing, needle lift-off tapering, palm rejection, and Apple Pencil priority. |
| **Apple-Style Split View** | Side-by-side Study Material reader & live notebook canvas with draggable split resizer, responsive canvas re-scaling, and on-demand page caching. |
| **B2B Custom Study Material** | PIN-gated Institute Admin manager for uploading, organizing, and distributing multi-page subject materials offline. |
| **Pro Exam Center** | Timed exam environment with page locking, answer sheet canvas, and hand-drawn candidate signature pad. |
| **Deep Work & Habits** | Built-in Pomodoro focus timer, XP/streak celebration states, focus mode, and a structured student habit tracker. |
| **Offline Portability** | Full `NotoDB_v2` IndexedDB persistence plus `.notobackup` export/import and automatic `~/Noto_Sync` USB/MTP folder sync on Electron. |

<div align="center">
  <img src="assets/ui_mockup_grades.png" alt="NOTO Glassmorphic Workspace Preview" width="88%" />
</div>

---

## Engineering Highlights

* **$O(1)$ Incremental Active-Stroke Rendering:** Eliminates $O(N^2)$ frame-redraw bottlenecks during fast writing on 120Hz/240Hz displays by rendering active strokes incrementally on an isolated desynchronized overlay canvas (`#actC`) before committing to the supersampled drawing layer (`#dwC`).
* **Velocity-Driven Ink Physics & Sub-Pixel Tapering:** Models natural pen flow using a sigmoid velocity-to-width drag curve, speed-adaptive centripetal EMA filtering ($\alpha \in \{0.28, 0.45\}$), and lift-off needle tapering so strokes feel crisp at any zoom level.
* **Native WebKit & iPadOS Hardware Tuning:** Built directly for WKWebView quirks — palm rejection (`pointerType === 'pen'` priority), `{ passive: false }` canvas touch control, portrait/landscape toolbar adaptation with iOS safe-area insets, and modern `UIScene` lifecycle integration (`SceneDelegate`) for iPadOS 27+ SDK compliance.
* **Lazy Material Streaming from IndexedDB:** Stores multi-page study materials in `NotoDB_v2` with per-page on-demand loading, in-memory page caching, background next-page prefetch, and shimmer loading states to keep memory footprints low on embedded tablets.
* **Process-Isolated Electron & Linux Hardware Bridge:** Exposes a strict `contextBridge` API (`window.notoOS`) with `contextIsolation: true` and `nodeIntegration: false` for native file dialogs, USB MTP auto-sync, `--kiosk` full-screen locking, and direct Linux `/sys/class/power_supply/battery` telemetry.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Platforms["Target Runtimes"]
        IPAD["iPadOS / iOS (Capacitor 8 + UIScene WKWebView)"]
        ELEC["Desktop & Linux ARM64 Kiosk (Electron 41 --kiosk)"]
        WEB["Browser / Local Dev Server"]
    end

    subgraph Engine["Renderer & Canvas 2D Core (Pure ES2023)"]
        UI["Glassmorphic Multi-View UI (Grades, Subjects, Habits, Exam Center)"]
        SPLIT["Apple-Style Split View & Resizer"]
        INK["Ink Physics Pipeline (Drag Curve + Adaptive EMA + Taper)"]
        CANVAS["Dual-Layer Canvas (#bgC, #dwC, desynchronized #actC)"]
        UI --> SPLIT --> CANVAS
        INK --> CANVAS
    end

    subgraph Data["Offline-First Persistence & Native Bridge"]
        IDB[("IndexedDB (NotoDB_v2): Grades, Pages, Lazy Study Materials")]
        IPC["contextBridge (window.notoOS)"]
        FS["Backup Export/Import (.notobackup) + ~/Noto_Sync + Linux Sysfs"]
        UI <--> IDB
        CANVAS --> IDB
        UI <--> IPC <--> FS
    end

    IPAD --> Engine
    ELEC --> Engine
    WEB --> Engine
```

### Ink Physics Pipeline

1. **Speed-to-Width Sigmoid Flow Model** — slows down to deposit fuller ink and thins dynamically during rapid strokes:
   $$\text{Width}(v) = W_{\text{base}} \times \left( 1.35 - 0.70 \cdot \frac{v}{v + 1.6} \right)$$
2. **Adaptive Centripetal EMA Smoothing** — suppresses hand jitter without introducing lag:
   $$w_k = (1 - \alpha) \cdot w_{k-1} + \alpha \cdot w_{\text{target}}, \quad \alpha = \begin{cases} 0.45 & v > 2.5\text{ px/ms} \\ 0.28 & v \le 2.5\text{ px/ms} \end{cases}$$
3. **Lift-Off Needle Tapering** — tapers the trailing points on fast pen lifts:
   $$w_k = \max\left(0.6,\; w_k \cdot \left[\frac{k}{N + 1}\right]^{0.65}\right)$$

---

## Tech Stack

| Layer | Implementation |
|---|---|
| **UI & Canvas** | Vanilla ES2023 JavaScript, CSS3 Custom Design Tokens (`paper-glass.css`, `noto.css`), Dual-Layer HTML5 Canvas 2D |
| **Desktop & Kiosk** | Electron (`^41.0.3`), `electron-builder` (`^26.0.0`) targeting `.deb` ARM64 (Radxa CM3 / RPi) and `.dmg` macOS |
| **Mobile / Tablet** | Capacitor 8 (`@capacitor/cli`, `@capacitor/ios`), Swift `SceneDelegate` + `WKWebView`, Android Gradle project |
| **Storage & Sync** | Offline-first IndexedDB (`NotoDB_v2`), `.notobackup` portable JSON archives, Electron `~/Noto_Sync` MTP directory |

---

## Repository Structure

```text
noto/
├── main.js                   # Electron main process (kiosk mode, IPC, Linux sysfs battery, ~/Noto_Sync)
├── preload.js                # Sandboxed contextBridge exposing window.notoOS
├── capacitor.config.json       # Capacitor app configuration (com.noto.app -> public/)
├── package.json              # Electron, Capacitor, and ARM64/macOS packaging targets
├── ios/                      # Native Xcode / Capacitor SPM iOS & iPadOS project (with SceneDelegate)
├── android/                  # Native Capacitor Android project
├── docs/                     # Build guides & visual screenshots
└── public/                   # Core web application bundle
    ├── index.html            # Entrypoint & navigation shell
    ├── grade.html            # Grade hierarchy management
    ├── subject.html          # Subject workspace & study material indicators
    ├── notebook.html         # Notebook library & cover previews
    ├── page.html             # Canvas 2D drawing engine, Split View, Pomodoro, Ruler & Lasso
    ├── exam-center.html      # Timed exam simulator & signature pad
    ├── habits.html           # Habit tracker & daily productivity dashboard
    ├── settings.html         # Admin PIN, B2B study material uploader, backup/restore & telemetry
    ├── paper-glass.css       # Tactile glassmorphic design system
    └── js/
        ├── renderer.js       # IndexedDB engine (NotoDB_v2), migrations, modals & native touch behavior
        └── keyboard.js       # Custom touch-first virtual keyboard
```

---

## Quick Start

```bash
# Install dependencies
npm install

# Run Electron desktop app
npm start

# Run full-screen B2B Kiosk mode
npm run start:kiosk

# Build Linux ARM64 (.deb for Radxa CM3 / Raspberry Pi) or macOS (.dmg)
npm run build:radxa
npm run build:mac

# Sync web app into Capacitor iOS project & open Xcode
npx cap sync ios
npx cap open ios

# Or serve locally for browser / iPad Safari testing
cd public && python3 server.py
```

---

<div align="center">

**Built by Samved Kokil**

</div>

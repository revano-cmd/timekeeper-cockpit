<div align="center">

<img src="./icon.svg" alt="Timekeeper Cockpit Icon" width="76" height="76" />

# Timekeeper Cockpit

**Precision live-event timer, drift-recovery console, and dual-monitor stage display built for showcallers, MCs, and production crews.**

![Offline-First PWA](https://img.shields.io/badge/PWA-Offline_First-111113?style=flat-square)
![Zero Runtime CDN](https://img.shields.io/badge/Dependencies-0_External_CDNs-15803D?style=flat-square)
![Dual-Monitor Sync](https://img.shields.io/badge/Stage-Dual_Monitor-B45309?style=flat-square)
![Single-HTML Portable](https://img.shields.io/badge/Export-Single_HTML-0369A1?style=flat-square)
![Live on Vercel](https://img.shields.io/badge/Deploy-Vercel_Static-000000?style=flat-square)

<h3>
  <a href="https://timekeeper-cockpit.vercel.app">Open Live Demo &rarr; timekeeper-cockpit.vercel.app</a>
</h3>

</div>

![Timekeeper Cockpit Overview](./assets/hero-showcase.png)

---

## Why Timekeeper Cockpit?

| Operational Advantage | What It Solves Live On Stage |
| :--- | :--- |
| **Overtime keeps counting cleanly** | Never stops blindly at `00:00`. Overruns transition smoothly into negative overtime counters with high-visibility color and border cues so operators always see exact accumulated slip. |
| **On-the-fly extension & drift recovery** | Nudge segments with the **Canvas Roller** down to second precision, tap `-5m / -1m / +1m / +5m`, or solve delays across downstream items using **Absorb Buffer**, **Fit Hard-Stop**, and **Ripple Shift**, assisted by on-device EMA pacing forecasts. |
| **100% offline PWA & single-file export** | Zero external runtime CDNs and zero backend dependency. Works inside zero-signal venues via Service Worker cache (`sw.js`) or exports into **one self-contained `.html` file** carrying the active rundown. |
| **Zero-clipping across every screen** | A 3-tier fluid architecture gives tall monitors a zero-scroll cockpit, compact laptops smooth vertical page scroll without losing widgets, and mobile/tablet users touch-first navigation in portrait and landscape. |

---

## Visual Tour & Core Capabilities

### 1. Dual-Mode Bento Cockpit & Resizable Split-Grid
![Desktop Bento Cockpit](./assets/preview-cockpit.png)

The main operator workspace combines a dual-style hero card (**Poster** with a full-perimeter progress ring and **Chrono** with a 60-tick radial dial), a tactile **Dynamic Canvas Timer Roller** with procedural Web Audio click feedback, a **Drift Recovery & ML Pacing** card, **Stage Cues & Signals**, dual **Liquid Glass Timer & Stopwatch** widgets with recorded lap history, and an inline-editable **Rundown** timeline. Desktop splitters let operators drag-resize column ratios with `50%` magnetic detents, keyboard arrow support, double-click reset, and `localStorage` persistence.

---

### 2. Three Adaptive Themes Across Dark & Light Modes
![Three Adaptive Themes in Dark and Light Modes](./assets/preview-themes.png)

Switch seamlessly between **Monochrome**, **Editorial Coral**, and **Studio Amber** in Dark or Light mode. Accent colors, dial contrast, progress rings, and `<meta name="theme-color">` update instantaneously to match dark control booths or daylight halls.

---

### 3. Fullscreen Stage Display & Dual-Monitor HDMI (`?mode=stage`)
![Fullscreen Stage Display with Chrono Dial and Mazda Kodo Aura](./assets/preview-stage.png)

Project a distraction-free speaker view featuring **Chrono**, **Poster**, or **Horizon** styles selectable directly from the HUD under any condition (standalone OS fullscreen or paired external monitor). Operators can toggle **Monitor 2 (ON / OFF)** at any time, send crisp plain-text stage cues, and trigger a calm 5-second **Mazda Kodo Aura** perimeter pulse over `BroadcastChannel` (`?mode=stage`).

---

### 4. 5-Stage Smart Importer, Post-Event Analytics & Offline QR Sync
![5-Stage Importer, Post-Event Recap, and QR Sync](./assets/preview-import-recap.png)

- **5-Stage Importer:** Drag-and-drop or paste multi-sheet `.xlsx` workbooks (including yellow highlight detection for *Fixed* segments, `<mergeCells>`, and formula cells), `;`/`,` CSV/TSV files with UTF-8 BOM, messy chat/WhatsApp rundowns, plus automatic **Column Mapping Memory** for custom table headers.
- **Post-Event Recap & Analytics:** Evaluates overall on-time accuracy score (`0-100%`), planned vs. actual variance bars per segment, top overrun and time-saved highlights, one-click WhatsApp summary copy, UTF-8 BOM CSV export, and clean `@media print` PDF reports.
- **Zero-Server `#sync` Link & Pure-JS QR:** Compresses schedules with `deflate-raw` into `#sync=...` URLs and renders a scannable ISO/IEC 18004 SVG QR code entirely client-side with zero external API calls.

---

### 5. Cross-OS Portrait, Landscape & Compact Device Polish
![Mobile Portrait and Landscape Responsive Layouts](./assets/preview-mobile.png)

On phones and tablets, Mode B activates a sticky top bar, a **Sticky Mini-Timer** strip when scrolling down the rundown, a scrollable quick-utility bar, unified bottom tabs (`Jadwal`, `Pesan`, `Kendali`, `Widget`), **S / M / L** widget density toggles with touch-safe drag handles, and a 2-column landscape split layout with full animation fidelity.

---

## Quick Start

### 1. Open & Install Offline (PWA)
1. Visit **[https://timekeeper-cockpit.vercel.app](https://timekeeper-cockpit.vercel.app)** in Chrome, Edge, or Safari.
2. Click **Install App** in the desktop address bar, or use **Add to Home Screen** on iOS/iPadOS Safari and Android Chrome.
3. Once cached on first load, `sw.js` keeps every feature functional offline inside venues with zero Wi-Fi or cellular reception.

### 2. Import Any Schedule Instantly
Click **Impor** in the top bar and drop an `.xlsx`/`.csv`/`.tsv` file or paste directly using standard columns (`Start | End | Duration | Segment | PIC | Type | Notes`, compatible with Indonesian headers):

```text
Start | End | Duration | Segment | PIC | Type | Notes
```

Example 3-line chat/WhatsApp schedule ready to paste:

```text
1. 09:00 - 09:15 Doors Open & Registration (PIC: Hospitality) [Buffer]
2. 09:15 - 09:55 Main Keynote Address (PIC: Keynote Speaker) [Fixed]
3. 09:55 - 10:15 Panel Discussion & Q&A (PIC: Moderator) [Flexible]
```

### 3. Run Dual-Monitor Stage Display (`?mode=stage`)
1. Connect your laptop to a stage monitor, LED wall, or projector in *Extended Display* mode.
2. Launch **Monitor 2** from the `...` menu, Share modal, or Stage HUD (or open `https://timekeeper-cockpit.vercel.app/?mode=stage` directly on Display 2).
3. Drag the Monitor 2 window onto the external screen and control timers, styles (`Chrono / Poster / Horizon`), cues, and Mazda Kodo signals live from Monitor 1. Click **Monitor 2: Nyala** again at any time to close it cleanly.

---

## Architecture Highlights

- **Zero External Runtime Dependencies:** `index.html` ships with custom ZIP/XML `.xlsx` parsing, pure-JS ISO/IEC 18004 QR matrix + Reed-Solomon error correction, Web Audio synthesizer cues, SVG dials, and CSS Bento grid styling in one self-contained page.
- **On-Device ML Pacing:** Tracks segment completion pace ratios via weighted Exponential Moving Average (`alpha = 0.45`) and category history in `SafeStorage` to forecast realistic event finish times without altering deterministic countdowns.
- **Resilient State & Portability:** Automatic multi-event workspace switching (`tk_workspaces_v1`), Screen Wake Lock protection during active timers/stage mode, background-tab drift resync on `visibilitychange`/`pageshow`, and standalone single-HTML file export (`buildSelfContainedHtmlString`).

---

## Keyboard Shortcuts

<details>
<summary>Expand operator keyboard shortcuts reference</summary>

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause active timer |
| `ArrowRight` / `ArrowLeft` | Jump to next / previous segment |
| `+` / `-` | Add / subtract `1` minute on active segment |
| `F` / `Esc` | Open / exit Fullscreen Stage display |
| `P` | Trigger 5-second attention aura pulse *(while Stage Mode is open)* |
| `V` | Cycle **Chrono / Poster / Horizon** style *(while Stage Mode is open)* |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / Redo schedule change |
| `?` | Toggle Keyboard Shortcuts modal |

</details>

---

## Repository Structure

```text
timekeeper-cockpit/
├── index.html        # Self-contained cockpit, stage view, XLSX importer, QR, ML pacing & CSS/JS
├── manifest.json     # Standalone PWA Web App Manifest
├── sw.js             # Offline-first cache & navigation fallback Service Worker
├── icon.svg          # 512x512 horological vector emblem
├── vercel.json       # Static caching & security response headers
├── .gitignore        # Excludes local workbooks & scratch QA scripts
├── README.md         # Documentation & visual showcase
└── assets/           # HiDPI live screenshots & studio showcase compositions
    ├── hero-showcase.png
    ├── preview-cockpit.png
    ├── preview-themes.png
    ├── preview-stage.png
    ├── preview-mobile.png
    └── preview-import-recap.png
```

---

<div align="center">
  <a href="https://timekeeper-cockpit.vercel.app">Live Deployment</a> ·
  <a href="https://github.com/revano-cmd/timekeeper-cockpit">GitHub Repository</a>
</div>

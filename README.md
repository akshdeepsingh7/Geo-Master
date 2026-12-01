# 🌍 Geo Master

An interactive, zero-build world geography & atlas quiz game built with **Leaflet.js** and **Esri ArcGIS** map tiles. Test your spatial precision across **500 curated cities** worldwide and in India through three distinct game modes.

**🎮 [Play Live Demo](https://geo-master.pages.dev/)**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-geo--master.pages.dev-10b981?logo=cloudflarepages&logoColor=white)](https://geo-master.pages.dev/)
[![Repository](https://img.shields.io/badge/GitHub-Geo--Master-0f172a?logo=github)](https://github.com/akshdeepsingh7/Geo-Master)
[![Cities](https://img.shields.io/badge/Cities-500-3b82f6)](#city-dataset)

---

## ✨ Features

### 🎮 Three Game Modes
- **Classic:** Given a city name, pinpoint its exact location on the interactive map.
- **Clue:** Solve a geographical or cultural riddle to identify and locate the target city.
- **Reverse:** Inspect a satellite map view and pick the matching city from 4 multiple-choice options.

### ⚙️ Flexible Expedition Settings
- **Regions:** Play **World** (all 500 cities) or focus exclusively on **India** (196 cities).
- **Difficulty Tiers:** Choose **Easy**, **Medium**, or **Hard**.
- **Custom Timer:** Pick from `5s`, `10s`, `15s`, `30s`, `60s`, or `∞ Zen` (untimed) using presets or the `0–60s` slider.
- **5-Round Expeditions:** Each game runs 5 rounds with live round progress dots, streak tracking, and an interactive post-round distance & accuracy breakdown.

### 🏆 Scoring, Ranks & Leaderboard
- **Distance-Based Scoring (Classic & Clue):** Up to **5,000 points** per round using exponential decay (`5000 × e^(-distance / 2000)`).
- **Speed Bonus (Reverse):** **5,000 base points** plus a time bonus for fast answers.
- **Expedition Ranks:** Earn titles based on your total score — *Pathfinder* (`6,000+`), *Expert Explorer* (`12,000+`), *Globe Trotter* (`17,500+`), and *Master Navigator* (`22,000+`).
- **Local Leaderboard:** Saves personal bests per mode, region, and difficulty in `localStorage`, complete with search/filtering, top & average stats, and **CSV export**.

### 🎨 Polished Map & UI
- **Light & Dark Themes:** Adaptive UI and matching Esri canvas/satellite tile layers.
- **Keyboard Shortcuts:**
  - `1`–`4` or `A`–`D` — Select an option in **Reverse** mode
  - `Enter` or `Space` — Advance from the round result modal
  - `Enter` — Save score in the name prompt
- **Offline `file://` Fallback:** If opened directly without a web server, an in-app file picker lets you load `cities.json` manually.

---

## 🗺️ City Dataset

All city data lives in [`cities.json`](cities.json) with `name`, `lat`, `lon`, `clue`, and optional `isIndian` fields:

| Difficulty | Total Cities | India | Global |
| :--- | :---: | :---: | :---: |
| **Easy** | 101 | 38 | 63 |
| **Medium** | 193 | 65 | 128 |
| **Hard** | 206 | 93 | 113 |
| **Total** | **500** | **196** | **304** |

---

## 🚀 Getting Started

No build step, package manager, or backend is required.

### 1. Clone the repository
```bash
git clone https://github.com/akshdeepsingh7/Geo-Master.git
cd Geo-Master
```

### 2. Serve locally
Because browsers restrict `fetch('./cities.json')` over `file://`, run any static HTTP server:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## 📁 Project Structure

```text
Geo-Master/
├── index.html    # Complete app (UI, styles, game logic, Leaflet map integration)
├── cities.json   # 500 curated global & Indian cities with coordinates and clues
└── README.md     # Project documentation
```

---

## 🛠️ Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — Zero-dependency single-page app
- **[Leaflet 1.9.4](https://leafletjs.com/)** — Interactive map rendering, markers, and distance lines
- **[Esri ArcGIS Tiles](https://www.esri.com/)** — Light/Dark base maps and World Imagery satellite tiles
- **[Google Fonts](https://fonts.google.com/)** — `Space Grotesk`, `Inter`, and `JetBrains Mono`

---

## 🤝 Contributing

Contributions are welcome! To add or refine cities:
1. Edit [`cities.json`](cities.json) following the existing schema:
   ```json
   { "name": "City Name", "lat": 0.0, "lon": 0.0, "clue": "Short non-spoiling clue", "isIndian": true }
   ```
   *(Omit `"isIndian": true` for non-Indian cities.)*
2. Ensure coordinates are accurate and clues do not contain the city's name.
3. Open a pull request on [GitHub](https://github.com/akshdeepsingh7/Geo-Master).

---

## 👤 Author

**Akshdeep Singh**  
GitHub: [@akshdeepsingh7](https://github.com/akshdeepsingh7)

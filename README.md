# ✦ Mood-Task AI — Aesthetic Edition

> **World's First Mood-Based Productivity App with DSA Visualization**

Built for **KK Wagh College of Engineering, Nashik — DSAI Branch**
Created by **Trupti (Divaa)** · 2026

---

## ✦ Overview

Mood-Task AI is a pastel-aesthetic, glassmorphism-styled productivity web app that matches your task list to your current energy level using AI-inspired sorting logic. It also visualizes core **Data Structures & Algorithms** concepts live in the browser — no backend, no framework, just pure HTML, CSS, and Vanilla JavaScript.

---

## 🌸 Screenshots

| Banner | Features | DSA Sort |
|--------|----------|----------|
| ![Banner](screenshots/banner-1920x1080.png) | ![Features](screenshots/features-1080x1080.png) | ![DSA Sort](screenshots/dsa-sort-1080x1350.png) |

| Mood Screen | Chart Screen | Task Screen |
|-------------|--------------|-------------|
| ![Mood](screenshots/mood-screen.png) | ![Chart](screenshots/chart-screen.png) | ![Tasks](screenshots/tasks-screen.png) |

---

## ✧ Features

| Feature | Description | DSA Concept | Time Complexity |
|---------|-------------|-------------|-----------------|
| **Mood Selector** | 3-state energy picker (🌙 Low / ☁️ Medium / ✨ High) | State Machine | O(1) |
| **AI Suggestions** | Context-aware messages based on mood + pending tasks | Conditional Logic | O(n) |
| **Mood Sort** | Instantly reorders tasks to match your energy | Custom Comparator Sort | O(n log n) |
| **Bubble Sort Visualizer** | Animated step-by-step bubble sort with glow highlights | Bubble Sort | O(n²) |
| **Energy Heatmap** | Line chart of task completions by hour | Hash Map + Chart.js | O(1) per log |
| **Task CRUD** | Add, complete, and persist tasks | Array of Objects | O(1) insert |
| **Break Oracle** | Alerts after 3 consecutive high-focus completions | Counter + Threshold | O(1) |
| **LocalStorage** | Full offline persistence across sessions | Key-Value Store | O(1) |

---

## 🎨 Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Lavender Mist | `#F3F0FF` | Background gradient start |
| Sakura Pink | `#FFE8F0` | Background gradient mid |
| Peach Cloud | `#FFF4ED` | Background gradient end |
| Mint Whisper | `#E8FFF4` | AI suggestion bg, mint accents |
| Lilac Dream | `#E6E6FA` | Card borders, form inputs |
| Lilac Purple | `#C5B4F0` | Primary accent, chart line |
| Sakura Rose | `#FFB7C5` | Secondary accent, points |
| Coral Glow | `#FFDAB9` | Medium energy badge |
| Dark Soft | `#5A5A6E` | Body text |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 (semantic) |
| Styling | CSS3 — Custom Properties, Glassmorphism, `backdrop-filter`, Flexbox |
| Logic | Vanilla JavaScript ES2022 (async/await, destructuring, optional chaining) |
| Charts | Chart.js v4 (CDN) |
| Fonts | Google Fonts — Playfair Display + Poppins |
| Storage | Web LocalStorage API |
| Hosting | Any static host — GitHub Pages, Vercel, Netlify |

---

## 🚀 Quick Start

1. **Clone / Download** this repository
2. Open `index.html` in any modern browser
3. No build step. No npm. No dependencies to install.

```bash
# Optional: serve locally
npx serve .
# or
python -m http.server 8000
```

---

## 📁 Project Structure

```
Divaas-Mood-Task-AI-Aesthetic/
├── index.html              # Main app (single file)
├── README.md               # This file
├── LICENSE                 # MIT License
├── screenshots/
│   ├── banner-1920x1080.png
│   ├── features-1080x1080.png
│   ├── dsa-sort-1080x1350.png
│   ├── mood-screen.png
│   ├── chart-screen.png
│   └── tasks-screen.png
├── assets/
│   └── demo-bubble-sort.gif
└── docs/
    └── DSA-CONCEPTS.md
```

---

## 📚 DSA Concepts Documented

See [`docs/DSA-CONCEPTS.md`](docs/DSA-CONCEPTS.md) for full implementations with Big-O analysis:

1. **Array of Objects** — Task data storage · O(1) access
2. **Custom Comparator Sort** — Mood-based ordering · O(n log n)
3. **Bubble Sort** — Animated visualizer · O(n²)
4. **Filter + Reduce** — Pending task analytics · O(n)
5. **Hash Map** — Energy log by hour · O(1)

---

## 🌸 About the Creator

Built with love for productivity, pastel aesthetics, and DSA by **Trupti** — a DSAI student at KK Wagh College of Engineering, Nashik. This project fuses personal productivity with Computer Science fundamentals to make learning feel beautiful.

---

*✦ Mood-Task AI — where your energy meets your ambition ⟡*

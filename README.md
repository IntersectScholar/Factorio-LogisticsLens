# Factorio‑LogisticsLens
**Real‑time visualization & optimization for your Factorio logistics network – Windows 10/11 only**

---

## 🚀 What is LogisticsLens?

Factorio‑LogisticsLens is a lightweight desktop utility that plugs into a running Factorio instance (via the official utility API) and draws an interactive overlay on top of the game window. It helps you:

* **See bottlenecks** – instantly spot conveyor, belt, and train overloads.
* **Measure throughput** – live statistics for each belt, hub, and station.
* **Suggest improvements** – AI‑driven layout tweaks to boost productivity.
* **Stay focused** – a non‑intrusive UI that can be toggled with a single hot‑key.

> **Note:** The utility works **exclusively on Windows 10 & 11**. macOS, Linux, and Steam Deck are not supported.

---

## 📦 Quick Start

| Action | Button |
|--------|--------|
| **Download the latest release** | <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download‑Latest%20Build-blue?style=for-the-badge&logo=windows" alt="Download"></a> |
| **Read the full installation guide** | <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Installation‑Guide-green?style=for-the-badge&logo=read-the-docs" alt="Installation Guide"></a> |
| **Report a bug / request a feature** | <a href="https://github.com/IntersectScholar/Factorio-LogisticsLens/issues" target="_blank"><img src="https://img.shields.io/badge/Issues‑Open%20Now-orange?style=for-the-badge&logo=github" alt="Issues"></a> |

---

## 🛠️ Features at a Glance

| Category | Details |
|----------|---------|
| **Live Overlay** | Transparent UI that follows the game window, no need to alt‑tab. |
| **Performance‑First** | Runs under 5 % CPU on a mid‑range PC; uses DirectX 11 for rendering. |
| **Customizable Views** | Choose from *Heatmap*, *Flow Arrows*, or *Numeric Counters*. |
| **AI‑Assisted Suggestions** | One‑click “Apply Optimisation” to re‑wire belts or re‑schedule trains. |
| **Export Reports** | CSV/JSON snapshots for post‑game analysis. |
| **Hot‑key Control** | Toggle overlay, switch modes, and capture screenshots without leaving the game. |

---

## 📚 How It Works

1. **utility handshake** – The companion Factorio utility (bundled with the installer) opens a local websocket.
2. **Data stream** – The utility streams entity states (belts, inserters, train schedules) to the Windows client.
3. **Rendering** – The client draws vector graphics on a transparent overlay window aligned with the game.
4. **Optimization engine** – Runs a lightweight heuristic algorithm in the background, updating suggestions in real time.

---

## 🖥️ System Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Windows 10 (1909) or Windows 11 |
| CPU | Dual‑core 2 GHz |
| RAM | 2 GB free |
| GPU | DirectX 11 compatible |
| Disk | < 100 MB for installation |
| Factorio version | 1.1.85 or later (utility automatically updates) |

---

## 🛡️ Security & Privacy

* **No telemetry** – All calculations stay on your machine; no data leaves the PC.
* **Open source** – The overlay code is fully available under the MIT license.
* **Sandboxed communication** – Websocket is bound to `127.0.0.1` and closed after each session.

---

## 🙋‍♀️ Contributing

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/awesome‑thing`).
3. Follow the coding style in `CONTRIBUTING.md`.
4. Submit a pull request with a clear description and screenshots (if UI changes).

---

## 📜 License

`Factorio-LogisticsLens` is released under the **MIT License** – see `LICENSE` for details.

---

## 🎉 Acknowledgments

* **Factorio** – for the inspiring sandbox and generous modding API.
* **IntersectScholar** – author and primary maintainer.
* Community testers who helped shape the overlay ergonomics.

---

*Ready to turn chaos into order?*
Grab the latest build above and give your factory the vision it deserves!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```
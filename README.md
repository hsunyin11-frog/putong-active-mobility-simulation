# Active Mobility Friction & Conflict Analysis — Putong Building

**Team 5 Palm Trees** (Yuko, Natalie, Naifsa, Hsun-Yin, Pei-Yu) — Transportation Engineering Final Project

This repository contains the standalone 2D browser microsimulation, technical methodology documentation, one-page teammate simulation guide, and final A1 poster visuals analyzing pedestrian–bicycle conflicts outside Putong Building.

---

## Live Interactive Simulation
- **Launch in Browser (GitHub Pages):** Open [`putong_simulation.html`](./putong_simulation.html) directly via GitHub Pages once deployed, or download and double-click `putong_simulation.html` locally in Chrome or Edge (no server or internet required).

---

## Repository Contents

| File / Folder | Description |
|---|---|
| [`putong_simulation.html`](./putong_simulation.html) | Standalone 2D Social-Force + deterministic TTC microsimulation comparing **BEFORE** (Baseline) vs. **AFTER** (**Paint-Only** / **Hybrid**) side-by-side, with live conflict heatmaps, compliance slider, and 20-seed paired Monte Carlo evaluation. |
| [`Teammate_OnePage_Guide.md`](./Teammate_OnePage_Guide.md) | One-page plain-English guide explaining how `putong_simulation.html` works (simulation loop, batch evaluation, and UI controls). |
| [`Simulation_Evaluation_Guide.md`](./Simulation_Evaluation_Guide.md) | Full methodology, calibration results, Step 4 findings, explicit `50% / 25% / 25%` weighted evaluation matrix, and Professor Q&A cheat sheet. |
| [`poster_visuals/`](./poster_visuals/) | High-resolution poster graphics (`survey_chart.png`, `conflict_map.png`, `solution_map.png`, and `sim_evaluation.png`). |

---

## Key Verified Results (20-Seed Paired Monte Carlo, Uniform Deterministic TTC)
- **Field Survey (`11/5` Sunny & `11/9` Rainy, 4 × 20-min peaks):** `1,680` pedestrians, `895` bicycles, `150` observed path disruptions (`109` evasive swerves; evening per-bike risk `2.5×` higher than midday).
- **Baseline Calibration:** `145.8` simulated vs. `150` observed (`−2.8%`, MAPE `11.0%`), naturally reproducing the rainy midday drop and evening risk spike without artificial threshold hacks.
- **Tactical Redesign (`6.0 m` ref. width: `10%` rack buffer / `40%` two-way bike lane / `35%` pedestrian strip / `15%` green waiting box + midday-only stanchions & YouBike yield buffer; est. ~NT$10k–15k):**
  - **Paint-Only:** `145.8 → 50.7` conflicts (`−65%`)
  - **Hybrid (Recommended):** `145.8 → 47.4` conflicts (`−67%` overall; **`−77%` to `−78%` at midday**; `−35%` even at `40%` student compliance)
  - **Weighted Evaluation Score (`50%` Safety / `25%` Convenience / `25%` Cost):** Hybrid **`4.25`** > Paint-Only `4.00` > Hard Curb `3.25` > Do Nothing `2.50`

---

## Key Poster Visuals
### Proposed Tactical Redesign (`AFTER`)
![Proposed Tactical Roadway Redesign](./poster_visuals/solution_map.png)

### Step 3 Cross-Section & Step 4 Simulation Evaluation
![Simulation Evaluation Summary](./poster_visuals/sim_evaluation.png)

# How `putong_simulation.html` Works — One-Page Guide for Teammates
**What it is:** A standalone 2D browser microsimulation (open directly in Chrome/Edge—no server or internet needed) that compares **BEFORE** vs. **AFTER** side-by-side and runs automated Monte Carlo evaluation.

---

## 1. The 4-Step Simulation Loop (What Happens Under the Hood)

### Step 1 — Generate Identical Traffic (Paired Random Seed)
- When a run starts, a deterministic random generator (`Mulberry32`) builds **one shared arrival schedule** from the selected 20-minute survey peak (`11/5` Sunny or `11/9` Rainy, Midday or Evening):
  - Exact pedestrian & bicycle counts, rain speed drop, midday lunch queue (`12–15` people), and concentrated 4–5 min evening bell-ring surges.
  - Mix of **through-cyclists**, **YouBike alley exits & entries**, **roadside bike-rack exits & entries**, and **Putong stair pedestrians**.
- Both **BEFORE** (left canvas) and **AFTER** (right canvas) receive the **exact same arrivals, speeds, turns, and compliance flags**, so any conflict reduction comes strictly from the road layout—not random luck.

### Step 2 — Apply Road Layout & Scenario Rules
The active asphalt is modeled as a representative `6.0 m` corridor split `10% / 40% / 35% / 15%`:
- **BEFORE (Baseline):** Undivided road; lunch queue bulges outward into active space ("Road Squeeze Zone").
- **AFTER — Paint-Only:** Adds the continuous solid red line and green waiting boxes; compliant users stay in their zones, while non-compliant lunch customers still spill out.
- **AFTER — Hybrid (Recommended):** Uses the **exact same student compliance rate** as Paint-Only, plus:
  1. **Midday portable stanchions (`11:50–13:00` only):** Physically hold 100% of the lunch queue inside the green box (removed in evening so walking space expands to `50%`).
  2. **Roadside rack buffer (`10%`) & YouBike yellow yield box:** Compliant turning cyclists pause/slow clear of passing traffic and stair-exit pedestrians before crossing.

### Step 3 — Move Agents at 8 Hz (Social-Force Physics)
Every `0.125 s`, each pedestrian and cyclist updates its velocity from four forces:
1. **Driving force:** Pulls the agent toward its target lane and desired speed (`1.25 m/s` ped, `3.60 m/s` bike; slower in rain).
2. **Social & body repulsion:** Soft push away from nearby people, bikes, walls, and uncontained lunch queues, plus hard contact stiffness so agents avoid overlapping.
3. **Evasive steering & braking:** When a cyclist approaches someone with `TTC < 1.50 s` and lateral miss `< 0.85 m`, they actively swerve sideways and brake.
4. **Boundaries:** Curb walls and midday stanchion barrier keep agents inside the corridor.

### Step 4 — Count Conflicts Uniformly (Deterministic TTC)
At every physics step, for every moving cyclist inside the Putong observation zone (`x = 11–47 m`), the app computes **Time-to-Collision (TTC)** and **lateral miss distance**.
- A **severe disruption** is logged **deterministically** whenever `TTC < 0.38 s`, lateral miss `< 0.35 m`, closing speed `> 2.0 m/s`, and distance `< 2.0 m`.
- **No shortcuts:** The exact same rule runs across all 4 periods and all 3 scenarios (with a `15 s` cooldown so each cyclist logs at most 1 disruption per pass).
- Each logged event flashes a ring, updates the KPI boxes, and adds heat to the **red Conflict Heatmap**.

---

## 2. How the Batch Evaluation Process Works
Because a single 20-minute run has random timing noise, the bottom tables run headless multi-seed averages:
1. **20-Seed Calibration & Scenario Table:** Runs **20 paired seeds × 4 survey periods × 3 scenarios** (`240` runs total) and averages disruptions & per-bike risk rates (`Baseline` averages `145.8` vs. `150` observed; `Paint-Only` `−65%`; `Hybrid` `−67%`, and `−77%` to `−78%` at midday).
2. **Compliance Sensitivity Table:** Re-runs the **exact same first 10 paired seeds** at `40%`, `65%`, and `85%` student line compliance to show performance even when rushing students ignore paint (`−34%` to `−76%`).
3. **Instant load + Live re-run:** The page opens with pre-verified numbers from this exact engine so there is zero startup freeze; clicking **Run 20-Seed Monte Carlo Evaluation** recomputes everything live in chunks without freezing the browser.

---

## 3. Quick Controls Cheat Sheet
- **Survey Period:** Switches crowd volumes, weather speed, lunch queue size, and evening bell-surge timing.
- **Right Panel Intervention:** Toggles the right canvas between **Hybrid** and **Paint-Only** (visually turns stanchions/buffers on or off).
- **Line Compliance (`30%–100%`):** Controls what % of students obey the painted red line, green boxes, and yield buffers.
- **Speed (`1x–12x`) / Pause / Reset / Heatmap:** Controls live playback (`Reset` advances to a new paired random seed).
- **Run 20-Seed Monte Carlo Evaluation / Export CSV:** Re-runs the full batch benchmark at the current slider compliance and downloads the summary table.

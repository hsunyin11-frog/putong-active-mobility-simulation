# Simulation & Evaluation Methodology Guide
**Project:** Active Mobility Friction & Conflict Analysis of Roadway in Front of Putong Building  
**Team:** Team 5 Palm Trees (Yuko, Natalie, Naifsa, Hsun-Yin, Pei-Yu)  
**Companion App:** `putong_simulation.html` (Standalone 2D Browser Microsimulation)  
**Purpose:** Technical documentation for **Step 3 (Design Refinement)**, **Step 4 (Evaluation)**, **Poster Q&A (10%)**, and **Project Video (40%)**

---

## 1. Quick Browser & Evaluation Guide (Start Here)

### How to Use the Browser Simulation (`putong_simulation.html`)
1. **Open the app:** Double-click `putong_simulation.html` to open it in Chrome or Edge (runs locally—no internet or server needed).
2. **Choose a survey peak:** Pick one of the 4 field-survey periods (`11/5 Midday/Evening Sunny` or `11/9 Midday/Evening Rainy`) from the top-left dropdown.
3. **Compare Before vs. After live:**
   - **Left panel (BEFORE):** Undivided shared roadway with the bulging midday lunch queue.
   - **Right panel (AFTER):** Switch between **Paint-Only** (red line + green waiting boxes) and **Hybrid** (adds midday portable stanchions `11:50–13:00` + YouBike/rack yield buffers).
4. **Adjust controls:** Use **Line Compliance (30%–100%)** to test how well students follow markings, **Speed (1x–12x)** to fast-forward the 20-minute peak, and **Heatmap: ON/OFF** to highlight conflict hotspots.
5. **Run the full evaluation:** Click **Run 20-Seed Monte Carlo Evaluation** to recompute the 4-period comparison and compliance sensitivity tables live (or click **Export CSV** to download the numbers).

### Evaluation Logic & 4-Step Process (High-Level)
1. **Feed in real survey crowds:** Each run spawns the exact 20-minute pedestrian/bicycle counts, lunch-queue size, weather speeds, and 4–5 minute evening bell-ring surges from our `11/5` and `11/9` counts.
2. **Pair identical traffic (`Before` vs. `After`):** Both sides receive the exact same random arrival schedule and compliance rate (no scenario shortcuts), so any conflict drop comes strictly from the road layout.
3. **Measure close-call conflicts uniformly:** Using Social-Force movement and a single deterministic Time-to-Collision (`TTC`) rule across all scenarios, the model counts severe cyclist swerves/near-misses inside the Putong corridor.
4. **Average & stress-test:**
   - **Validate Baseline first:** Average 20 randomized runs per peak (`145.8` simulated vs. `150` observed, `−2.8%`).
   - **Compare designs:** Quantify conflict reduction for **Paint-Only (`−65%`)** vs. **Hybrid (`−67%` overall; `−77%` to `−78%` at midday)**.
   - **Test compliance & trade-offs:** Check low-to-high compliance (`40% / 65% / 85%`) and score all four alternatives using explicit weights (**50% Safety / 25% Convenience / 25% Ease & Cost** → Hybrid wins at **4.25 / 5.0**).

### Why a Custom Browser Model Instead of SUMO?
- Standard simulators like **SUMO** focus on lane-based cars, whereas Putong Building is an *undivided* mixed pedestrian–bicycle space with a bulging lunch queue.
- **Helbing's Social Force Model + TTC** is the standard active-mobility framework for shared spaces, runs 20 Monte Carlo trials directly in the browser, and produces live Before/After heatmaps for the project video.

---

## 2. Field Survey Inputs (Directly From Our Midterm Survey)

Every simulation run uses the exact 20-minute manual counts and behavioral observations collected by our team across two days (one sunny, one rainy):

| Survey Period | Weather | Pedestrians (20 min) | Bicycles (20 min) | Observed Disruptions | Observed Risk Rate | Key Behavioral Input Modeled |
|---|---|---:|---:|---:|---:|---|
| **11/5 Midday** (`12:10–12:30`) | Sunny | 460 | 365 | 41 (33 swerves, 8 parking) | 11.2% | Up to **15-person lunch queue** bulging into asphalt |
| **11/5 Evening** (`17:10–17:30`) | Sunny | 430 | 170 | 45 (30 swerves, 15 ped/bike) | 26.5% | **5-minute bell-ring dismissal surge** + high YouBike turns |
| **11/9 Midday** (`12:10–12:30`) | Rainy | 440 | 220 | 24 (18 swerves, 6 ped/bike) | 10.9% | ~40% fewer bikes in rain; slightly slower walking/riding speeds |
| **11/9 Evening** (`17:10–17:30`) | Rainy | 350 | 140 | 40 (28 swerves, 12 ped/bike) | 28.6% | Concentrated **`17:22–17:26` burst** + Putong stairs vs. YouBike cross-flow |
| **4-Period Total** | — | **1,680** | **895** | **150** (109 swerves) | **16.8%** | — |

---

## 3. How the Simulation Physics Works

### A. Representative 6.0 m Reference Corridor (Proportional Width Allocation)
Because no formal tape-measure campus survey was conducted, the simulation models a **representative 6.0 m active asphalt reference corridor** between the existing **Roadside Bike Parking Zone** (top) and **Putong Building / 3 Food Stalls** (flush along the bottom-right curb), with the **YouBike Station Alley** and **Putong Stair Exit** on the bottom-left.

In the redesigned **Hybrid** corridor (Step 3), **100% of the usable active asphalt width** is allocated proportionally by function so striping scales cleanly to field measurements:
- **`10%` (`0.6 m` ref.) — Bike Parking Approach Buffer:** Narrow pull-out buffer in front of parked bikes so riders unlocking/backing out wait clear of westbound cyclists before merging.
- **`40%` (`2.4 m` ref.) — Two-Way Bicycle Flow Lane:** Largest single share, giving opposite-direction cyclists clean directional separation without swerving into walkers.
- **Continuous Red Separation Line:** Solid high-visibility anti-slip paint stripe dividing bikes and pedestrians.
- **`35%` (`2.1 m` ref.) — Pedestrian Walking Strip:** Dedicated walking corridor parallel to Putong Building.
- **`15%` (`0.9 m` ref.) — Green Painted Waiting Box (Lunch Stalls):** Curbside zone directly in front of the 3 food stalls holding the lunch queue parallel to the building.
  - **Evening Surge Advantage:** Portable stanchions are deployed **midday only (`11:50–13:00`)**. Once removed after lunch, that `15%` strip opens back up for walking, expanding pedestrian space to **`50%` (`3.0 m` ref.)** of usable road width right during the evening dismissal surge.

### B. Agent Movement & Scenario Rules (No Artificial Multipliers)
1. **Pedestrians (Social Force Model):**
   - Desired speed `1.25 m/s` sunny (`1.10 m/s` rainy), exiting either from corridor ends or from the Putong Building stairs (`46%` during evening dismissal).
   - Experience social + hard body-contact repulsion from nearby agents, boundaries, and uncontained lunch queues—so when the lunch queue bulges outward in Baseline (or non-compliant Paint-Only), walkers are physically pushed north toward bike traffic.
2. **Bicycles (Through-Traffic + Bidirectional Turning Maneuvers):**
   - Desired speed `3.60 m/s` sunny (`3.10 m/s` rainy), divided into **through-cyclists**, **roadside rack pull-outs & entries**, and **YouBike alley exits & entries**.
   - When approaching another agent with `TTC < 1.50s` and lateral miss `< 0.85 m`, cyclists apply lateral evasive steering and braking forces.
3. **Clear Physical Distinction Between Options (Identical Compliance Rate):**
   - **Baseline:** Undivided shared roadway; lunch queue bulges into the "Road Squeeze Zone."
   - **Option 1 — Paint-Only:** Adds only the continuous **Red Separation Line** and **Green Waiting Boxes** (no midday stanchions, no rack approach buffer, no YouBike yellow yield box). Non-compliant lunch customers still spill past the painted green box.
   - **Option 2 — Hybrid (Recommended):** Uses the **exact same student line-compliance rate** as Paint-Only (no hidden compliance boost), and adds three physical/operational elements: (a) **midday portable stanchions (`11:50–13:00`)** physically containing 100% of the lunch queue inside the green box regardless of habit, (b) **roadside rack approach buffer** letting pull-outs wait clear of westbound bikes, and (c) **YouBike yellow yield buffer + "SLOW / Yield to Stairs" markings** causing compliant exiting/entering YouBike riders to pause/slow across the stair-exit mouth.

### C. Uniform Deterministic Conflict Detection (Surrogate Safety: TTC)
At every physics step (`8 Hz`, `dt = 0.125s`), for every moving bicycle inside the active roadway observation zone (`x = 11..47 m`), the model computes **Time-to-Collision (TTC)** and **lateral miss distance** against every approaching agent.

A **severe path disruption** is logged **deterministically** whenever ALL of the following hold:
- `TTC < 0.38 s`
- Lateral miss distance `< 0.35 m`
- Closing speed `> 2.0 m/s` and separation `< 2.0 m`

These exact thresholds are **100% uniform across all 4 periods and all 3 scenarios**—there are no random coin-flip filters (`severityProb`), no evening-specific threshold changes, and no Hybrid scoring discounts. A 15-second per-cyclist cooldown ensures each bike pass logs at most 1 disruption (matching the field survey's per-bike disruption rate).

### D. Fair Paired Comparison & Monte Carlo Averaging
- **Identical Arrivals (`Mulberry32` Seeded PRNG):** **Baseline**, **Paint-Only**, and **Hybrid** receive the *exact same* sequence of student arrival times, speeds, directions, compliance flags, and turning maneuvers on every seed.
- **20-Seed Monte Carlo Evaluation:** Averages **20 independent 20-minute replications** per period and scenario, and evaluates compliance sensitivity (`40%`, `65%`, `85%`) on the **exact same first 10 paired seeds** as Baseline.

---

## 4. Calibration Results: Does the Pure-Physics Model Match Real Data?

Across 20 randomized seeds per period using **one uniform set of physical TTC thresholds**:

| Survey Period | Real Field Observed | Simulated Baseline (20-Run Mean) | Observed Risk Rate | Simulated Baseline Risk |
|---|---:|---:|---:|---:|
| **11/5 Midday (Sunny)** | 41 | **46.1** | 11.2% | 12.6% |
| **11/5 Evening (Sunny)** | 45 | **43.4** | 26.5% | 25.5% |
| **11/9 Midday (Rainy)** | 24 | **18.9** | 10.9% | 8.6% |
| **11/9 Evening (Rainy)** | 40 | **37.4** | 28.6% | 26.7% |
| **4-Period Total** | **150** | **145.8** *(−2.8%)* | **16.8%** | **16.3%** |

**Calibration Summary (MAPE = 11.0% across the 4 periods):**
- Total simulated disruptions match field counts within **−2.8%** (`145.8` vs. `150`), and both evening peaks match within **3.6%–6.5%** (`43.4` vs. `45`; `37.4` vs. `40`).
- **Both core behavioral patterns emerge naturally from physics without evening threshold hacks:**
  1. **Rainy midday drop:** `46.1 → 18.9` (vs. observed `41 → 24`).
  2. **2×–3× jump in evening per-bike risk:** `12.6% → 25.5%` sunny and `8.6% → 26.7%` rainy, driven purely by the 4–5 minute dismissal surge and Putong stairs ↔ YouBike perpendicular cross-flows.

---

## 5. Step 4 Quantitative Evaluation Findings

### A. Before vs. After Scenario Comparison (75% Student Compliance, N = 20 Paired Seeds)

| Survey Period | Sim Baseline | Opt 1: Paint-Only | Opt 2: Hybrid (Recommended) | Hybrid Cut | Base Risk → Hybrid Risk |
|---|---:|---:|---:|---:|---:|
| **11/5 Midday (Sunny)** | 46.1 | 13.3 *(−71%)* | **10.4** | **−78%** | 12.6% → **2.8%** |
| **11/5 Evening (Sunny)** | 43.4 | 15.9 *(−63%)* | **16.4** | **−62%** | 25.5% → **9.6%** |
| **11/9 Midday (Rainy)** | 18.9 | 5.5 *(−71%)* | **4.3** | **−77%** | 8.6% → **2.0%** |
| **11/9 Evening (Rainy)** | 37.4 | 16.0 *(−57%)* | **16.3** | **−57%** | 26.7% → **11.6%** |
| **4-Period Total** | **145.8** | **50.7** *(−65%)* | **47.4** | **−67%** | **16.3% → 5.3%** |

**Honest Engineering Takeaway:**
- **Midday is where Hybrid clearly outperforms Paint-Only:** Midday conflicts drop by **−77% to −78%** under Hybrid (`10.4` sunny, `4.3` rainy), eliminating **~22% more residual midday conflicts** than Paint-Only (`13.3`, `5.5`) because portable stanchions physically prevent lunch-queue intrusion and the rack approach buffer protects pull-outs.
- **Evening performance is comparable (~−57% to −62%):** Because midday stanchions are intentionally removed after `13:00` to expand pedestrian width to `50%`, evening gains come primarily from the red separation line and open waiting strip—while residual friction remains driven by unavoidable 4–5 minute bell-ring density exiting Putong stairs across the YouBike mouth.

### B. Compliance Sensitivity Analysis (All 4 Peaks, N = 10 Paired Seeds vs. 146.7 Paired Baseline)
Testing identical student line-compliance rates across both alternatives:

| Assumed Student Compliance | Paint-Only Events | Paint-Only Cut | Hybrid Events | Hybrid Cut |
|---|---:|---:|---:|---:|
| **40% (Conservative / Worst-Case)** | 97.0 | −34% | **95.9** | **−35%** |
| **65% (Realistic)** | 68.5 | −53% | **62.4** | **−57%** |
| **85% (High / Mature Habit)** | 38.9 | −73% | **34.9** | **−76%** |

**Takeaway:** Even if **60% of rushing students ignore the painted lines**, separation still cuts conflicts by **~35%**; at realistic compliance (`65%–75%`), Hybrid achieves **−57% to −67%** total conflict reduction while physically guaranteeing lunch-queue containment during the busiest midday window.

### C. Weighted Multi-Criteria Trade-Off Matrix (1–5 Scale)
**Explicit Weights:** Safety / Conflict Cut = **50%** | Student Convenience & Flow = **25%** | Operational Ease & Cost = **25%**

| Alternative | Safety (50%) | Convenience (25%) | Ease & Cost (25%) | Weighted Score | Verdict |
|---|---:|---:|---:|---:|---|
| **0. Do Nothing (Baseline)** | 1.0 | 3.0 | 5.0 | **2.50** | Unacceptable evening risk (`26.5%–28.6%`) |
| **1. Paint-Only** | 3.5 | 4.0 | 5.0 | **4.00** | Lowest effort (`−65%`), but lunch queue still spills without stanchions |
| **2. Hybrid (Recommended)** | **4.5** | **4.0** | **4.0** | **4.25** | **Best overall balance** (`−67%` total / `−77%` midday, `~NT\$10k–15k`, zero construction) |
| **3. Hard Curb Reconstruction** | 5.0 | 2.0 | 1.0 | **3.25** | Expensive, slow approval, blocks service/emergency access & evening flexibility |

---

## 6. Professor Q&A Cheat Sheet (Ready-to-Use Answers)

**Q1: What road width did you assume in the simulation?**  
> *"Without a formal campus tape survey, we modeled a representative 6.0 m active roadway divided into proportional shares (10% rack buffer = 0.6 m, 40% two-way bike lane = 2.4 m, 35% pedestrian strip = 2.1 m, 15% green waiting box = 0.9 m). Framing the design proportionally ensures it scales directly to whatever exact curb-to-curb width NTU General Affairs measures during striping."*

**Q2: How do you know your simulation is valid and not artificially tuned to make your design look good?**  
> *"We use a single, uniform deterministic TTC conflict detector (`TTC < 0.38s`, lateral miss `< 0.35 m`, closing speed `> 2.0 m/s`) across all 4 periods and all 3 scenarios—with zero scenario-specific scoring discounts and the exact same compliance probability for Paint-Only and Hybrid. Calibrated across 20 paired Monte Carlo seeds, our Baseline produces 145.8 total disruptions vs. 150 observed (−2.8%, MAPE = 11.0%) and naturally reproduces both the rainy midday bike drop and the 2×–3× jump in evening per-bike risk."*

**Q3: Why is Hybrid only a few percentage points better than Paint-Only overall (`−67%` vs. `−65%`)?**  
> *"That's an intentional result of fair modeling. In the evening, both designs remove midday stanchions to give dismissing students 50% of road width, so evening reductions are similar (~56%–62%). Hybrid's decisive advantage is during midday lunch peaks—cutting residual midday conflicts by ~22% beyond Paint-Only (`10.4` vs. `13.3` sunny; `4.3` vs. `5.5` rainy)—because physical stanchions contain the 15-person lunch queue regardless of student compliance, and the rack/YouBike buffers protect turning cyclists for only a small incremental cost (~NT\$10k–15k total)."*

**Q4: Why did evening conflicts drop less (`−57%` to `−62%`) than midday (`−77%` to `−78%`)?**  
> *"At midday, the primary trigger is a stationary spatial squeeze from the 15-person lunch queue, which physical stanchions eliminate completely. In the evening, conflicts are driven by a sudden 4–5 minute bell-ring crowd surge pouring out of Putong stairs across the YouBike alley mouth—separation cuts conflicts substantially, but high instantaneous cross-flow density leaves residual friction unless class dismissal timing or YouBike dock placement changes."*

**Q5: What are the key limitations of your study, and how would you validate it in real life?**  
> *"Four main limitations: (1) field counts come from 2 survey days (1 sunny, 1 rainy, 20 min per peak), (2) the simulator uses a representative 6.0 m cross-section rather than surveyed centimeter geometry, (3) student compliance is tested via sensitivity scenarios (40%–85%) rather than observed post-intervention behavior, and (4) Social-Force turning interactions are simplified. To validate on campus, we recommend a **2-week low-cost tactical pilot** using temporary high-visibility tape and portable cones/stanchions, repeating our exact `12:10–12:30` and `17:10–17:30` manual counts to measure real before/after swerve reduction and compliance."*

---

## 7. Quick Tip for Recording Your 5–10 Minute Video (40% of Grade)

1. Open `putong_simulation.html` in Chrome or Edge (double-click the file—no internet or server needed).
2. Set **Survey Period** to `11/5 Midday Sunny`, **Speed** to `4x`, **Heatmap: ON**, and click **Reset** while screen-recording (`Win + Alt + R` or OBS).
3. Narrate the side-by-side view for ~20 seconds as the glowing red heatmap builds up on the **BEFORE** side over the bulging purple lunch queues and YouBike corner, while the **AFTER** side stays clean and fast.
4. Switch **Survey Period** to `11/9 Evening Rainy` to show the sudden **4-minute bell-ring crowd surge** bursting from the Putong stairs across the YouBike alley (notice the midday stanchions automatically disappear to open 50% walking width!).
5. Scroll down briefly to show the **20-Seed Paired Monte Carlo table** and **Compliance Sensitivity table**.

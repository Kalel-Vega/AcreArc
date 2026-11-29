# AcreArc

# AcreArc — AI Crop Rotation Co-Pilot for Australia’s Murray–Darling Basin

**Live Web App:** https://kalel-vega.github.io/AcreArc/

**Source Repository:** https://github.com/Kalel-Vega/AcreArc

AcreArc is an open-source, farmer-centered AI decision-support web application designed to help broadacre farmers in Australia’s Murray–Darling Basin choose climate-resilient, soil-compatible 2- and 3-year crop rotations. Adapted from a NASA Space Apps 2026 Challenge prototype (*Field Shift: Farm Adaptation*), AcreArc combines multi-source Earth observation data, an offline-trained Random Forest yield model, and transparent agronomic rules into a zero-backend web interface.

---

## Key Features

* **Murray–Darling Basin Boundary Guardrail:** Interactive map locked to verified Basin coordinates with an automatic out-of-bounds warning and lock so the AI never extrapolates outside its trained region.
* **Dual Explainability Modes (`Field View` vs. `Data View`):**
  * **Field View:** Plain-English ratings (`EXCELLENT`, `GOOD`, `NEEDS IMPROVEMENT`) for harvest outlook, drought reliability, soil health, and actionable paddock steps without numerical clutter.
  * **Data View:** Side-by-side empirical comparisons against the farmer's baseline routine, displaying Viability Scores out of 100, expected yield (`t/ha/yr`), gross income (`AUD/ha/yr`), net nitrogen balance (`kg N/ha`), and 100-tree ensemble agreement.
* **Transparent `40 / 20 / 40` Viability Scoring:**
  * **40%** Random Forest Yield Performance & 100-Tree Confidence
  * **20%** Soil $\text{pH}_{\text{CaCl}_2}$ & Clay Texture Compatibility (with scaled soil-caution tie-breaker penalties)
  * **40%** Farmer Priority Alignment (Profit, Water Efficiency, Soil & Nitrogen, Erosion Protection)
* **Six *Dig Deeper* Transparency Drawers:**
  1. **Optional Lab Soil Override:** Replace regional satellite estimates with paddock-specific soil $\text{pH}_{\text{CaCl}_2}$ and deep nitrogen (`kg N/ha`) in real time.
  2. **Viability Score Breakdown:** Live visual breakdown of the 40 / 20 / 40 scoring weights.
  3. **36-Month Sowing & Frost/Heat Calendar:** Month-by-month sowing, harvest, fallow, and seasonal climate alert windows.
  4. **Underlying Satellite & Soil Readings:** Raw coordinate readings with inline source citations.
  5. **Australian Farm-Gate Price Assumptions:** Reference `AUD/t` grain and forage prices compiled from ABARES and GRDC Farm Gross Margin Guides.
  6. **AI Ethics, Feature Importance & Local Agronomist Check:** Model accuracy metrics, regional grid limitations, and a three-point agronomist verification checklist.

---

## System Architecture & ML Validation

AcreArc uses an **offline-to-static architecture** so farmers in rural areas with low bandwidth can run full multi-year rotation simulations instantaneously in the browser:

1. **Offline Data Fusion & Training (Python / `scikit-learn`):**
   * Environmental, soil, and vegetation variables are fused across **784 grid coordinates** spanning the Murray–Darling Basin (`mdb_fused_grid.json`).
   * A `RandomForestRegressor` trained on GRDC agronomic response curves predicts crop yields across Normal, Dry, and Wet seasonal scenarios ($R^2 = 0.9557$, $\text{MAE} = 0.16\text{ t/ha}$), with validation metrics exported to `model_metadata.json`.
2. **Client-Side Agronomic Engine (`js/agronomic_engine.js` & `index.html`):**
   * Runs 100% client-side with zero external API keys or backend servers, scoring 8 Murray–Darling Basin rotation strategies across 2-year and 3-year horizons against the user's current routine.

---

## Open Data Sources

* **Agroclimatology & Soil Wetness:** NASA POWER Project
* **Soil $\text{pH}_{\text{CaCl}_2}$ & Clay Content:** ISRIC SoilGrids 2.0
* **Vegetation Vigor & Evaporative Stress:** NASA MODIS NDVI & ECOSTRESS
* **Agronomic Rules & Farm-Gate Grain Benchmarks:** Grains Research and Development Corporation (GRDC) & ABARES Australian Crop Reports

---

## Repository Structure

```text
AcreArc/
├── assets/
│   └── logo.png                  # AcreArc brand logo
├── data_processed/
│   ├── mdb_fused_grid.json       # Pre-computed 784-point Murray–Darling Basin environmental & ML grid
│   └── model_metadata.json       # Random Forest validation metrics & feature metadata
├── js/
│   └── agronomic_engine.js       # Client-side rotation scoring, soil rules & plain-English generator
├── .gitignore
├── README.md                     # Project documentation
└── index.html                    # Main UI (Field View, Data View, Map, 6 Dig Deeper Drawers)
```
---

## Responsible AI & Agronomic Disclaimer
AcreArc relies on regional (~250 m–500 m) satellite grid estimates and does not account for paddock-specific weeds, subsoil sodicity, frost pockets, machinery constraints, or forward grain contracts. AcreArc is a decision-support tool only. Always confirm with a local agronomist before changing your crop rotation.


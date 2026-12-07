# Syangja GeoAI Study: Spatial Dashboard for Citrus Orchard Assessment (`SYG-RAN-001`)

**Live Interactive Dashboard:** [View Dashboard](https://manishchaurasiyaofficial.github.io/syangja-geoai-citrus-dashboard/SYG-RAN-001-dashboard.html)

**Undergraduate Final Year Project (FYP) - Stage 1 Prototype (Site 1 of 5)**  
**Study Location:** Rangkhola, Putalibazar, Syangja District, Gandaki Province, Nepal  

---

## Abstract
This repository contains the interactive spatial visualization prototype for **Farm SYG-RAN-001**, a 34-year-old north-facing local mandarin (*Citrus reticulata*) orchard in Rangkhola, Syangja. 

This site represents **1 of 5 benchmark orchards** selected in **Stage 1** of an undergraduate GeoAI research study. Field observations were recorded using **KoboToolbox**, and raw handheld GNSS tracks were post-processed using an **automated boundary detection and correction** workflow. This prototype demonstrates the initial spatial data integration pipeline prior to expanding data collection across the remaining four study sites and incorporating pending laboratory soil chemical analyses for the final thesis.

---

## Data Collection & Processing Methodology
1. **Field Survey Acquisition (KoboToolbox):** Structured digital forms were deployed to record georeferenced tree-level canopy condition scores, farmer-reported seasonal yield estimates, visual pest/disease observations, and soil pit coordinates (`S1`–`S5` at 20 cm and 40 cm depths).
2. **Boundary Reconstruction & Spatial Grid:** Walked GPS perimeter tracks were processed via automated boundary correction to delineate the orchard boundary and establish a localized **10 m × 10 m reference grid** anchored at the farm entry point.
3. **Environmental Interpolation & Multi-Criteria Scoring:** Interpolated topographic and climatic variables (elevation, mean temperature, annual rainfall) were combined with field soil texture classifications to calculate point-level suitability indices across the orchard interior.

---

## Preliminary Observations (`SYG-RAN-001`)
* **Spatial Suitability Querying:** Selecting any coordinate within the corrected boundary displays interpolated elevation (~843 m), mean temperature (21.3 °C), annual rainfall (2,869 mm), field-assessed soil texture (clay loam), proximity to surveyed trees and soil pits, and a preliminary suitability score (currently computed from 4 of 5 planned criteria).
* **Yield & Economic Baseline:** Documents a reported seasonal harvest of **6,889.6 kg** against an estimated potential of **7,585 kg** (a **9.2% yield gap**), corresponding to a seasonal farm-gate value of **NPR 399,597**.
* **Canopy Condition & Visual Indicators:** Summarizes 15 surveyed mandarin trees categorized on a 0–3 canopy condition scale (**3 Healthy, 3 Mild, 5 Moderate, 4 Severe**) alongside inverse-distance-weighted neighborhood scores and visual field notes on suspected citrus greening (yellow shoots), sooty mold, citrus psylla, aphids, and leaf miners.
* **Sub-Surface Soil Sampling:** Maps 20 cm and 40 cm soil pit locations (`S1`–`S5`) with hand-feel texture assessments, structured to incorporate laboratory soil pH and nutrient measurements once assays are completed.

---

## Tools & Technologies
* **Data Collection:** KoboToolbox, Handheld GNSS
* **Spatial Analysis:** Automated Boundary Correction, Spatial Interpolation, GIS
* **Visualization & Deployment:** HTML5, CSS3, JavaScript, GitHub Pages

---

## Research Roadmap
* [x] **Stage 1A (Current Prototype):** KoboToolbox deployment, automated boundary correction, and interactive spatial dashboard for Site 1 (`SYG-RAN-001`).
* [ ] **Stage 1B (Multi-Site Data Collection):** Extend field surveys and boundary processing to the remaining **4 study orchards** in Syangja.
* [ ] **Stage 2 (Laboratory Soil Integration):** Integrate laboratory-measured soil pH and nutrient values to complete all 5 suitability criteria across soil pits.
* [ ] **Stage 3 (Thesis Modeling & Validation):** Evaluate GeoAI models combining remote sensing indicators, terrain metrics, soil chemistry, and orchard yield variations across all five sites.

---

## Usage
* **Web Deployment:** Access the [Interactive Spatial Dashboard](https://manishchaurasiyaofficial.github.io/syangja-geoai-citrus-dashboard/SYG-RAN-001-dashboard.html) directly in a web browser.

* **Local Execution:** Download `SYG-RAN-001-dashboard.html` from this repository and open it in any standard web browser; no local server configuration is required.

> **Scope & Limitations:** *This repository documents a Stage 1 prototype covering 1 of 5 planned study orchards. Yield potential figures reflect farmer estimates, and pest or pathogen notes (including suspected citrus greening) represent visual canopy observations rather than laboratory diagnoses. Suitability scores are provisional pending laboratory soil pH and nutrient analysis.*

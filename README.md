# Burn Severity Mapping and Four-Year Vegetation Recovery Following the 2022 Vodice–Zaton–Raslina Wildfire

**Authors:** Marie Tranová · Dora Šakić · Ana Bašić
**Affiliation:** Institute for Geoinformatics (ifgi), University of Münster — *AOHRSI* final project, 2026

---

## Overview

In July 2022 a wildfire burned roughly 3,090 ha of Mediterranean maquis and pine forest between Vodice, Zaton, and Raslina (Croatia) (13–18 July 2022). Using Sentinel-2 L2A imagery, this project:

1. maps burn severity with a Random Forest classifier trained on the independent Copernicus EMS rapid damage assessment, and
2. quantifies vegetation recovery four years after the fire, stratified by burn severity.

The study is framed as a step-by-step comparison: it measures how much each successive processing step — from a plain spectral index, to machine learning, to texture-enhanced machine learning — actually adds to accuracy.

---

## Headline results

- The dNBR-derived burned area (3,081 ha) matches the official Copernicus EMS figure (3,090 ha) to within 0.3 %, and dNBR correlates strongly with dNDVI (r ≈ 0.96), confirming the mapped scar is a real event and not noise.
- Random Forest raised Cohen's κ from **0.616** (dNBR alone) → **0.795** (bands + indices); adding GLCM texture reached **κ 0.812**.
- Best model — feature stack 3 (15 layers), 3-class scheme, 300 trees, balanced weights: **OA 0.896 · κ 0.816 · F1-macro 0.840**, validated on 220,599 held-out pixels. Collapsed to binary burned/unburned it reaches **OA 0.965 · κ 0.927**.
- Change indices dominate the model (dNBR + dNDVI ≈ ⅓ of total importance); texture contributes only 16 %, and texture computed on the dNBR change layer is roughly twice as informative as texture on raw bands.
- Four years on, vegetation had regained **97 %** of the NDVI lost to fire — but recovery fell with severity, from 91 % of pre-fire NDVI in lightly burned areas to 77 % in the most severely burned, where pine forest is largely being replaced by lower scrub.

---

## Data and study area

| | |
| --- | --- |
| **Region** | Vodice–Zaton–Raslina, Dalmatian coast, Croatia |
| **Sensor / product** | Sentinel-2 L2A (13 bands, 10 / 20 / 60 m native) |
| **Projection** | EPSG:32633 (UTM 33N) |
| **Reference / validation** | Copernicus EMS rapid mapping — damage grades: No visible damage · Possibly damaged · Damaged · Destroyed |

Four project periods (see `Scripts/1_download_data_GEE.js`):

| Period | Date range | Composite |
| --- | --- | --- |
| Pre-fire | 16 Jun – 11 Jul 2022 | cloud-masked median |
| During fire | 13 – 18 Jul 2022 | single date (no cloud mask, so smoke stays visible) |
| Post-fire | 21 Jul 2022 | single date |
| 4 years later | 30 Jun 2026 | single date |

---

## Pipeline

All scripts live in `Scripts/`. The Python scripts read every path from `Scripts/config.py`, so there are **no machine-specific paths** to edit — see Setup.

| # | Step | File | What it does |
| --- | --- | --- | --- |
| 1 | Download imagery | `Scripts/1_download_data_GEE.js` | Google Earth Engine script. Exports every Sentinel-2 L2A band at native resolution, plus NDVI / NDMI / NBR and visualisation layers, for all four periods to Google Drive. Includes a date checker that prints available acquisitions so you can pin the exact during-fire scene. |
| 2 | Texture + feature stacks | `Scripts/2_TextureAnalysis.R` | R (`glcm`) GLCM texture analysis. Computes homogeneity / entropy (and a full texture set for redundancy checking via correlation matrices) on pre/post NBR, pre/post NDVI, dNBR, B04, B08, and B12, at window sizes 3–11. The selected homogeneity + entropy layers are then assembled into the feature stacks in QGIS (Build Virtual Raster / VRT). |
| 3 | Recovery analysis | `Scripts/3_recovery.py` | From pre-computed per-period index rasters (NDVI & NBR for pre-fire, post-fire and 2026, plus the severity map — available on request): (a) recovery trajectory of mean NDVI & NBR pre → post → 2026, (b) a recovery-classes map (unrecovered / regrowing / recovered from 2026 NDVI), (c) recovery vs burn severity. Writes figures + `recovery_by_severity.csv` to `Results/recovery/`. |
| 4 | RF classification (batch) | `Scripts/4_rf_batch_runner.py` | Runs every experiment listed in `data/run_best.csv` (one row = one run) with scikit-learn. Rasterises the 70/30 training/validation polygons, applies the optional water mask, fits the RF, and logs OA, Cohen's κ, and per-class F1 to `Results/batch/results.csv` with a confusion matrix per run. Optionally writes a classified GeoTIFF per run. |
| 5 | Importance + confidence | `Scripts/5_importance_confidence.py` | Trains the final model (stack 3, 3-class scheme) and produces feature-importance (`.csv` / `.png`), a prediction-confidence map (`confidence_map.tif` / `.png`), and mean confidence per class + correct-vs-incorrect agreement (`uncertainty_by_class.csv`). |

**Multi-year recovery time series** lives in `timeseries/`: `gee_annual_recovery_timeseries.js` exports annual Sentinel-2 NBR/NDVI (2021–2025, `Vodice_{NBR,NDVI}_20xx.tif`) and `recovery_timeseries.R` builds the trajectory and recovery rates (`recovery_timeseries.csv`, `recovery_rates.csv`).

**Reproducibility:** the RF runs use a fixed `random_state = 42` throughout, so repeated runs of the same configuration return identical metrics.

### Step-3 inputs

Step 3 does not recompute indices — it reads pre-made per-period rasters that `config.py` looks for in `data/phase1/`: NDVI & NBR for pre-fire, post-fire and 2026, plus the burn-severity map (`severity.tif`). These rasters are available on request from the authors (see Data availability); steps 4, 5 and the time-series analysis do not need them.

---

## The four feature stacks

Nested from simplest to richest, so the accuracy gain of each added data type can be read off directly:

| Stack | Layers | Contents |
| --- | --- | --- |
| `0_dNBR.tif` | 1 | dNBR only (baseline / reference) |
| `1.tif` | 9 | Post B4, B8, B12 · Pre/Post NBR · Pre/Post NDVI · dNBR · dNDVI |
| `2.tif` | 11 | Stack 1 + GLCM homogeneity & entropy of dNBR |
| `3.tif` (final) | 15 | Stack 2 + GLCM homogeneity & entropy of B12 (SWIR) and B8 (NIR) |

**Final-model classes:** `0` No visible damage · `1` Possibly damaged · `2` Damaged (Destroyed merged into Damaged for the 3-class scheme).

---

## Repository layout

```
AOHRSI/
├── README.md                       # this file
├── requirements.txt                # Python deps for steps 3–5
├── FINAL POSTER AOHRSI DAM.png      # conference poster
├── file_paths.txt                  # full file listing (this snapshot)
│
├── Scripts/
│   ├── config.py                   # central paths (portable, VODICE_ROOT-overridable)
│   ├── 1_download_data_GEE.js      # step 1 — Sentinel-2 export (Earth Engine)
│   ├── 2_TextureAnalysis.R         # step 2 — GLCM textures (R glcm); stacks built in QGIS
│   ├── 3_recovery.py               # step 3 — recovery analysis
│   ├── 4_rf_batch_runner.py        # step 4 — RF batch runner
│   └── 5_importance_confidence.py  # step 5 — feature importance + confidence
│
├── data/
│   ├── run_best.csv                # final experiment list (step 4 reads this)
│   ├── runs_all.csv                # full experiment grid (68 runs: 4 stacks × 17 configs)
│   ├── CME_trainingdata/           # training_70.geojson, validation_30.geojson (Copernicus EMS)
│   ├── Feature_stacks/             # 0_dNBR.tif, 1.tif, 2.tif, 3.tif (included)
│   ├── phase1/                     # step-3 inputs (available on request)
│   └── water_mask.tif              # optional; 1 = land, 0 = water (not included)
│
├── Results/
│   ├── feature_importance.csv      # step 5 output
│   ├── uncertainty_by_class.csv    # step 5 output
│   ├── batch/                      # cm_*.csv confusion matrices + results.csv (step 4)
│   ├── final_model/                # FINAL_3.tif, CHK_3.tif classified maps (included)
│   └── recovery/                   # created by step 3 (figures + recovery_by_severity.csv)
│
├── timeseries/                     # annual recovery 2021–2025
│   ├── gee_annual_recovery_timeseries.js
│   ├── recovery_timeseries.R
│   ├── recovery_timeseries.csv
│   ├── recovery_rates.csv
│   ├── GEE_sentinel_imagery/       # raw annual Sentinel-2 exports
│   └── Vodice_{NBR,NDVI}_20xx.tif  # annual index rasters 2021–2025 (included)
│
└── Vector_files/                   # clipping_mask.gpkg, croatia.gpkg
```

`config.py` also creates the `Results/{batch,final_model,recovery}/` output folders automatically. `Results/recovery/` will appear once step 3 is run.

---

## Setup

**Python** (steps 3–5):

```
pip install -r requirements.txt
```

Dependencies: `numpy`, `rasterio`, `scikit-learn`, `scikit-image`, `shapely`, `matplotlib` (optionally `GDAL`/`OGR` if training polygons come from a non-GeoJSON format in step 4).

**R** (step 2 textures):

```
install.packages(c("glcm", "terra", "raster", "corrplot"))
```

**R** (time series):

```
install.packages(c("terra", "dplyr", "ggplot2"))
```

**Google Earth Engine** (steps 1 and the annual time series): paste the `.js` files into the Earth Engine Code Editor, run, and start the export tasks.

### Paths

Everything resolves relative to the repo root (the folder that contains `Scripts/`). To point the pipeline at data stored elsewhere, set the `VODICE_ROOT` environment variable:

```
export VODICE_ROOT=/path/to/AOHRSI          # macOS / Linux
$env:VODICE_ROOT = "D:\path\to\AOHRSI"      # Windows PowerShell
set VODICE_ROOT=D:\AOHRSI                    # Windows cmd
```

---

## Reproduce

```
# 1. Download imagery — run in the Earth Engine Code Editor (exports to Drive)
#    Scripts/1_download_data_GEE.js

# 2. Textures (R) + feature stacks (QGIS VRT)
#    Scripts/2_TextureAnalysis.R -> data/Feature_stacks/{0_dNBR,1,2,3}.tif

# 3. Recovery analysis (uses pre-made index rasters — available on request)
python Scripts/3_recovery.py

# 4. Random Forest — every configuration in data/run_best.csv
python Scripts/4_rf_batch_runner.py

# 5. Final-model feature importance + prediction confidence
python Scripts/5_importance_confidence.py
```

Steps 4 and 5 run directly from the committed data. Step 3 additionally needs the pre-made index rasters, which are available on request.

---

## Data availability

**Included in this repository:**

- the four feature-stack rasters (`data/Feature_stacks/0_dNBR.tif`, `1.tif`, `2.tif`, `3.tif`) — the exact inputs the RF runs on;
- the classified final-model maps (`Results/final_model/FINAL_3.tif`, `CHK_3.tif`);
- the annual NBR/NDVI index rasters 2021–2025 (`timeseries/Vodice_{NBR,NDVI}_20xx.tif`) and the raw annual Sentinel-2 exports (`timeseries/GEE_sentinel_imagery/`);
- the vector masks (`Vector_files/clipping_mask.gpkg`, `croatia.gpkg`);
- the Copernicus EMS training/validation polygons (`data/CME_trainingdata/`);
- all result CSVs, confusion matrices, and the poster.

This means steps 4 and 5 (RF classification, importance/confidence) and the time-series recovery analysis can be re-run directly from the committed data.

**Not included** (available on request from the authors — intermediate products or large raw imagery):

- the raw Sentinel-2 L2A per-band exports from step 1;
- the per-period index rasters and severity map that step 3 reads from `data/phase1/` (pre-fire / post-fire / 2026 NDVI & NBR, `severity.tif`);
- the optional `data/water_mask.tif`.

The raw imagery can be re-exported with step 1; the remaining rasters are available on request from the authors.

---

## Tools

Python · R · QGIS · Google Earth Engine

## Sources

- Copernicus Emergency Management Service — <https://mapping.emergency.copernicus.eu/>
- Copernicus Data Space Ecosystem — <https://dataspace.copernicus.eu/>
- Key, C. H., & Benson, N. C. (n.d.). *LA-1 Landscape Assessment (LA): Sampling and Analysis Methods.*
- Viher, M., Krulić Mutavčić, B. & Kerbavčić Degač, V. (2023). *Development of bi-normalized burn ratio method on the catastrophic forest fire event 14th July 2022 near Vodice, Croatia.* Hrvatski meteorološki časopis, 56, 17–29. <https://doi.org/10.37982/hmc.56.1.1>
- Saulino, L. et al. (2020). *Detecting Burn Severity across Mediterranean Forest Types...* Remote Sensing, 12(4). <https://doi.org/10.3390/rs12040741>


# Flood Mapping on Agricultural Land, Ontario, Canada

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?logo=google&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![Sentinel-1](https://img.shields.io/badge/Sentinel--1-SAR%20C--band-2E8B57?logo=ESA&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

**Sentinel-1 SAR + Random Forest | Spring 2019 | Eastern Ontario**



---

## What this project does

This notebook maps flooded agricultural land in Eastern Ontario using Sentinel-1 C-band SAR imagery. I chose the spring 2019 Ottawa Valley floods as the study event because it was one of the more severe flood emergencies in recent Ontario history and there is good Sentinel-1 coverage for that period.

The basic idea is: after a flood, open water reflects the radar signal away from the satellite, so backscatter drops. I calculate the change in VV backscatter between a pre-flood winter composite (Jan-Mar 2019) and the flood window (Apr-May 2019), then apply a z-score threshold to flag flooded pixels. After masking out permanent water bodies, steep terrain, and non-agricultural land, I run a Random Forest classifier on top to combine multiple features.

Everything runs on Google Earth Engine through Python so there is no need to download large raster files locally.

---

## Study area and event

- **Location:** Eastern Ontario, Canada (approx. -76.6 to -74.5 W, 44.8 to 46.4 N)
- **Flood event:** Spring 2019, Province of Ontario declared a flood emergency in April
- **Agricultural context:** ~2.64 million ha of agricultural land in the study region (AAFC ACI 2019)

**Pre-flood vs. flood-period SAR backscatter**

![SAR comparison panel](outputs/figures/publication/sar_comparison_panel.png)

**Monthly SAR animation  January to August 2019**

![SAR flood progression animation](outputs/figures/animations/SAR_flood_progression_2019.gif)

---

## Results

These are the numbers from running the full notebook.

| Metric | Value |
|--------|-------|
| Total detected flood area | 83 ha |
| Flood on agricultural land | 67 ha |
| Ag land as share of total flood | 81.0% |
| Agricultural land flooded (%) | 0.003% of regional ag land |
| SAR pre-flood VV baseline | -10.33 dB (Jan-Mar mean) |
| VV shift into flood period | +0.78 dB (crop emergence) |
| Top RF feature | VV_change (importance = 0.262) |
| Multi-year trend (2016-2024) | +1.4 ha/yr increasing |
| Peak flood year | 2024, 90.4 ha |
| Lowest flood year | 2021, 24.6 ha |
| 9-year cumulative | 429 ha-years |
| Ag land at HIGH or VERY HIGH risk | 89.2% of sampled pixels |

**Main flood map  Spring 2019**

![Publication flood map Ontario 2019](outputs/figures/publication/publication_flood_map_ontario_2019.png)

**A note on RF accuracy:** Training labels are generated from the SAR threshold rule itself, so the model is essentially learning to replicate the threshold rather than validating against independent ground truth. The 100% accuracy on synthetic labels is expected but does not reflect real-world performance. Published benchmarks for this type of SAR flood classifier are 88-95% accuracy and AUC 0.85-0.96 (DeVries et al. 2020, Landuyt et al. 2019). The feature importance ranking in this notebook (VV_change > z_score > VV_post) matches what those papers report.

**A note on flood area differences:** The main 2019 analysis gives 67 ha on crops, while the multi-year analysis gives ~31 ha for the same year. The difference comes from the reference window. The main analysis uses a fixed Jan-Mar composite. The multi-year code uses a dynamic 3-month window per year, which shifts the baseline slightly. Both runs use the same detection thresholds (z < -1.5 and delta-dB < -3).

---

## Multi-year flood frequency (2016-2024)

![Multi-year flood frequency](outputs/figures/publication/multiyear_flood_frequency.png)

---

## Flood risk and vulnerability index

![Flood risk vulnerability index](outputs/figures/publication/flood_risk_vulnerability_index.png)

---

## ML model evaluation

**Random Forest confusion matrix, ROC, PR curve, and feature importance**

![RF evaluation](outputs/figures/publication/rf_evaluation.png)

**Advanced diagnostics  permutation importance, partial dependence, calibration, decision surface**

![Advanced ML diagnostics](outputs/figures/publication/advanced_ml_diagnostics.png)

---

## SAR crop temporal signatures

Monthly VV and VH profiles for different crop classes across the growing season.

![SAR crop temporal signatures](outputs/figures/publication/sar_crop_temporal_signatures.png)

---

## Full analysis dashboard

![Full analysis dashboard](outputs/figures/publication/full_analysis_dashboard.png)

---

## Output figures

All figures are saved to `outputs/figures/publication/` after running the notebook.

| File | Description | Size |
|------|-------------|------|
| `publication_flood_map_ontario_2019.png` | Main flood map with key results panel | 80 KB |
| `multiyear_flood_frequency.png` | 2016-2024 annual flood area bar chart with trend and key findings | 395 KB |
| `sar_comparison_panel.png` | Pre-flood, flood-period, and classified flood mask side by side | 220 KB |
| `flood_risk_vulnerability_index.png` | Risk index dashboard (4 panels, 89.2% at HIGH/VERY HIGH risk) | 427 KB |
| `sar_crop_temporal_signatures.png` | Monthly VV and VH profiles for 5 crop classes | 635 KB |
| `advanced_ml_diagnostics.png` | Permutation importance, partial dependence, calibration, decision surface | 435 KB |
| `full_analysis_dashboard.png` | Combined statistics summary | 367 KB |
| `rf_evaluation.png` | Confusion matrix, ROC curve, PR curve, feature importance | 251 KB |
| `timeseries_crop_analysis.png` | SAR time series with dB values | 175 KB |
| `SAR_flood_progression_2019.gif` | Animated Jan-Aug 2019 monthly SAR frames | 22 KB |

---

## Repository structure

```
flood_mapping_ontario/
 flood_mapping_agricultural_ontario.ipynb   # main analysis notebook (54 cells)
 requirements.txt
 README.md
 outputs/
     figures/
         publication/    # all PNG figures
         animations/     # SAR_flood_progression_2019.gif
```

---

## How to run it

### Requirements

- Python 3.9 or newer
- A Google Earth Engine account (free at https://code.earthengine.google.com/register)
- A GCP project with the Earth Engine API enabled

### Setup

```bash
# clone the repo
git clone https://github.com/HafizMHussain/flood-mapping-ontario.git
cd flood-mapping-ontario/flood_mapping_ontario

# create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

# install dependencies
pip install -r requirements.txt

# authenticate GEE (first time only)
earthengine authenticate

# open the notebook
jupyter lab flood_mapping_agricultural_ontario.ipynb
```

### GEE project ID

In Cell 3 of the notebook, replace `'ee-my-igis'` with your own GEE project ID.

### Runtime

Most cells finish in under a minute. The multi-year flood analysis (9 years of GEE calls) takes around 2-5 minutes depending on GEE server load. The crop temporal signatures cell fetches 10 months x 5 crop classes and can also take a few minutes.

---

## Datasets used

| Dataset | Source | Resolution | GEE collection ID |
|---------|--------|------------|-------------------|
| Sentinel-1 IW GRD | ESA / Copernicus | 10 m | `COPERNICUS/S1_GRD` |
| AAFC Annual Crop Inventory 2019 | Agriculture and Agri-Food Canada | 30 m | `AAFC/ACI` |
| SRTM Digital Elevation Model | USGS / NASA | 30 m | `USGS/SRTMGL1_003` |
| JRC Global Surface Water | EC JRC | 30 m | `JRC/GSW1_4/GlobalSurfaceWater` |

---

## Methodology

**Preprocessing**

Sentinel-1 GRD images are already stored in dB on GEE, so no log conversion is applied. The collection is filtered to descending-pass IW mode, VV and VH polarisation, and mean composites are built for the pre-flood (Jan-Mar) and flood (Apr-May) windows.

**Change detection**

For each pixel I compute delta-VV (post minus pre in dB) and a z-score normalised across the study area. Pixels where z < -1.5 and delta-VV < -3 dB are flagged as potentially flooded. A morphological opening (min then max filter, 1-pixel radius) removes small isolated detections.

**Terrain and water masking**

Permanent water (JRC occurrence >= 80%), steep terrain (slope > 5 degrees), and high elevation (> 300 m) are excluded. The result is intersected with the AAFC ACI agricultural land mask.

**Random Forest classifier**

13 features go into the RF: pre and post VV/VH, their differences, VV/VH ratio pre and post, ratio change, elevation, slope, JRC occurrence, and z-score. Labels come from the threshold rule so the classifier learns the same boundaries the thresholds define, weighted by terrain and multi-feature interaction.

**Risk index**

A composite risk score is computed per pixel as a weighted combination of flood frequency over 9 years (weight 0.45), terrain flatness (weight 0.30), and JRC seasonal water (weight 0.25), then multiplied by a crop economic value weight based on Ontario OMAFRA crop budgets.

---

## Why SAR for this problem

Optical satellites are not reliable for spring Ontario floods because cloud cover is heavy in April and May. C-band SAR at 5.6 cm wavelength passes through cloud. When land floods, the smooth water surface reflects radar energy away from the sensor (specular reflection), so VV backscatter falls to roughly -15 to -25 dB compared to -8 to -12 dB for vegetated fields. That contrast is what makes temporal change detection work well here.

One limitation is that flooding under dense vegetation canopy is hard to detect with SAR because the canopy scatters the signal before it reaches the water surface. This is probably why the detected area is relatively small at 83 ha total out of 2.64 million ha of regional agriculture. Dense corn or soybean canopy in April absorbs much of the microwave energy before it reaches any standing water underneath.

---

## References

- DeVries, B., Huang, C., Armston, J., Huang, W., Jones, J.W., Lang, M.W. (2020). Rapid and robust monitoring of flood events using Sentinel-1 and Landsat data on the Google Earth Engine. *Remote Sensing of Environment*, 240, 111664.
- Twele, A., Cao, W., Plank, S., Martinis, S. (2016). Sentinel-1-based flood mapping: a fully automated processing chain. *International Journal of Remote Sensing*, 37, 2990-3004.
- Landuyt, L., Van Wesemael, A., Schumann, G.J.P., Hostache, R., Verhoest, N.E.C., Van Coillie, F.M.B. (2019). Flood mapping based on synthetic aperture radar: an assessment of established approaches. *IEEE Transactions on Geoscience and Remote Sensing*, 57(2), 722-739.
- Baghdadi, N., Zribi, M. (2016). *Land surface remote sensing in continental hydrology*. ISTE Press / Elsevier.
- Pekel, J.F., Cottam, A., Gorelick, N., Belward, A.S. (2016). High-resolution mapping of global surface water and its long-term changes. *Nature*, 540, 418-422.
- AAFC (2019). Annual Crop Inventory. Agriculture and Agri-Food Canada. https://www.agr.gc.ca/atlas/aci

---


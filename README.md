# 30DayMapChallenge 2021

A collection of maps, geospatial workflows, and animations created for the [#30DayMapChallenge](https://github.com/tjukanovt/30DayMapChallenge) (originally created by Topi Tjukanov). The repository combines Python, R, Google Earth Engine, and QGIS workflows—primarily focused on Chilean and global geospatial datasets.

Additional datasets and project resources are available via [Google Drive](https://drive.google.com/drive/folders/1ECTE8wcxsj2rFyp0f8pB7K5HojM3LL0p?usp=sharing).

## Map Gallery

<p float="left">
  <img src="maps/30DayMapChallengeDay01.png" alt="Day 01" width="260" />
  <img src="maps/30DayMapChallengeDay02.png" alt="Day 02 - Lines" width="260" />
  <img src="maps/30DayMapChallengeDay03.png" alt="Day 03" width="260" />
  <img src="maps/30DayMapChallengeDay04.png" alt="Day 04" width="260" />
  <img src="maps/30DayMapChallengeDay05.png" alt="Day 05" width="260" />
  <img src="maps/30DayMapChallengeDay06.png" alt="Day 06" width="260" />
  <img src="maps/30DayMapChallengeDay07-08.png" alt="Days 07-08 - Green and Blue" width="420" />
  <img src="maps/30DayMapChallengeDay09.png" alt="Day 09" width="280" />
  <img src="maps/30DayMapChallengeDay11.png" alt="Day 11 - 3D" width="260" />
  <img src="maps/30DayMapChallengeDay12.png" alt="Day 12 - Population" width="260" />
  <img src="maps/30DayMapChallengeDay13.png" alt="Day 13 - Natural Earth" width="420" />
  <img src="maps/30DayMapChallengeDay14-16.png" alt="Days 14-16 - Bivariate Rural/Urban Population" width="260" />
</p>

### Animated Maps (Google Earth Engine)

<p float="left">
  <img src="maps/30DayMapChallengeDay17.gif" alt="Day 17 - Embalse Convento Viejo NDVI (1985-2019)" width="360" />
  <img src="maps/30DayMapChallengeDay18.gif" alt="Day 18 - Embalse Convento Viejo Water (1985-2019)" width="360" />
</p>

## Repository Structure

```text
.
├── main.ipynb                  # Python workflows for Days 2, 7-8, 10, 12, 13, and extra experiments
├── notebooks/
│   ├── day17-18.ipynb          # Google Earth Engine Landsat time-series GIFs (Embalse Convento Viejo)
│   └── day19.ipynb             # Google Earth Engine cloud-masked Sentinel-2 RGB composite
├── script/
│   ├── 30DayMapChallenge.R     # R bivariate choropleth map (O'Higgins Region, 2017 Chilean Census)
│   └── theme_map.R             # Custom ggplot2 map theme helper
├── maps/                       # Rendered static maps (PNG), animations (GIF), elbow plot, and 3D HTML export
├── tmap_style_previews/        # Reference previews for built-in tmap styles
├── 30DayMapChallenge.qgz       # QGIS project file
├── 30DayMapChallenge.Rproj     # RStudio project file
├── 30DayMapChallenge.Rmd       # R Markdown notebook (and rendered 30DayMapChallenge.html)
├── ffmpeg code.txt             # Reference ffmpeg commands for assembling animation frames into MP4
└── xd.txt                      # R package installation/timing utility snippet
```

## Workflows & Highlights

- **Day 02 — Lines (`main.ipynb`):** Downloads and plots the OpenStreetMap street network for Easter Island, Chile using `osmnx`, exporting the graph to GeoPackage.
- **Days 07–08 — Green and Blue (`main.ipynb`):** Joins Chilean municipal tabular data (`sdm-102021.csv`) with commune boundaries (`COMUNAS_2020.shp`) using `pandas` and `geopandas`.
- **Day 10 — Raster (`main.ipynb`, `ffmpeg code.txt`):** Retrieves global ERA5 ocean wave reanalysis data (`cdsapi`), computes wave energy period and wave power with `xarray`/`rioxarray`, and renders global significant wave height (`swh`) frames with `cartopy` for video encoding via `ffmpeg`.
- **Day 11 — 3D (`30DayMapChallenge.qgz`, `maps/30DayMapChallenge11.html`):** 3D map visualization built in QGIS and exported via the `Qgis2threejs` plugin.
- **Day 12 — Population (`main.ipynb`):** Processes 2017 Chilean Census block-level microdata for Concepción (`geopandas`, `matplotlib`) and exports cleaned layers to GeoPackage.
- **Day 13 — Natural Earth (`main.ipynb`):** Loads Natural Earth 10m vector layers (coastlines, oceans, ports), determines cluster count via the elbow method (`maps/kmeans_elbow.png`), and maps K-Means clusters of global ports (`scikit-learn`, `cartopy`).
- **Days 14–16 — Bivariate Map (`script/30DayMapChallenge.R`, `script/theme_map.R`):** Creates a 3x3 bivariate choropleth map of rural vs. urban population for the O'Higgins Region (2017 Chilean Census) using `sf`, `ggplot2`, `cowplot`, and `ggsn`.
- **Days 17–18 — Land & Water Time Series (`notebooks/day17-18.ipynb`):** Uses Google Earth Engine (`ee`) and `geemap` to generate 1985–2019 Landsat NDVI and false-color (NIR/Red/Green) animations of Embalse Convento Viejo, Chile.
- **Day 19 — Island(s) (`notebooks/day19.ipynb`):** Builds a cloud-masked Sentinel-2 (`COPERNICUS/S2`) median RGB composite over the Juan Fernández Archipelago area in `geemap`.

## Tech Stack

- **Python:** `geopandas`, `pandas`, `numpy`, `matplotlib`, `cartopy`, `osmnx`, `xarray`, `rioxarray`, `cdsapi`, `scikit-learn`, `earthengine-api`, `geemap`, `ipywidgets`
- **R:** `sf`, `tidyverse`, `ggplot2`, `cowplot`, `ggsn`, `viridis`, `raster`, `terra`, `tmap`, `classInt`, `spData`, `magrittr`, `rmarkdown`
- **GIS & Media Tools:** QGIS (`Qgis2threejs` plugin), `ffmpeg`

## Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/maniconaji/30DayMapChallenge2021.git
   cd 30DayMapChallenge2021
   ```

2. **Data preparation:**
   Raw spatial datasets under `data/` (and generated `.js` scene assets) are excluded via `.gitignore`. Download the external datasets from the [Google Drive folder](https://drive.google.com/drive/folders/1ECTE8wcxsj2rFyp0f8pB7K5HojM3LL0p?usp=sharing) and place them under `./data/` matching the paths referenced in the notebooks and R scripts.

3. **Run Python notebooks:**
   Install the Python geospatial dependencies listed above in a Python 3.8+ environment, then launch Jupyter:
   ```bash
   jupyter notebook
   ```
   - For `main.ipynb` (Day 10), configure a Copernicus Climate Data Store (`cdsapi`) API key before requesting ERA5 data.
   - For `notebooks/day17-18.ipynb` and `notebooks/day19.ipynb`, authenticate your Google Earth Engine account when prompted (`ee.Authenticate()`).

4. **Run R scripts:**
   Open `30DayMapChallenge.Rproj` in RStudio, source `script/theme_map.R`, and run `script/30DayMapChallenge.R` (note that `script/30DayMapChallenge.R` checks and installs required CRAN packages; adjust the hardcoded `lib` path if needed for your local R installation).

5. **QGIS project:**
   Open `30DayMapChallenge.qgz` in QGIS to inspect or re-export the GIS layouts and 3D scenes.

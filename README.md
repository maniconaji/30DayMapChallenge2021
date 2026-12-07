# #30DayMapChallenge — 2021

A portfolio of static maps, 3D terrain scenes, and satellite time-series animations created for the [#30DayMapChallenge](https://github.com/tjukanovt/30DayMapChallenge) (2021 edition, initiated by Topi Tjukanov). The repository brings together **Python**, **R**, **QGIS**, and **Google Earth Engine** workflows, focusing primarily on Chilean geospatial datasets alongside global analyses.

> **External Datasets:** Large raw spatial layers under `data/` are excluded via `.gitignore` and hosted in this [Google Drive folder](https://drive.google.com/drive/folders/1ECTE8wcxsj2rFyp0f8pB7K5HojM3LL0p?usp=sharing).

---

## Challenge Index

| Day | Theme | Map / Analysis | Primary Tools & Source | Data Source |
| :--- | :--- | :--- | :--- | :--- |
| **01** | Points | K-Means clustering (`k = 6`) of Chilean Wastewater Treatment Plants (PTA) | QGIS (`30DayMapChallenge.qgz`) | IDE Chile |
| **02** | Lines | Logarithmic road-length classification on Easter Island (Rapa Nui) | Python (`main.ipynb` — `osmnx`), QGIS | OpenStreetMap |
| **03** | Polygons | COVID-19 total deaths by commune in O'Higgins Region (as of 29-10-2021, Jenks) | QGIS (`30DayMapChallenge.qgz`) | MinCiencia, IDE Chile |
| **04** | Hexagons | Hexagonal elevation grid (0–823 m) of Chiloé Province | QGIS (`30DayMapChallenge.qgz`) | SRTM, IDE Chile |
| **05** | OpenStreetMap | Road intersection density per hexagon on Easter Island (Rapa Nui) | QGIS (`30DayMapChallenge.qgz`) | OpenStreetMap |
| **06** | Red | Elevation contours (`<100 m` to `>500 m`) on Easter Island in a red palette | QGIS (`30DayMapChallenge.qgz`) | SRTM |
| **07–08** | Green & Blue | Mental Disability Subsidy (Oct 2021) — beneficiaries & total amount (`m$`) across O'Higgins, Maule, Ñuble, and Biobío | Python (`main.ipynb`), QGIS | IPS, IDE Chile |
| **09** | Monochrome | Grayscale shaded topographic relief of O'Higgins Region | QGIS (`30DayMapChallenge.qgz`) | SRTM |
| **10** | Raster | Global ERA5 significant wave height (`swh`) & wave power animation frames | Python (`main.ipynb`), `ffmpeg` (`ffmpeg code.txt`) | Copernicus ERA5 (`cdsapi`) |
| **11** | 3D | 3D topographic relief extrusion of O'Higgins Region | QGIS + `Qgis2threejs` (`maps/30DayMapChallenge11.html`) | SRTM |
| **12** | Population | Block-level bivariate density (`<5` vs. `>65` years) in Concepción | Python (`main.ipynb`), QGIS | 2017 Chilean Census (INE) |
| **13** | Natural Earth | Unsupervised K-Means clustering (`k = 3`, elbow method) of global ports | Python (`main.ipynb` — `scikit-learn`, `cartopy`) | Natural Earth (10m) |
| **14–16** | Urban / Rural | 3×3 bivariate choropleth of rural vs. urban population in O'Higgins Region | R (`script/30DayMapChallenge.R`, `script/theme_map.R`) | 2017 Chilean Census (INE) |
| **17** | Land | 1985–2019 Landsat NDVI time-series animation of Embalse Convento Viejo | Python (`notebooks/day17-18.ipynb` — GEE, `geemap`) | USGS Landsat |
| **18** | Water | 1985–2019 Landsat false-color (NIR/R/G) water dynamics of Embalse Convento Viejo | Python (`notebooks/day17-18.ipynb` — GEE, `geemap`) | USGS Landsat |
| **19** | Island(s) | Cloud-masked Sentinel-2 median RGB composite over Juan Fernández Archipelago | Python (`notebooks/day19.ipynb` — GEE, `geemap`) | Copernicus Sentinel-2 |

---

## Map Gallery

### Static Maps

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Day 01 — Points</strong><br>
      <em>K-Means Clustering of Chilean Wastewater Treatment Plants</em><br><br>
      <img src="maps/30DayMapChallengeDay01.png" alt="Day 01 - Points" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Day 02 — Lines</strong><br>
      <em>Logarithmic Road Length on Easter Island (OSMnx)</em><br><br>
      <img src="maps/30DayMapChallengeDay02.png" alt="Day 02 - Lines" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Day 03 — Polygons</strong><br>
      <em>COVID-19 Deaths by Commune in O'Higgins Region (Jenks)</em><br><br>
      <img src="maps/30DayMapChallengeDay03.png" alt="Day 03 - Polygons" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Day 04 — Hexagons</strong><br>
      <em>Hexagonal Elevation Map of Chiloé Province (SRTM)</em><br><br>
      <img src="maps/30DayMapChallengeDay04.png" alt="Day 04 - Hexagons" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Day 05 — OpenStreetMap</strong><br>
      <em>Road Intersections per Hexagon on Easter Island</em><br><br>
      <img src="maps/30DayMapChallengeDay05.png" alt="Day 05 - OpenStreetMap" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Day 06 — Red</strong><br>
      <em>Elevation Contours of Easter Island (SRTM)</em><br><br>
      <img src="maps/30DayMapChallengeDay06.png" alt="Day 06 - Red" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Days 07–08 — Green &amp; Blue</strong><br>
      <em>Mental Disability Subsidy (Oct 2021): Beneficiaries (Green) &amp; Total Amount (Blue) across Central-South Chile</em><br><br>
      <img src="maps/30DayMapChallengeDay07-08.png" alt="Days 07-08 - Green and Blue" width="760" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Day 09 — Monochrome</strong><br>
      <em>Shaded Topographic Relief of O'Higgins Region</em><br><br>
      <img src="maps/30DayMapChallengeDay09.png" alt="Day 09 - Monochrome" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Day 11 — 3D</strong><br>
      <em>3D Relief Extrusion of O'Higgins Region (Qgis2threejs)</em><br><br>
      <img src="maps/30DayMapChallengeDay11.png" alt="Day 11 - 3D" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Day 12 — Population</strong><br>
      <em>Block-Level Bivariate Age Density (&lt;5 vs. &gt;65) in Concepción</em><br><br>
      <img src="maps/30DayMapChallengeDay12.png" alt="Day 12 - Population" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Days 14–16 — Urban / Rural Bivariate</strong><br>
      <em>Rural vs. Urban Population Distribution in O'Higgins Region (R)</em><br><br>
      <img src="maps/30DayMapChallengeDay14-16.png" alt="Days 14-16 - Bivariate Rural/Urban Population" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Day 13 — Natural Earth</strong><br>
      <em>Unsupervised K-Means Clustering of Global Ports (k = 3)</em><br><br>
      <img src="maps/30DayMapChallengeDay13.png" alt="Day 13 - Natural Earth" width="760" />
    </td>
  </tr>
</table>

### Animated Maps (Google Earth Engine)

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Day 17 — Land (NDVI, 1985–2019)</strong><br>
      <em>Embalse Convento Viejo, Chile</em><br><br>
      <img src="maps/30DayMapChallengeDay17.gif" alt="Day 17 - Embalse Convento Viejo NDVI (1985-2019)" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>Day 18 — Water (False Color NIR/R/G, 1985–2019)</strong><br>
      <em>Embalse Convento Viejo, Chile</em><br><br>
      <img src="maps/30DayMapChallengeDay18.gif" alt="Day 18 - Embalse Convento Viejo Water (1985-2019)" width="380" />
    </td>
  </tr>
</table>

---

## Repository Structure

```text
.
├── main.ipynb                  # Python workflows for Days 02, 07–08, 10, 12, and 13
├── notebooks/
│   ├── day17-18.ipynb          # Google Earth Engine Landsat time-series GIFs (Embalse Convento Viejo)
│   └── day19.ipynb             # Google Earth Engine cloud-masked Sentinel-2 RGB composite
├── script/
│   ├── 30DayMapChallenge.R     # R bivariate choropleth map (O'Higgins Region, 2017 Chilean Census)
│   └── theme_map.R             # Custom ggplot2 map theme helper
├── maps/                       # Exported static PNGs, GEE GIFs, elbow plot, and 3D HTML scene
│   ├── 30DayMapChallenge11.html # Interactive Qgis2threejs 3D viewer export
│   └── kmeans_elbow.png        # Elbow method plot for Day 13 port clustering
├── tmap_style_previews/        # Reference previews for built-in R tmap styles
├── 30DayMapChallenge.qgz       # QGIS project containing map layouts and styling
├── 30DayMapChallenge.Rproj     # RStudio project file
├── 30DayMapChallenge.Rmd       # R Markdown notebook (rendered to 30DayMapChallenge.html)
├── ffmpeg code.txt             # Reference ffmpeg commands for encoding Day 10 frames into MP4
└── xd.txt                      # R package installation/timing utility snippet
```

---

## Tech Stack

- **Python:** `geopandas`, `pandas`, `numpy`, `matplotlib`, `cartopy`, `osmnx`, `xarray`, `rioxarray`, `cdsapi`, `scikit-learn`, `earthengine-api`, `geemap`, `ipywidgets`
- **R:** `sf`, `tidyverse`, `ggplot2`, `cowplot`, `ggsn`, `viridis`, `raster`, `terra`, `tmap`, `classInt`, `spData`, `magrittr`, `rmarkdown`
- **GIS & Media:** QGIS (`Qgis2threejs` plugin), `ffmpeg`

---

## Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/maniconaji/30DayMapChallenge2021.git
   cd 30DayMapChallenge2021
   ```

2. **Download external datasets:**
   Download the spatial layers from the [Google Drive folder](https://drive.google.com/drive/folders/1ECTE8wcxsj2rFyp0f8pB7K5HojM3LL0p?usp=sharing) and place them under `./data/` matching the paths used in the notebooks and R scripts.

3. **Run Python notebooks:**
   Install the Python geospatial dependencies listed above in a Python 3.8+ environment and launch Jupyter:
   ```bash
   jupyter notebook
   ```
   - **Day 10 (`main.ipynb`):** Configure a Copernicus Climate Data Store (`cdsapi`) API key before downloading ERA5 data.
   - **Days 17–19 (`notebooks/`):** Authenticate your Google Earth Engine account when prompted (`ee.Authenticate()`).

4. **Run R scripts:**
   Open `30DayMapChallenge.Rproj` in RStudio, source `script/theme_map.R`, and run `script/30DayMapChallenge.R` (adjust the `lib` path if needed for your local R installation).

5. **Inspect QGIS layouts & 3D scene:**
   Open `30DayMapChallenge.qgz` in QGIS to inspect or re-export the cartographic layouts and `Qgis2threejs` 3D model.

---

## Author & Attribution

- **Author:** Manuel Huerta ([@maniconaji](https://github.com/maniconaji))
- **Challenge:** [#30DayMapChallenge](https://github.com/tjukanovt/30DayMapChallenge) by Topi Tjukanov

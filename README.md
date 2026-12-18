<div>
    <img src='https://github.com/user-attachments/assets/b7b5fc0e-e944-4c58-8aa3-f64c4552be78' alt='MapBiomas Paraguay' height='auto' width='220' align='right'>
</div>

# MAPBIOMAS PARAGUAY – COLLECTION 3 (LAND COVER)

**English** | [Español](./README-ES.md)

Developed by the **MapBiomas Paraguay** team (Guyra Paraguay), as part of the [MapBiomas Network](https://mapbiomas.org/).

---

## About

This repository contains the scripts and resources for the annual mapping of land use and land cover (LULC) in **Paraguay**, corresponding to **Collection 3** of the MapBiomas Paraguay initiative. The mapping is based on multi-temporal **Landsat (30 m)** imagery and covers the full national territory for the **1985–2025** time series.

Collection 3 is the first MapBiomas Paraguay collection produced **entirely in-house** under a unified national methodology. Collections 1 and 2 were built from the *a posteriori* integration of the MapBiomas Chaco and MapBiomas Bosque Atlántico Alto Paraná products; Collection 3 replaces that approach with a single pipeline developed from scratch by the national team.

Most geospatial processing routines were developed for the **Google Earth Engine (GEE)** platform (JavaScript). Complementary calibration, outlier analysis, and validation routines use **Python** (JupyterLab, `earthengine-api`, `geemap`, `scikit-learn`, `geopandas`).

The classification workflow includes region definition, mosaic generation, stable-map and sample preparation, per-region Random Forest classification, and a chain of spatial–temporal post-processing filters to ensure the consistency of the maps.

For the detailed methodology and technical specifications, refer to the [Algorithm Theoretical Basis Document (ATBD)](https://paraguay.mapbiomas.org/descargas/documentos-descriptivos-del-metodo-atbd/).

---

## Repository Structure

The territory is processed across **8 operational regions** (`reg_1`..`reg_8`). The repository is organized by pipeline stage. Folders are numbered by stage; script file prefixes follow the project's internal step nomenclature.

| Folder | Content |
|---|---|
| [`modules/`](./modules) | Reusable GEE modules: region-field normalization (`aoi_field_normalization`, `loadRegionCol3Fixed()`) and the annual Landsat mosaic builder (`01_MapBiomas_mosaics_v3`). |
| [`step-0-regions/`](./step-0-regions) | Selection and export of the 8 operational regions. |
| [`step-2-samples/`](./step-2-samples) | Stable-map generation and annual training-sample extraction, including complementary forest-plantation samples. |
| [`step-3-classification/`](./step-3-classification) | Annual per-region Random Forest classification (`step2_reg_1`..`step2_reg_8`). |
| [`step-4-filters/`](./step-4-filters) | Post-classification filter chain (`step3_00` → `step3_14`) plus auxiliary layers (`step3_AUX-*`). |
| [`tools/`](./tools) | Auxiliary and diagnostic scripts (sample inspection, output comparison, trajectory review, toolkit). |
| [`analytics/`](./analytics) | Area and statistics computation over the final LULC products. |

Each `step-*` folder may include a `python/` subfolder with the complementary Jupyter notebooks for that stage (e.g. sample outliers, class balancing / calibration).

> **Note:** a local `_gee-sync/` mirror of the GEE repository is kept for two-way synchronization with Earth Engine. It is **not** part of this repository (git-ignored); GitHub is publish-only.

---

## Processing Workflow

The scripts run in the following order:

1. **Regions** (`step-0-regions`) — define and export the 8 operational regions.
2. **Mosaics** (`modules/01_MapBiomas_mosaics_v3`) — build the annual Landsat mosaics (196 spectral + 4 topographic features: ELEV, SLOPE, ASPECT, HAND).
3. **Samples** (`step-2-samples`) — generate the stable map and extract annual training samples per region.
4. **Classification** (`step-3-classification`) — train and apply a per-region Random Forest classifier for each year.
5. **Post-classification filters** (`step-4-filters`) — apply the `step3_00` → `step3_14` chain (merge/integration, gap fill, spatial, urban, topographic, spatial–temporal transitions, temporal, frequency, trajectories, false regrowth, silviculture, inundables, temporal mode, 2nd spatial, final spatial shape), chained by asset name in execution order.
6. **Analytics** (`analytics`) — compute area and statistics from the final time series.

The main products are exported to `projects/mapbiomas-paraguay/assets/LAND-COVER/COLLECTION-3/`.

---

## Citation

If you use any part of this repository or the resulting data, please cite MapBiomas accordingly. For official data access and citation guidelines, see the [MapBiomas Terms of Use](https://mapbiomas.org/). MapBiomas data are public, open, and free under the Creative Commons CC-BY license.

---

## Contact

For questions, technical suggestions, or issue reports, contact the MapBiomas Paraguay team:

- **Camilo Benítez** — GitHub focal point: [camilo@guyra.org.py](mailto:camilo@guyra.org.py)
- **Claudia Palacios** — lead developer: [cpalacios01@gmail.com](mailto:cpalacios01@gmail.com)
- **MapBiomas Paraguay Network**: [mapbiomasparaguay@gmail.com](mailto:mapbiomasparaguay@gmail.com)

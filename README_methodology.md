# Operation Green Horizon — Methodology & the No-Code Path

Goal: find **land suitable for agriculture within a 1.5-hour drive of Kigali**.

There are two ways to run this analysis. They use the **same data and logic** — pick by whether
you'd rather write code or click layers.

| | Reproducible / automatable | Easy to read & tweak visually |
|---|---|---|
| **Notebook** (`kigali_arable_land_v2.ipynb`) | ✅ | ⚠️ needs GEE setup |
| **QGIS** (below) | ⚠️ manual | ✅ point-and-click |

---

## Why v2 changed the criteria

The original notebook (`kigali_arable_land.ipynb`) mapped *"not-a-city, near-water, medium-slope."*
Those are proxies, not arability. Three problems:

1. **No soil and no rainfall** — the two biggest drivers of whether land can be farmed.
2. **`slope > 5°` threw out Rwanda's best land.** Valley-bottom marshlands (slope < 5°) are the
   country's prime rice/horticulture zones. v2 keeps them.
3. **"Within 2 km of permanent water" was a hard gate.** Rwanda is rain-fed (~1,000–1,400 mm/yr),
   so water proximity is an *irrigation bonus*, not a requirement. v2 demotes it.

v2 replaces the binary AND with a **weighted suitability score (0–1)** — the standard approach in
land-suitability studies (Multi-Criteria Decision Analysis / weighted overlay):

```
suitability = 0.30·landcover + 0.25·soil + 0.20·rainfall + 0.20·slope + 0.05·water_bonus
```

Built-up, open water, and snow are hard-excluded (score forced to 0).

---

## Data sources (all free)

| Layer | Dataset | Where to get it |
|-------|---------|-----------------|
| Land cover (10 m) | ESA WorldCover 2021 | https://esa-worldcover.org · GEE: `ESA/WorldCover/v200` |
| Soil (pH, organic C) | ISRIC SoilGrids | https://soilgrids.org · GEE: `projects/soilgrids-isric/*` |
| Rainfall | CHIRPS | GEE: `UCSB-CHG/CHIRPS/DAILY` |
| Slope | USGS SRTM 30 m | GEE: `USGS/SRTMGL1_003` |
| Surface water | JRC Global Surface Water | GEE: `JRC/GSW1_4/GlobalSurfaceWater` |
| Travel radius | OpenRouteService isochrone | https://openrouteservice.org/dev (free key) |
| **Crop suitability (ready-made)** | **FAO GAEZ v4** | **https://gaez.fao.org** — download rasters, use in QGIS |

> **FAO GAEZ is the "don't reinvent the wheel" option.** It publishes agro-ecological
> *crop-suitability* rasters built from climate + soil + terrain — exactly what we approximate
> here. It isn't a clean GEE asset, so use it in the QGIS path below.

---

## The no-code path — QGIS

[QGIS](https://qgis.org) is free desktop GIS. This reproduces the analysis by clicking, and is the
easiest way to *look at* and *adjust* the layers.

### 1. Install
Download QGIS LTR from https://qgis.org/download. Open it.

### 2. Get the layers
- **ESA WorldCover:** download the 10 m tile for Rwanda from https://esa-worldcover.org, or add as
  a WMS. Drag the GeoTIFF into QGIS.
- **SRTM slope:** download SRTM for Rwanda (e.g. https://dwtkns.com/srtm30m), then
  `Raster ▸ Analysis ▸ Slope`.
- **SoilGrids pH:** https://soilgrids.org ▸ download the pH layer (or add their WCS).
- **CHIRPS rainfall** and **FAO GAEZ suitability:** download GeoTIFFs from their portals and drag in.

### 3. Reclassify each layer to a 0–1 score
`Raster ▸ Raster Calculator` (or the **Reclassify by table** tool). Example for slope:

```
("slope@1" <= 2) * 0.7
+ ("slope@1" > 2 AND "slope@1" <= 12) * 1.0
+ ("slope@1" > 12 AND "slope@1" <= 25) * 0.6
+ ("slope@1" > 25 AND "slope@1" <= 30) * 0.3
```

Do the same for land cover, soil pH, and rainfall using the thresholds in the table above.

### 4. Weighted overlay
`Raster ▸ Raster Calculator`:

```
0.30*"lc_score@1" + 0.25*"soil_score@1" + 0.20*"rain_score@1" + 0.20*"slope_score@1"
```

### 5. Clip to the 1.5-hour radius
Generate the isochrone (ORS, or the **ORS Tools** QGIS plugin), then
`Raster ▸ Extraction ▸ Clip Raster by Mask Layer`.

### 6. Threshold & read the result
Raster Calculator: `"suitability@1" >= 0.6` → your candidate farmland.
`Raster ▸ Conversion ▸ Polygonize` turns it into polygons you can measure and export.

The notebook writes `kigali_suitable_zones.geojson` — **drag that straight into QGIS** to compare
the coded result against your visual one.

---

## Which should you use?

- **Just exploring / want to see and tweak fast** → QGIS.
- **Want it repeatable, shareable, or run for other cities** → the v2 notebook (change `CITY_NAME`
  and `KIGALI_CENTER` in the config cell).
- **Want the least effort with defensible numbers** → start from **FAO GAEZ** suitability in QGIS,
  then just clip to the travel radius.

*Operation Green Horizon — Conrad Jabo*

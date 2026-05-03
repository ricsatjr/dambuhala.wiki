# Data Sources

All primary spatial inputs used by `dambuhala` are freely available without registration or license fees unless noted.

---

## Digital Elevation Models

### MERIT DEM
- **Resolution:** ~90m
- **Coverage:** Global
- **Key feature:** Specifically processed to remove DEM artifacts (stripe noise, absolute bias, speckle) that affect hydrological analysis. River profiles derived from MERIT DEM are significantly smoother and more hydrologically consistent than raw SRTM or ASTER.
- **Download:** http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/
- **Recommended for:** River network extraction, longitudinal profile derivation, large-scale inundation modeling

### MERIT Hydro
- **Resolution:** ~90m
- **Coverage:** Global
- **Key feature:** Pre-derived hydrographic layers (flow direction, flow accumulation, river centerlines, catchment boundaries) based on MERIT DEM. Eliminates the need to perform flow routing from scratch.
- **Download:** http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_Hydro/
- **Recommended for:** River network and catchment delineation without local DEM processing

### ALOS World 3D (AW3D30)
- **Resolution:** 12.5m (commercial) / 30m (free)
- **Coverage:** Global
- **Key feature:** Higher resolution than MERIT DEM; better representation of narrow river channels and valley cross-sections. The 12.5m product provides meaningfully better channel geometry than 30m alternatives.
- **Download (30m free):** https://www.eorc.jaxa.jp/ALOS/en/dataset/aw3d30/aw3d30_e.htm
- **Philippine note:** Good coverage of the Philippines; preferred over SRTM for cross-section extraction in narrow mountain valleys

### SRTM (NASA)
- **Resolution:** 30m (1 arc-second)
- **Coverage:** Global (60°N to 56°S)
- **Download:** https://earthexplorer.usgs.gov/
- **Notes:** Widely used but contains more hydrological artifacts than MERIT DEM. Use MERIT DEM in preference for routing applications.

---

## River Networks

### MERIT Hydro (recommended)
See above. Provides ready-to-use river centerlines and catchment boundaries consistent with the MERIT DEM terrain.

### OpenStreetMap
- Useful for visual verification of river alignment and dam location
- Access via `osmnx` Python library or QGIS OSM plugin
- Quality varies; not recommended as primary hydrographic source

---

## Philippine-Specific Data

### NAMRIA (National Mapping and Resource Information Authority)
- Topographic maps at 1:50,000 and 1:10,000 scales
- Useful for spot elevation verification and settlement identification
- Available through NAMRIA offices; some layers available via geoportal.gov.ph

### PSA (Philippine Statistics Authority)
- Barangay-level population data
- Useful for downstream exposure estimation
- Available at: https://psa.gov.ph

### PhilAtlas
- Barangay-level demographic and geographic data
- Accessible at: https://www.philatlas.com

### NWRB (National Water Resources Board)
- Registry of large dams in the Philippines
- Dam height, type, and reservoir capacity data for registered dams
- Contact: https://www.nwrb.gov.ph

---

## Satellite Imagery

For visual verification of dam dimensions, reservoir extent, and downstream land use:

- **Google Earth** — historical imagery useful for reservoir extent verification
- **Sentinel-2** (ESA Copernicus) — 10m multispectral, free, accessible via https://scihub.copernicus.eu or `sentinelsat` Python library
- **Landsat** (USGS) — 30m, long historical archive, free via https://earthexplorer.usgs.gov

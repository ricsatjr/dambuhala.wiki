# Development Roadmap

## Phase 1 — Breach Hydrograph
*Status: in progress*

The first phase is self-contained and has no GIS dependencies. It covers the estimation of peak discharge and the generation of a time-varying breach hydrograph from empirical inputs.

- [ ] `breach/peak_discharge.py` — multiple empirical peak discharge models
  - [ ] Wang et al. (2018)
  - [ ] Froehlich (1995)
  - [ ] MacDonald & Langridge-Monopolis (1984)
  - [ ] Von Thun & Gillette (1990)
  - [ ] Pierce et al. (2010)
- [ ] Uncertainty envelope output (min / median / max across models)
- [ ] `breach/parameters.py` — empirical breach geometry by dam type (earthfill, rockfill, concrete gravity)
- [ ] `breach/hydrograph.py` — cleaned and improved Beta distribution hydrograph class
- [ ] `outputs/hydrograph.py` — CSV export (time vs. discharge, one file per model + envelope)

---

## Phase 2 — Inputs Pipeline
*Status: planned*

Automated acquisition and processing of freely available spatial data to derive the hydraulic inputs needed by the breach module without site-specific engineering data.

- [ ] `inputs/dem.py`
  - [ ] Automated download of MERIT DEM for a given bounding box or dam coordinate
  - [ ] Automated download of ALOS World 3D (12.5m) as higher-resolution alternative
  - [ ] Basic hydrological conditioning (sink filling, flow direction)
- [ ] `inputs/reservoir.py`
  - [ ] Bathtub fill algorithm (upstream DEM fill from dam crest elevation)
  - [ ] Area-elevation curve generation
  - [ ] Reservoir volume (Vw) and surface area estimation
  - [ ] Water height (Hw) estimation from operational level or dam height

---

## Phase 3 — Flood Inundation
*Status: planned*

Downstream flood routing using LISFLOOD-FP, driven by the breach hydrograph from Phase 1 and the conditioned DEM from Phase 2.

- [ ] `inundation/preprocess.py`
  - [ ] River centerline extraction from conditioned DEM (pysheds)
  - [ ] MERIT Hydro integration as alternative river network source
  - [ ] DEM conditioning for LISFLOOD-FP (thalweg burning, profile smoothing)
  - [ ] Upstream boundary condition point placement (dam location on river network)
- [ ] `inundation/lisflood.py`
  - [ ] LISFLOOD-FP v5.9 input file generation (.par, .bci, .bdy)
  - [ ] Execution interface (subprocess or BMI)
  - [ ] Output parsing (depth rasters per timestep, maximum depth raster)
- [ ] `outputs/spatial.py`
  - [ ] Depth zone classification (e.g., 0–0.5m, 0.5–1m, 1–2m, 2–5m, >5m)
  - [ ] Raster to vector conversion (flood extent polygons per depth zone)
  - [ ] GeoPackage export with depth zone layers
  - [ ] Optional: flood arrival time raster

---

## Future Considerations
*Not yet scoped*

- Reservoir sedimentation and trap efficiency estimation
- Overtopping vs. piping failure mode differentiation
- Integration with downstream exposure data (population, infrastructure)
- Batch processing for multiple breach scenarios
- Web-based interface or QGIS plugin

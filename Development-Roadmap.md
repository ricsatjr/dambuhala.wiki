# Development Roadmap

## Current Status

Phase 1 is underway. Phases 2 and 3 are planned.

---

## Phase 1 — Breach Hydrograph

- [ ] Peak discharge: empirical models using Vw and Hw, as found in Wang et al. (2018)
- [ ] Uncertainty envelope (min / median / max across models)
- [ ] Empirical breach geometry parameters by dam type (earthfill, rockfill, concrete)
- [ ] Breach hydrograph generation (Beta distribution method)
- [ ] CSV export of hydrograph results

## Phase 2 — Inputs Pipeline

- [ ] Automated DEM acquisition (MERIT DEM, MERIT Hydro, ALOS World 3D)
- [ ] Reservoir characterization from DEM (area-elevation curve, volume estimation)
- [ ] Dam location input (coordinate-based)

## Phase 3 — Flood Routing Inputs

- [ ] DEM conditioning and river network extraction (pysheds-based)
- [ ] Conditioned DEM export (GeoTIFF)
- [ ] Breach hydrograph export in standard formats compatible with common flood routing models
- [ ] Boundary condition file generation
- [ ] Documentation of compatible flood routing models and how to use outputs with each
- [ ] Post-routing flood depth raster parsing and post-processing (format-dependent helpers)
- [ ] Depth zone classification and GeoPackage export (QGIS-compatible)

---

## Notes

- Phase 3 outputs are inputs to external flood routing software. `dambuhala` does not perform inundation simulation itself. See [Flood Routing Models](Flood-Routing-Models) for compatible options.
- The roadmap will be updated as development progresses.

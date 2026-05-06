# Architecture

## Module Structure

```
dambuhala/
├── inputs/
│   ├── dem.py              # DEM acquisition and hydrological conditioning
│   └── reservoir.py        # Reservoir volume and geometry estimation (bathtub method)
├── breach/
│   ├── peak_discharge.py   # Empirical peak discharge models
│   ├── hydrograph.py       # Breach hydrograph generation (Beta distribution)
│   └── parameters.py       # Empirical breach geometry parameters
├── routing_inputs/
│   ├── terrain.py          # Conditioned DEM export for flood routing
│   └── boundary.py         # Boundary condition file generation (standard formats)
└── outputs/
    ├── hydrograph.py       # Hydrograph CSV export and plotting
    └── spatial.py          # Spatial output formatting and GeoPackage export
```

---

## Data Flow

```
[Global DEMs]
      │
      ▼
inputs/dem.py          ── Hydrologically conditioned DEM
      │
      ├──► inputs/reservoir.py    ── Vw, Hw (reservoir characterization)
      │              │
      │              ▼
      │        breach/peak_discharge.py   ── Peak Qp (multiple models, uncertainty range)
      │              │
      │              ▼
      │        breach/hydrograph.py       ── Time-varying breach hydrograph
      │              │
      ├──────────────┤
      │              ▼
      │    routing_inputs/terrain.py      ── Conditioned DEM (GeoTIFF)
      │    routing_inputs/boundary.py     ── Boundary conditions (model-specific formats)
      │
      ▼
outputs/hydrograph.py  ── CSV + plots
outputs/spatial.py     ── GeoPackage, GeoTIFF
```

The `routing_inputs` module stops at the boundary of `dambuhala`'s scope. Flood inundation simulation is performed externally using the user's flood routing model of choice, which consumes the conditioned DEM and boundary condition files. See [Flood Routing Models](Flood-Routing-Models) for compatible options.

---

## Dependencies

### Current
- `numpy`
- `scipy`
- `matplotlib`

### Planned (Phase 2–3)
- `rasterio` — raster I/O and processing
- `pysheds` — hydrological conditioning and flow network extraction
- `geopandas` — vector data handling
- `shapely` — geometric operations

### External (user-provided)
Flood inundation simulation requires a separate flood routing model installed and run independently by the user. `dambuhala` does not link to, depend on, or distribute any flood routing software. See [text](url) for guidance.

---

## Data Sources

All primary inputs are freely available:

| Data | Source | Resolution |
|---|---|---|
| Terrain (DEM) | MERIT DEM / ALOS World 3D | 90m / 12.5m |
| River network | MERIT Hydro | 90m |
| Reservoir extent | DEM-derived | — |
| Downstream exposure | OpenStreetMap, PSA (Philippines) | — |

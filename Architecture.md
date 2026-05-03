# Architecture

## Module Structure

```
dambuhala/
├── inputs/
│   ├── dem.py          # DEM acquisition and hydrological conditioning
│   └── reservoir.py    # Reservoir volume and geometry estimation (bathtub method)
├── breach/
│   ├── peak_discharge.py   # Empirical peak discharge models
│   ├── hydrograph.py       # Breach hydrograph generation (Beta distribution)
│   └── parameters.py       # Empirical breach geometry parameters by dam type
├── inundation/
│   ├── preprocess.py   # DEM conditioning and river network extraction
│   └── lisflood.py     # LISFLOOD-FP input generation, execution, output parsing
└── outputs/
    ├── hydrograph.py   # CSV export
    └── spatial.py      # GeoPackage / GeoTIFF export
```

---

## Data Flow

```
Dam location (lat/lon)
        │
        ▼
┌───────────────┐
│  inputs/      │  ← MERIT DEM / ALOS World 3D / MERIT Hydro
│  dem.py       │     (freely available, auto-fetched)
│  reservoir.py │
└───────┬───────┘
        │  Vw (reservoir volume)
        │  Hw (water height above breach)
        │  Conditioned downstream DEM
        ▼
┌───────────────────────────┐
│  breach/                  │
│  peak_discharge.py        │  → Qp per model (m³/s)
│  parameters.py            │  → Breach width, formation time
│  hydrograph.py            │  → Q(t) time series
└───────────┬───────────────┘
            │  Breach hydrograph Q(t)
            │  CSV export (outputs/hydrograph.py)
            ▼
┌───────────────────────────┐
│  inundation/              │
│  preprocess.py            │  ← Conditioned DEM, river network
│  lisflood.py              │  → LISFLOOD-FP run → depth rasters
└───────────┬───────────────┘
            │  Water depth per cell (GeoTIFF)
            ▼
┌───────────────────────────┐
│  outputs/                 │
│  spatial.py               │  → Depth zone polygons → GeoPackage
└───────────────────────────┘
```

---

## Dependencies

### Core (Phase 1)
| Package | Purpose |
|---|---|
| `numpy` | Array operations |
| `scipy` | Beta distribution, optimization, interpolation |
| `matplotlib` | Hydrograph plotting |

### Spatial (Phase 2–3)
| Package | Purpose |
|---|---|
| `rasterio` | Raster I/O and processing |
| `pysheds` | Hydrological DEM conditioning, flow network |
| `geopandas` | Vector data handling |
| `shapely` | Geometric operations |

### External Engine (Phase 3)
| Software | Purpose |
|---|---|
| LISFLOOD-FP v5.9 | 2D flood inundation routing |

See [LISFLOOD-FP Setup](LISFLOOD-FP-Setup) for installation details.

---

## Output Formats

| Output | Format | Compatible with |
|---|---|---|
| Breach hydrograph | CSV | Any spreadsheet or plotting tool |
| Flood depth raster | GeoTIFF | QGIS, GDAL, rasterio |
| Flood depth zones | GeoPackage (`.gpkg`) | QGIS, GDAL, geopandas |

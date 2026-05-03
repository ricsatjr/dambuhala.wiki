# Design Principles

## Overview

`dambuhala` is designed for rapid preliminary hazard assessment under data-scarce conditions — specifically, situations where engineering plans, survey data, and site-specific model parameters for a dam are unavailable or inaccessible. The tool produces technically defensible estimates from freely available global datasets.

---

## Core Principles

### 1. Data-light by design

Key hydraulic inputs — reservoir water volume (Vw), water height above breach (Hw), and downstream terrain — are all estimable from freely available global datasets:

- Digital elevation models (MERIT DEM, ALOS World 3D)
- Global river networks (MERIT Hydro)
- Satellite imagery (for visual verification)

No engineering drawings, proponent reports, or field survey data are required as primary inputs, though such data can be incorporated when available to improve estimates.

### 2. Multiple models, explicit uncertainty

Where empirical methods are used, `dambuhala` implements multiple published models simultaneously rather than relying on a single relationship. Results are reported as a range (minimum, median, maximum across models) rather than as a single deterministic value.

This approach reflects the genuine uncertainty in dam breach prediction and is more appropriate for preliminary assessment than false precision from a single model. It also allows users to understand the sensitivity of results to model choice.

### 3. Modular

Each component of the workflow — inputs, breach hydrograph, inundation, outputs — is implemented as an independent module. Modules can be used in isolation or as part of the full workflow. This allows:

- Partial workflows where only some components are needed
- Substitution of better data where available (e.g., using a known Vw instead of the DEM-derived estimate)
- Independent testing and validation of each component

### 4. Model-agnostic outputs

`dambuhala` generates inputs for flood routing — conditioned terrain, breach hydrographs, and boundary condition files — in standard formats compatible with a range of flood routing models. The choice of which model to use for inundation simulation is left to the user. See [Flood Routing Models](https://github.com/ricsatjr/dambuhala/wiki/Flood-Routing-Models) for guidance on compatible options.

### 5. Open and reproducible

All software dependencies are open source. Output formats are standard and compatible with widely used open-source GIS applications (particularly QGIS):

- Hydrographs: CSV
- Flood maps: GeoPackage (`.gpkg`), GeoTIFF

---

## Intended Use

`dambuhala` is appropriate for:

- Preliminary screening of downstream flood hazard
- Scoping studies to identify communities and infrastructure potentially at risk
- Independent technical review of dam safety assessments
- Sensitivity analysis and scenario comparison (e.g., partial vs. full breach)

It is not a substitute for detailed hydraulic modeling using site-specific survey data, and outputs should be clearly labeled as preliminary estimates in any application.

---

## Philippine Context

The tool is developed with Philippine large dams as the primary context. Relevant considerations include:

- Typhoon-driven hydrology and potential for overtopping failure
- Predominantly earthfill and rockfill dam types
- Regulatory framework of the National Water Resources Board (NWRB)
- DEM availability: ALOS World 3D (12.5m) provides good coverage of the Philippines
- Downstream exposure data: Philippine Statistics Authority (PSA) barangay-level population data, PhilAtlas, OpenStreetMap

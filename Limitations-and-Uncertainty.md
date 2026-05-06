# Limitations and Uncertainty

## Overview

All outputs from `dambuhala` are **preliminary estimates**. They are appropriate for screening and scoping purposes, but are not a substitute for detailed hydraulic modeling using site-specific survey data, calibrated models, and qualified engineering review.

---

## Sources of Uncertainty

### 1. Empirical breach models

Peak discharge estimates are derived from regression equations fitted to historical dam failure databases. These databases are limited in size and geographic coverage, and individual model predictions for a given dam can vary by an order of magnitude. `dambuhala` addresses this by reporting results from multiple models simultaneously, making the uncertainty explicit rather than hiding it behind a single estimate.

### 2. Breach parameters

Breach geometry (width, slope, formation time) is estimated from empirical relationships based on dam type and reservoir characteristics. Actual breach behavior depends on dam composition, internal defects, and failure mode — none of which are observable from global datasets.

### 3. DEM resolution and accuracy

- **MERIT DEM (90m):** Adequate for regional routing over flat floodplains; poor for narrow valleys and urban areas with significant vertical structure
- **ALOS World 3D (12.5m):** Better spatial resolution, but still subject to surface model errors (vegetation, buildings) that affect bare-earth approximation
- Vertical accuracy of both products is typically ±2–5m, which is significant relative to flood depths in distal floodplain areas

### 4. Hydrological conditioning

DEM conditioning (filling sinks, enforcing flow paths) introduces assumptions about the drainage network. Errors in the conditioned DEM propagate directly into routing model outputs.

### 5. Flood routing model limitations

The accuracy of inundation maps depends on the flood routing model selected by the user. Simplified routing models using the local inertia or diffusive wave approximation are appropriate for gradually varying floodplain flow but are less accurate in the steep near-field reach immediately downstream of a dam, where full dynamic wave equations would be more appropriate.

---

## Appropriate Use

`dambuhala` outputs are appropriate for:

- Identifying which communities and infrastructure could be affected under a dam breach scenario
- Prioritizing more detailed investigation
- Informing emergency preparedness planning (with appropriate caveats)
- Independent technical review and cross-checking of proponent-submitted analyses

`dambuhala` outputs should **not** be used as the sole basis for:

- Engineering design of downstream protective structures
- Regulatory determination of inundation zone boundaries
- Legal or insurance determinations
- Emergency response in place of official warnings

---

## Communicating Uncertainty

When reporting `dambuhala` results, outputs should be clearly labeled as preliminary estimates. Recommended practice:

- Report the full range of peak discharge estimates from all models, not just one value
- State DEM source and resolution
- State which flood routing model was used and its known limitations
- Include a disclaimer that results have not been validated against observed data for the specific site

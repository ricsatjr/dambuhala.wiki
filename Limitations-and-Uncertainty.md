# Limitations and Uncertainty

All outputs from `dambuhala` are **preliminary estimates**. This page describes the known sources of uncertainty and the appropriate scope of application for each module.

---

## Breach Hydrograph

### Empirical model uncertainty
Empirical peak discharge models are regression relationships derived from historical dam failure databases. These databases are limited in size and dominated by failures from North America and Europe. Scatter around the regression lines is large — factors of 2–5 in peak discharge are common even for well-constrained inputs.

The multi-model uncertainty envelope reported by `dambuhala` reflects this scatter. The true peak discharge has no guarantee of falling within the reported range but is more likely to do so than a single-model estimate.

### Breach parameter uncertainty
Breach width and formation time are the primary parameters controlling hydrograph shape and peak discharge. When estimated empirically (as in `dambuhala`), these carry substantial uncertainty. Site-specific factors — internal erosion resistance, zoning, foundation conditions, spillway capacity — cannot be captured by empirical relationships.

### Dam type applicability
The implemented models were derived primarily from earthfill and rockfill dam failures. Application to concrete gravity or arch dams is less well supported by the underlying databases and results should be interpreted with additional caution.

---

## DEM-Derived Inputs

### Reservoir volume estimation
The bathtub fill method for reservoir volume estimation assumes that the DEM correctly represents the terrain at the dam crest elevation. Errors in DEM absolute accuracy (typically ±5–10m for SRTM, ±3–5m for MERIT DEM) directly propagate into volume estimates. Volume errors of 20–40% are plausible for smaller reservoirs.

### River profile artifacts
DEM-derived river longitudinal profiles commonly exhibit a staircase pattern of flat stretches and abrupt drops, resulting from sink-filling preprocessing and grid cell discretization. `dambuhala` applies profile smoothing and minimum slope enforcement to mitigate this, but residual artifacts may affect inundation results particularly in low-gradient reaches.

### Cross-section resolution
At 30m DEM resolution, river channels narrower than ~60–90m are poorly resolved. This affects Manning's roughness calibration and cross-sectional flow area estimates. The ALOS World 3D 12.5m DEM partially mitigates this but does not eliminate the problem for narrow mountain channels.

---

## Flood Inundation (LISFLOOD-FP)

### Physics approximation
LISFLOOD-FP v5.9 solves the local inertia form of the shallow water equations, which omits the flow advection term. This approximation is adequate for gradually varying subcritical floodplain flow but is less accurate for:

- The near-field reach immediately downstream of the dam, where flow is supercritical and highly dynamic
- Steep confined valleys where momentum effects are significant

Results in the first several kilometres downstream of a dam should be treated with particular caution. Depths and extents in this zone are likely to be underestimated.

### Downstream boundary condition
`dambuhala` applies a normal depth (Manning's equation) downstream boundary condition. This is appropriate when the downstream boundary is sufficiently far from the area of interest but may introduce errors if the modeled reach is short.

### Computational grid resolution
Inundation results are sensitive to the DEM resolution used as the LISFLOOD-FP computational grid. Coarser grids (30–90m) smooth out terrain features that control lateral spreading. Flood extents may be overestimated in areas of complex micro-topography (levees, road embankments, irrigation channels) that are below DEM resolution.

---

## Appropriate Use

`dambuhala` results are appropriate for:

- Identifying the approximate spatial extent of potential flood hazard for preliminary screening
- Comparing relative hazard between breach scenarios (e.g., partial vs. full breach)
- Identifying communities and infrastructure that warrant more detailed investigation
- Independent review and cross-checking of order-of-magnitude plausibility of detailed model results

`dambuhala` results are **not** appropriate for:

- Flood insurance mapping or legal flood zone delineation
- Detailed emergency evacuation route planning
- Engineering design of downstream flood protection structures
- Direct comparison with gauge observations without calibration

All outputs should be clearly labeled as preliminary estimates in any application or communication.

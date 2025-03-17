# Dam breach process
## Module:breach.py

1. Function wang_etal_2018_eq4()

An empirical model (Equation 4 in the article) that computes peak discharge from the volume of reservoir water above the breach ($V_w$) and height of reservoir water above the breach ($H_w$).

**Reference:** Bo Wang, Yunliang Chen, Chao Wu, Yong Peng, Jiajun Song, Wenjun Liu, Xin Liu. Empirical and semi-analytical models for predicting peak outflows caused by embankment dam failures,Journal of Hydrology, Volume 562, 2018, Pages 692-702,https://doi.org/10.1016/j.jhydrol.2018.05.049 

# Hydrograph generation

## Module:hydrograph.py

1. Class hydrograph_BetaDist

Class for creating a hydrograph from estimates of total volume and peak discharge, and from the shape of a beta pdf.
See https://en.wikipedia.org/wiki/Beta_distribution

# Reservoir characterization
# Flood routing 
# Water budget
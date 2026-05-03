# Empirical Models — Peak Discharge

> **Notice:** This page is under review by the repository owner. Content was drafted with AI assistance. Verify equations and statistics against the primary references before use in any professional context.

`dambuhala` estimates peak breach outflow using published empirical models that require only reservoir characteristics available prior to failure. No breach geometry data (width, side slopes, formation time) is needed as input — these parameters are inherently embedded in the regression coefficients.

---

## Notation

| Symbol | Description | SI unit |
|--------|-------------|---------|
| `Qp` | Peak outflow from breach | m³/s |
| `Vw` | Volume of water above breach invert at failure | m³ |
| `Hw` | Depth of water above breach invert at failure | m |
| `g`  | Gravitational acceleration | m/s² (9.81) |

> **Unit note:** `Vw` is in **m³** throughout. Published data often quote volumes in million m³ (Mm³); multiply by 10⁶ before passing to any formula (e.g. 22.8 Mm³ → 22.8 × 10⁶ m³).

---

## Implemented Models

Models are listed in order of increasing predictive performance as evaluated by Wang et al. (2018) against a 40-case historical failure database.

---

### Kirkpatrick (1977)

```
Qp = 1.268 × (Hw + 0.3)^2.5
```

Uses depth only. Tends to under-predict at higher discharge values.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.61 | 0.175 | −0.268 | ±0.874 |

---

### Bureau of Reclamation (1982)

```
Qp = 19.1 × Hw^1.85
```

Depth-only formula from USBR guidelines. Comparable accuracy to Kirkpatrick.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.71 | 0.190 | +0.138 | ±0.846 |

---

### Evans (1986)

```
Qp = 0.72 × Vw^0.53
```

Volume-only formula. Lower accuracy than models combining Vw and Hw.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.70 | 0.186 | +0.161 | ±0.843 |

---

### MacDonald & Langridge-Monopolis (1984)

```
Qp = 1.154 × (Vw × Hw)^0.412
```

Uses the "dam factor" `Vw × Hw` as a combined energy index. Calibrated on a dataset that includes both embankment and concrete dams — may over-predict for earthfill dams.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.82 | 0.139 | +0.043 | ±0.686 |

---

### Costa (1985)

```
Qp = 0.981 × (Vw × Hw)^0.42
```

Similar dam-factor approach to MacDonald & Langridge-Monopolis. Also calibrated on mixed dam types; the same caution applies.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.83 | 0.135 | +0.036 | ±0.673 |

---

### Froehlich (1995)

```
Qp = 0.607 × Vw^0.295 × Hw^1.24
```

Derived from multiple regression on 22 embankment dam failures. Failure mode and average embankment width were tested and found not to improve the regression significantly. Uncertainty band of approximately ±⅓ order of magnitude — notably better than pre-1995 models.

Prediction limits for a future observation at confidence level (1 − α):

```
ln Qp,lower  ≤  ln Qp  ≤  ln Qp,upper
```

where σ = 0.4899 (standard error of ln Qp). See Froehlich (1995) for the full prediction interval formula using the hat matrix.

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.92 | 0.074 | −0.077 | ±0.425 |

---

### Webby (1996)

```
Qp = 0.0443 × √g × Vw^0.365 × Hw^1.405
```

Derived from the same dimensionless framework as Wang et al. (2018). The dimensionless form is:

```
Qp / √(g × Vw^(5/3)) = f(Hw / Vw^(1/3))
```

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.95 | 0.059 | −0.061 | ±0.331 |

---

### Wang et al. (2018) — Equation 4

```
Qp = 0.0370 × √(g × Vw^(5/3)) × (Vw / Hw³)^(−0.4262)
```

Derived from dimensional analysis using the same non-dimensional discharge grouping. Calibrated on 40 historical embankment dam failures (the largest dataset among the implemented models). Best-performing model using only Vw and Hw. Zero mean error (em = 0) by construction.

Equivalent expanded form:

```
Qp = 0.0370 × √g × Vw^0.407 × Hw^1.279
```

| R² | RRMSE | em | ±2Sₑ |
|----|-------|----|------|
| 0.96 | 0.056 | 0.000 | ±0.319 |

Wang et al. (2018) also present models incorporating embankment length (El) and average embankment width (Ew). These add only marginal improvement over Equation 4 (R² increases from 0.962 to 0.964 at most), confirming that Vw and Hw are the dominant predictors. Those extended models are not implemented here as the additional parameters are rarely known in preliminary assessment.

---

## Performance Summary

Statistics from validation against the Wang et al. (2018) 40-case database.  
`em` = mean log₁₀ error; ±2Sₑ = approximate 95% uncertainty band in log₁₀ cycles.

| Model | R² | RRMSE | em | ±2Sₑ |
|-------|----|-------|----|------|
| Kirkpatrick (1977) | 0.61 | 0.175 | −0.268 | ±0.874 |
| Bureau of Reclamation (1982) | 0.71 | 0.190 | +0.138 | ±0.846 |
| Evans (1986) | 0.70 | 0.186 | +0.161 | ±0.843 |
| MacDonald & L-M (1984) | 0.82 | 0.139 | +0.043 | ±0.686 |
| Costa (1985) | 0.83 | 0.135 | +0.036 | ±0.673 |
| Froehlich (1995) | 0.92 | 0.074 | −0.077 | ±0.425 |
| Webby (1996) | 0.95 | 0.059 | −0.061 | ±0.331 |
| **Wang et al. (2018)** | **0.96** | **0.056** | **0.000** | **±0.319** |

A positive `em` indicates systematic over-prediction; negative indicates under-prediction.

---

## Usage

```python
from dambuhala.breach.peak_discharge import peak_discharge, peak_discharge_range

# Apishapa Dam (historical case): Vw = 22.8 Mm³, Hw = 28.0 m
Vw = 22.8e6   # m³
Hw = 28.0     # m

# All models
results = peak_discharge(Vw=Vw, Hw=Hw)
for model, qp in results.items():
    print(f"{model:<30s}  {qp:>10,.0f} m³/s")

# Uncertainty envelope
envelope = peak_discharge_range(Vw=Vw, Hw=Hw)
print(f"Min:    {envelope['min']:>10,.0f} m³/s")
print(f"Median: {envelope['median']:>10,.0f} m³/s")
print(f"Max:    {envelope['max']:>10,.0f} m³/s")

# Single model only
from dambuhala.breach.peak_discharge import wang_2018
qp = wang_2018(Vw=Vw, Hw=Hw)
```

---

## Applicability Notes

- All models were calibrated on embankment (earthfill/rockfill) dam failures only — do not apply to concrete gravity or arch dams.
- The database covers `Vw` from 0.013 to 701 Mm³ and `Hw` from 1.7 to 77.4 m. Predictions outside this range are extrapolations.
- Models with positive `em` (BoR, Evans, MacDonald, Costa) tend to over-predict; negative `em` (Kirkpatrick, Froehlich, Webby) tend to under-predict.
- For preliminary hazard screening, running all models and reporting the range is recommended over selecting a single model.

---

## References

Froehlich, D.C. (1995). Peak outflow from breached embankment dam. *Journal of Water Resources Planning and Management*, 121(1), 90–97. https://doi.org/10.1061/(ASCE)0733-9496(1995)121:1(90)

Wang, B., Chen, Y., Wu, C., Peng, Y., Song, J., Liu, W., Liu, X. (2018). Empirical and semi-analytical models for predicting peak outflows caused by embankment dam failures. *Journal of Hydrology*, 562, 692–702. https://doi.org/10.1016/j.jhydrol.2018.05.049

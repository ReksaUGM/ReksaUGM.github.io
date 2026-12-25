# 01. Jogja Smart Service (JSS) Public Complaint Operations Analytics

**Context:** Applied Data & Statistics Internship Research Report (65 pages) — Information Systems and Statistics Division, Diskominfosan Kota Yogyakarta  
**Timeline:** June – October 2026 · **Role:** Solo Author & Analyst  
**Tech Stack:** `Python` · `Pandas` · `Lifelines` · `Statsmodels` · `PySAL` · `GeoPandas` · `Scikit-Learn (DBSCAN)` · `Matplotlib`

> **Data Governance Note:** Although citizen complaint summaries are publicly displayed on the **Jogja Smart Service (JSS)** platform, the multi-year bulk dataset export was obtained directly during an institutional internship covered by a Non-Disclosure Agreement. Accordingly, **no raw CSV exports, complaint texts, or institutional notebooks are hosted publicly**. This case study documents the analytical architecture, data quality audit discoveries, and verified aggregate results.

---

## 1. Problem Statement
Municipal digital service platforms generate thousands of citizen complaints across infrastructure, sanitation, traffic, and public administration. Without rigorous statistical auditing, naive dashboards routinely misestimate response times, mislocate spatial hotspots, and overfit seasonal volume forecasts. This study evaluated multi-year JSS public complaint records (`Jun 2018 – Jul 2026`) across four analytical pillars:

1. **Data Quality & Structural Auditing**
2. **Resolution-Time Modeling (Survival Analysis)**
3. **Geospatial Disparity & Recurrence Detection**
4. **Monthly Service-Demand Forecasting**

---

## 2. Analytical Pipeline & Key Findings

### A. Data Quality Auditing (`14,945` Raw → `14,920` Validated Records)
- Audited schema consistency, timestamp integrity, and geographic coordinates across 8 years of logs.
- Detected **5 administrative batch-closing dates** where backlogged tickets were closed simultaneously, preventing severe right-tail distortion in resolution-time estimates.
- Discovered **589 records (3.9%)** defaulting to Yogyakarta City Hall coordinates (`geocoding artifact`) and filtered them prior to spatial autocorrelation and clustering analysis.

### B. Survival Analysis of Ticket Resolution Times (`N = 7,661` Validated Records)
- **Kaplan–Meier Estimation:** Overall median resolution time of **4.51 days**, with strong heterogeneity across ticket categories and administrative workflows.
- **Log-Rank Test:** Confirmed highly significant survival curve divergence across operational groups ($\chi^2 = 3{,}790.2$, $p < 0.001$).
- **Multivariable Modeling:** Fitted a **Cox Proportional Hazards** model across **35 covariates** with **reporter-clustered robust standard errors** to handle repeated reporters, achieving a concordance index of **C-index = 0.701**, complemented by a parametric **Log-Logistic AFT** model (`AIC = 47,226.8`).

### C. Geospatial Autocorrelation, Hotspots & Infrastructure Recurrence (`N = 10,233` Geocoded Records)
| Geospatial Method | Verified Result | Operational Insight |
| :--- | :--- | :--- |
| **Global Moran's I (Complaint Density)** | `I = 0.163` (`p = 0.027`) | Statistically significant spatial clustering of complaint volume across neighborhoods |
| **Global Moran's I (Delay Index)** | `I = 0.485` (`p = 0.001`) | Strong geographic concentration of slower resolution times |
| **Local Hotspots (LISA & Getis-Ord Gi*)** | BH-FDR corrected | Controlled false discoveries across sub-district spatial units |
| **Micro-Scale Infrastructure Clustering** | KDE (`bw = 50m`) + **DBSCAN (`204` clusters)** | Isolated localized recurring street-lighting (PJU) fault corridors |
| **Distinct-Reporter Recurrence Test** | **6.7%** observed vs. **4.4%** chance (`p = 0.002`, 500 permutations) | Proved spatial repeat complaints come from independent citizens, not duplicate spam from a single user |

### D. Rolling-Origin Cross-Validation Forecasting (`54` Monthly Periods)
Evaluated four forecasting families across **13 rolling-origin folds** (`h = 12` months ahead) to test real-world out-of-sample reliability:

| Model Family | Out-of-Sample MAE | Out-of-Sample MAPE | 95% CI Empirical Coverage |
| :--- | :---: | :---: | :---: |
| **Historical Mean Baseline** | **29.4** | **15.2%** | — |
| **ETS (Exponential Smoothing)** | 33.8 | 16.8% | **94.9%** *(well-calibrated uncertainty)* |
| **SARIMA & Negative Binomial** | Benchmarked | Higher variance on structural breaks | Evaluated across all 13 folds |

---

## 3. Impact & Takeaways
- Demonstrated why **pre-modeling data audits** (bulk-closing detection + default-coordinate filtering) are often more impactful than model complexity alone.
- Combined classical biostatistics/survival rigor (cluster-robust Cox PH) with spatial econometrics (BH-FDR Gi*, spatial permutation tests) and honest rolling-origin forecasting.

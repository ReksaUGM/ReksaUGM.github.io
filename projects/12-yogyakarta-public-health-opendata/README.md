# 12. Yogyakarta Municipal Public Health Open-Data Analytics & Spatial Infographics

**Context:** Data & Statistics Internship Deliverable — Information Systems and Statistics Division, Diskominfosan Kota Yogyakarta  
**Timeline:** June – July 2026 · **Role:** Data & Statistics Intern  
**Data Source:** 100% Public Open Data (`dataset.jogjakota.go.id` — Portal Data Kota Yogyakarta)  
**Tech Stack:** `Python` · `GeoPandas` · `Shapefile / GeoJSON` · `Scikit-Learn (K-Means)` · `Matplotlib` · `SVG Data Visualization`

---

## 1. Project Overview
Built an end-to-end public health analytics and spatial visualization suite strictly from **Yogyakarta City's public Open Data portal**, designed for citizen-facing publication on Portal Data Kota Yogyakarta. The analysis bridges healthcare infrastructure equity with epidemiological disease burden across all **14 Kemantren (sub-districts)**.

---

## 2. Analytical Workflow
1. **Healthcare Infrastructure Equity:** Computed healthcare facility ratios per **10,000 residents** across 14 districts and flagged structural capacity anomalies using **Z-score** and **IQR** outlier detection.
2. **Spatial Mapping (`GeoJSON` / `Shapefile`):** Rendered sub-district choropleth maps quantifying Dengue Hemorrhagic Fever (DBD) burden and healthcare access disparities.
3. **Epidemiological Profiling:** Analyzed the **Top-10 clinical diagnoses** and communicable vs. non-communicable disease shares across municipal health facilities.
4. **Unsupervised Disease Risk Zoning:** Applied **K-Means clustering** (validated via Elbow & Silhouette criteria) to classify Yogyakarta's 14 districts into actionable public-health intervention zones.

---

## 3. Public Open-Data Visualizations

| Healthcare Facility Ratio per 10K Residents | Top-10 Disease Burden |
| :---: | :---: |
| ![Facility Ratio](./figures/vis1_rasio_fasilitas_kota.png) | ![Top 10 Diseases](./figures/02_bar_top10_diagnosa.svg) |

| DBD Choropleth Map per Kemantren | K-Means Disease Risk Zoning Map |
| :---: | :---: |
| ![DBD Map](./figures/03_peta_dbd_per_kemantren.svg) | ![K-Means Risk Map](./figures/07_peta_zonasi_kmeans.svg) |

---

## 4. Files in This Folder
- [`figures/`](./figures/) — Publication-ready SVG & PNG spatial maps and public health charts generated directly from `dataset.jogjakota.go.id` open data.

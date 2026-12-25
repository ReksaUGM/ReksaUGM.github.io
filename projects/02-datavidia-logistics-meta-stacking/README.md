# 02. Multi-Table Relational Logistics Anomaly Classification & Meta-Stacking

**Context:** Datavidia 11.0 (Arkavidia 11.0 — Institut Teknologi Bandung) · Task 1  
**Timeline:** November 2026 · **Role:** Team Member (`Pemburu Suki Liar`)  
**Tech Stack:** `Python` · `Polars` · `PyTorch` · `CatBoost` · `XGBoost` · `LightGBM` · `Scikit-Learn`

---

## 1. Problem Overview
Logistics networks generate multi-table operational event streams spanning orders, hub scans, transit legs, courier assignments, and delivery statuses. The objective of Task 1 was **7-class shipment anomaly classification** evaluated on **Macro F1**, requiring strong minority-class sensitivity across noisy, high-cardinality relational records.

---

## 2. Engineering & Modeling Architecture

### A. High-Throughput Relational ETL with Polars
- Processed and joined **9 distinct relational logistics tables** using **Polars** for memory-efficient lazy/vectorized aggregation.
- Engineered domain-specific **parcel trajectory features** (hop counts, dwell-time distributions, transit velocity deltas, hub sequence patterns) and **Return-to-Origin (RTO)** behavioral indicators.

### B. Leak-Free Inner-OOF Target Encoding
- High-cardinality categorical identifiers (routes, hubs, regional pairs) are prone to severe overfitting under naive target encoding.
- Implemented **nested inner out-of-fold (OOF) multi-granularity target encoding** inside cross-validation splits to capture multi-class conditional probabilities with zero target leakage.

### C. Heterogeneous Two-Stage Regime-Aware Meta-Stacking
Combined four structurally diverse Level-1 learners across stratified folds:
1. **CatBoost** (depth 8, ordered boosting on categorical + numerical interactions)
2. **XGBoost** (depth 8, histogram-based gradient boosting)
3. **LightGBM** (leaf-wise gradient boosting)
4. **PyTorch Tabular ResNet with Entity Embeddings** (neural representation learning for continuous + categorical features)

Level-1 probability distributions were fused via a **second-stage regime-aware meta-stacker**, followed by **leak-free OOF class threshold / multiplier calibration** directly optimizing Macro F1.

---

## 3. Verified Experimental Progression

| Iteration | Key Enhancement | Validation (OOF Macro F1) | Public LB Macro F1 |
| :--- | :--- | :---: | :---: |
| **v5** | Multi-table Polars ETL + GBDT ensemble | `0.58739` | `0.58287` |
| **v6** | Inner-OOF multi-granularity target encoding + meta-stacking + threshold calibration | **`0.59094`** | Improved CV |
| **v7** | Extended regime-aware meta-stacking & Tabular ResNet integration | Refined final pipeline | Final submission |

---

## 4. Files in This Folder
- [`Pemburu_Suki_Liar_Task1_Notebook_v7.ipynb`](./Pemburu_Suki_Liar_Task1_Notebook_v7.ipynb) — Complete Polars ETL, feature engineering, multi-model stacking, and OOF calibration notebook. *(Competition datasets are excluded per competition rules.)*

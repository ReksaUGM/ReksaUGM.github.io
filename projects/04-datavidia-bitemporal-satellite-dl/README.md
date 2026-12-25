# 04. Multimodal Bitemporal Satellite Disaster Classification from Scratch

**Context:** Datavidia 11.0 (Arkavidia 11.0 — Institut Teknologi Bandung) · Task 2  
**Timeline:** November 2026 · **Role:** Team Member (`Pemburu Suki Liar`)  
**Tech Stack:** `Python` · `PyTorch` · `OpenCV` · `SciPy` · `CatBoost` · `LightGBM` · `Scikit-Learn`

---

## 1. Problem & Constraint Overview
Task 2 required classifying **3,180 high-resolution (`1024×1024`) pre- and post-disaster bitemporal satellite image pairs** across **6 disaster classes** under a strict competition constraint: **zero pretrained weights permitted** (100% trained from scratch).

---

## 2. End-to-End Hybrid Architecture

### Stage 1 — Geometric & Radiometric Alignment
- Aligned bitemporal pre/post image pairs using **ORB keypoint detection + RANSAC homography** to eliminate satellite capture shift.
- Applied **CIE-LAB color calibration** to minimize illumination and atmospheric variance unrelated to structural damage.

### Stage 2 — Physics-Informed Tabular Change Features (`40` Features)
- Engineered **40 physical change descriptors** quantifying radiometric shifts, edge-disruption gradients, spatial Gini concentration of change maps, and radial-decay intensity profiles.

### Stage 3 — Self-Supervised Visual Representation Learning
- Trained a custom **Siamese SimSiam** network paired with a **Spatial Change Decoder** from scratch in PyTorch.
- Compressed learned change representations via **TruncatedSVD (64 dimensions)** and discovered unsupervised structural pseudo-anchors using **Gaussian Mixture Models (GMM)** aligned with the **Hungarian algorithm (`scipy.optimize.linear_sum_assignment`)**.

### Stage 4 — Multimodal Ensemble & Calibration
- **Vision Stream:** Trained an end-to-end **6-Channel Bitemporal ResNet** (`[pre_RGB, post_RGB]`) from scratch with **4× Test-Time Augmentation (TTA)**.
- **Tabular Stream:** Trained a **15-model 5-Fold ensemble** (`CatBoost`, `LightGBM`, `ExtraTrees`) combining physical features + SVD SimSiam embeddings + pseudo-anchor posteriors.
- **Fusion:** Blended vision and tabular probabilities (**45% / 55%**) with prior probability calibration for final multi-class inference.

---

## 3. Files in This Folder
- [`PemburuSukiLiar_Task2_Notebook.ipynb`](./PemburuSukiLiar_Task2_Notebook.ipynb) — Complete from-scratch PyTorch SimSiam, 6-channel Bitemporal ResNet, OpenCV alignment, and multimodal ensemble pipeline.

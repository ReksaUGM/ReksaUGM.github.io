# 03. Large-Scale Solid Waste Image Classification via SigLIP2 Embeddings & Stacking

**Context:** Satria Data — Big Data Challenge (BDC) 2026 (Kemendiktisaintek National Competition)  
**Timeline:** July 2026 · **Role:** Team Member (UGM Team)  
**Tech Stack:** `Python` · `PyTorch` · `Hugging Face / SigLIP2` · `LightGBM` · `XGBoost` · `Scikit-Learn` · `Tesla T4 GPU`

---

## 1. Problem Overview
Automated municipal waste sorting requires high-precision computer vision models capable of distinguishing heterogeneous waste objects under diverse lighting and backgrounds. The BDC 2026 dataset comprised **26,527 labeled training images** and **1,458 test images** across 3 classes:
- **Organic:** 12,567 images
- **Recyclable:** 9,999 images
- **Electronic:** 3,961 images

---

## 2. Modeling Pipeline
1. **Vision Backbone Feature Extraction:** Used Google's **SigLIP2 SO400M** vision encoder (`428M` parameters) in batched GPU inference (`Tesla T4`, batch size 128) to extract **1,152-dimensional semantic embeddings** for every image.
2. **Embedding Normalization:** Applied L2 normalization followed by fold-fit `StandardScaler` normalization to stabilize both linear/neural and tree-based downstream learners.
3. **5-Fold Stratified Cross-Validation Ensemble:**
   - Trained three diverse base learners on identical 5-fold stratified splits: **LightGBM**, **XGBoost**, and an **MLP Neural Network**.
   - Stacked out-of-fold class probabilities using a **Logistic Regression meta-learner** to maximize generalization and balance minority-class (`Electronic`) recall.

---

## 3. Verified 5-Fold Out-of-Fold Results

| Model | 5-Fold OOF Macro F1 | Std Dev |
| :--- | :---: | :---: |
| **LightGBM** | `0.9871` | `± 0.0011` |
| **XGBoost** | `0.9875` | `± 0.0010` |
| **MLP Neural Network** | `0.9911` | `± 0.0006` |
| **Logistic Regression Meta-Stacker (Final)** | **`0.9913`** | **Best OOF** |

### Per-Class OOF F1 Breakdown (Meta-Stacker)
- **Electronic:** `1.00`
- **Recyclable:** `0.99`
- **Organic:** `0.99`

![Confusion Matrix](./confusion_matrix.png)

---

## 4. Files in This Folder
- [`notebook_siglip2_stacking.ipynb`](./notebook_siglip2_stacking.ipynb) — End-to-end SigLIP2 embedding extraction, 5-fold CV training, and stacking evaluation notebook.
- [`confusion_matrix.png`](./confusion_matrix.png) — Out-of-fold 3-class confusion matrix.

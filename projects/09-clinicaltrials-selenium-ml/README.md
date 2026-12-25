# 09. ClinicalTrials.gov Selenium Web Scraping & Trial Termination Prediction

**Context:** Statistical Computing II — End-to-End Data Acquisition & Machine Learning Project (Group 12, Universitas Gadjah Mada)  
**Timeline:** April 2026 · **Role:** Team Member (Engineered Headless Selenium Scraper & ML Pipeline)  
**Tech Stack:** `Python` · `Selenium (Headless Chrome)` · `Pandas` · `Scikit-Learn` · `Imbalanced-Learn (SMOTE)` · `XGBoost` · `CatBoost`

---

## 1. Problem Overview
Early clinical trial termination wastes billions in pharmaceutical R&D and delays patient treatments. Under a strict **no-API constraint**, this project required:
1. Building a production-grade automated scraper for the JavaScript/Angular-rendered **ClinicalTrials.gov** web registry.
2. Designing a leakage-free imbalanced classification pipeline to predict whether a clinical study will end as **Completed** vs. **Terminated**.

---

## 2. Stage 1 — Headless Selenium Angular Scraper (Zero API)
Because ClinicalTrials.gov renders structured clinical metadata inside dynamic **Angular custom DOM components** (invisible to static `requests`/`BeautifulSoup` scrapers), I engineered a resilient headless Chrome **Selenium** pipeline:
- Parsed Angular custom selectors (`span.study-overview-item-text`, `<ctg-enum-value>`, `<ctg-boolean-value>`, `<ctg-conditions>`, `<ctg-outcomes>`, location divs) across paginated search results.
- Achieved **`8,506 / 8,506` (100%) successful study extractions** across **19 structured columns** in my assigned date window (`8,823` after local deduplication), then integrated multi-member scraped partitions into a unified **`34,790`-trial dataset**:
  - **Completed (Class 1):** `29,018` trials (`83.4%`)
  - **Terminated (Class 0):** `5,772` trials (`16.6%`, ~5:1 imbalance)

---

## 3. Stage 2 — Feature Engineering & Leak-Free Imbalanced ML
- **6 Domain-Engineered Features:** `duration_months`, `start_year` (capturing COVID-era disruptions), `log_enrollment` (handling heavy skew while dropping redundant raw enrollment), `secondary_outcome_ratio` (protocol complexity proxy), `is_multinational`, and `phase_ordinal`.
- **Leak-Free Pipeline Refactor:** Stratified 80/20 split (`27,832` train / `6,958` test) → train-only median imputation → **train-only SMOTE** → train-only scaling. Swapped $O(n^3)$ SVM (which stalled on 34K rows) for **CatBoost** in the revised architecture.
- **Evaluation Metric:** **Macro F1-Score** (chosen over Accuracy so minority `Terminated` class performance carries equal weight).

### Verified 5-Fold Stratified CV & Hold-Out Test Benchmark (`N = 34,790`)

| Model | 5-Fold CV Macro F1 | Hold-Out Test Macro F1 |
| :--- | :---: | :---: |
| **Gradient Boosting** *(Best Executed)* | **`0.6844 ± 0.0078`** | **`0.6856`** |
| **XGBoost** | `0.6768 ± 0.0042` | `0.6829` |
| **Random Forest** | `0.6759 ± 0.0033` | `0.6804` |
| **K-Nearest Neighbors (k=5)** | `0.6544 ± 0.0100` | `0.6650` |
| **Logistic Regression (Balanced)** | `0.6362 ± 0.0018` | `0.6401` |
| **Decision Tree (Balanced)** | `0.6264 ± 0.0060` | `0.6247` |

---

## 4. Files in This Folder
- [`01_selenium_clinicaltrials_scraper.ipynb`](./01_selenium_clinicaltrials_scraper.ipynb) — Headless Selenium Angular DOM scraper *(cleaned output logs for lightweight GitHub rendering)*.
- [`02_trial_termination_ml_pipeline.ipynb`](./02_trial_termination_ml_pipeline.ipynb) — Executed ML benchmark + leak-free SMOTE/CatBoost pipeline architecture.

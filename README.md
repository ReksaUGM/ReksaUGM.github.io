# Reksa Surya Leksana — Data Science, Analytics & Quantitative Statistics Portfolio

[![Portfolio Website](https://img.shields.io/badge/Portfolio-reksaugm.github.io-0f172a?style=for-the-badge&logo=githubpages&logoColor=white)](https://reksaugm.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-reksa--surya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/reksa-surya/)
[![Email](https://img.shields.io/badge/Email-reksasuryal%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:reksasuryal@gmail.com)

> **Statistics Undergraduate @ Universitas Gadjah Mada (GPA 3.51 / 4.00)** · Data & Statistics Intern at Diskominfosan Kota Yogyakarta · Laboratory Assistant (Statistical Computing IUP, Data Exploration & Visualization, Statistical Methods).  
> Actively seeking **Data Analytics, Data Science, Quantitative Research, or Data Engineering Internships (Feb – Jun 2027)**.

**Explore the interactive visual showcase:** **[https://reksaugm.github.io](https://reksaugm.github.io)**

---

## Featured Projects (12 Curated Case Studies)

### Analytics & Geospatial Operations
| Project | Highlights & Verified Metrics | Stack | Folder |
| :--- | :--- | :--- | :---: |
| **01. Jogja Smart Service (JSS) Public Complaint Operations Analytics** *(Internship Study)* | Audited **~14.9K** municipal complaint logs; Cox PH (**C-index 0.701**), Moran's I (**0.485**, p=0.001), DBSCAN (**204** PJU clusters), 13-fold rolling-origin forecasting (**ETS 94.9% CI coverage**). *(Raw export omitted for data governance.)* | Python, Lifelines, PySAL, Statsmodels | [View](./projects/01-jss-municipal-complaint-analytics/) |
| **11. `sea-flow`: ASEAN Flood-Resilient Food Logistics** *(National Finalist — 4th Place, Full English)* | **4th Place National Finalist** (RASIO 10.0 UNPAD, Full-English competition & live presentation). Multi-source integration (World Bank, OWID, FAOSTAT, ADB, AHA Centre) + **K-Means** risk clustering across 8 ASEAN nations. | Python, K-Means, Data Storytelling | [View](./projects/11-rasio-seaflow-asean-logistics/) |
| **12. Yogyakarta Public Health Open-Data Analytics** *(Internship Open Data)* | 100% public open data (`dataset.jogjakota.go.id`): facility ratios across 14 districts, Z-score/IQR outlier auditing, GeoJSON choropleth mapping, and **K-Means** disease risk zoning. | Python, GeoPandas, Matplotlib, K-Means | [View](./projects/12-yogyakarta-public-health-opendata/) |

### Machine Learning & Deep Learning
| Project | Highlights & Verified Metrics | Stack | Folder |
| :--- | :--- | :--- | :---: |
| **02. Multi-Table Relational Logistics Meta-Stacking** *(Datavidia 11.0 ITB — Task 1)* | **9 relational tables** processed with **Polars**; leak-free inner-OOF target encoding; 2-stage stacking of **CatBoost + XGBoost + LightGBM + PyTorch Tabular ResNet** → **0.5909 OOF Macro F1**. | Polars, PyTorch, CatBoost, XGBoost, LightGBM | [View](./projects/02-datavidia-logistics-meta-stacking/) |
| **03. Solid Waste Image Classification via SigLIP2 & Stacking** *(Satria Data BDC 2026)* | **26,527** train images; **Google SigLIP2 SO400M** embeddings (1,152-dim, Tesla T4) + 5-Fold Stratified Stacking (LightGBM, XGBoost, MLP + LR meta) → **0.9913 OOF Macro F1**. | PyTorch, SigLIP2, XGBoost, LightGBM | [View](./projects/03-bdc-siglip2-waste-classification/) |
| **04. Bitemporal Satellite Disaster Classification from Scratch** *(Datavidia 11.0 ITB — Task 2)* | **3,180** `1024×1024` pre/post satellite pairs under **zero-pretrained-weights** rule: ORB+RANSAC alignment, Siamese **SimSiam**, GMM+Hungarian anchors, 6-ch Bitemporal ResNet + 15-model GBDT blend. | PyTorch, OpenCV, CatBoost, LightGBM | [View](./projects/04-datavidia-bitemporal-satellite-dl/) |
| **05. Multi-Horizon Highway Traffic Volume Forecasting** *(Deep Sequence Modeling)* | **48,204** hourly records (UCI Metro Traffic); outage-gap segmentation + cyclical encodings; 32-unit **LSTM** achieved **R² = 0.9859**, **MAE 163.37** (**−23.05% RMSE vs. Ridge**, **−60.51% MAE at 06:00 rush hour**). | Python, TensorFlow/Keras, Scikit-Learn | [View](./projects/05-highway-traffic-lstm-forecasting/) |

### Quantitative Finance & Econometrics
| Project | Highlights & Verified Metrics | Stack | Folder |
| :--- | :--- | :--- | :---: |
| **06. Hybrid Regime-Switching Crypto Return Forecasting** *(Undergraduate Thesis Study)* | **3,265** daily BTC & ETH log-returns (2018–2026); strictly causal expanding-window backtest (**1,439** OOS days); Hamilton filter + Random Forest (`M5`) beat Global RF on RMSE & directional accuracy (**DM-HLN** & **PT** tests). | Python, Statsmodels, Scikit-Learn | [View](./projects/06-crypto-regime-switching-forecast/) |
| **07. IDX30 Equity Portfolio Optimization: MVO vs. HRP vs. MVP** *(Solo Quantitative Study)* | **10 IDX30/LQ45** equities + time-weighted **BI-Rate (5.74%)** across 888 trading days. OOS bearish stress test (IHSG **−29.79%**): **MVO (−2.67%)** led return; **HRP** minimized turnover (**18.3%** vs 87.3%), volatility & 95% VaR (**2.26%**). | Python, SciPy, yfinance, Pandas | [View](./projects/07-idx30-portfolio-mvo-vs-hrp/) |
| **08. RMT-Denoised Cluster-Constrained Portfolio Optimization** *(Co-Authored Research Manuscript)* | **55 U.S. equities** + GLD/SPY; **Marchenko–Pastur RMT denoising** + 35% cluster cap inside **GWO/WOA/HHO/MRFO** swarm optimizers; cut cross-run Sharpe SD by **55–60%** (Brown–Forsythe **p < 0.001**). *(Summary only; unpublished manuscript.)* | Python, NumPy, Metaheuristics | [View](./projects/08-rmt-cluster-swarm-portfolio-us/) |

### Data Engineering & NLP
| Project | Highlights & Verified Metrics | Stack | Folder |
| :--- | :--- | :--- | :---: |
| **09. ClinicalTrials.gov Selenium Scraping & Trial Termination ML** *(Data Acquisition + ML)* | Headless **Selenium** scraper parsing Angular custom DOM tags (**no API**): **8,506/8,506** studies extracted → merged **34,790** trials; leak-free SMOTE pipeline; **Gradient Boosting 0.6856** & **XGBoost 0.6829** Test Macro F1. | Selenium, Python, Pandas, SMOTE, XGBoost | [View](./projects/09-clinicaltrials-selenium-ml/) |
| **10. Indonesian Financial News Sentiment Analysis (NLP)** *(Solo NLP Pipeline)* | **7,808** CNBC Indonesia headlines (Q1 2024–Q1 2025); finance slang dictionary + Sastrawi stemming + TF-IDF bigrams (`7,935` features); 7 models + Kruskal–Wallis test → **Voting Ensemble 73% Acc / 0.72 Macro F1**. | Python, Sastrawi, Scikit-Learn, NLP | [View](./projects/10-cnbc-financial-sentiment-nlp/) |

---

## Additional Academic & Statistical Works

- **From-Scratch 3-Architecture CNN Ensemble (Natural Scene Classification):** Weighted ensemble of `SceneDenseNet + InceptionSceneCNN + ResNetLite` with 5× TTA in TensorFlow/Keras on 8,013 training images → **97% Test Accuracy & 0.97 Macro F1**.
- **Dengue Clinical Hematology & Serological Test Accuracy (Dhaka Cohort, N = 1,000):** Dual R/Python (`rpy2`) biostatistics analysis using Multiple Logistic Regression (**AUC 0.998**), Modified Poisson Regression (aPR 0.92–1.87), NS1/IgM diagnostic sensitivity/specificity, and exact McNemar test (`p = 4.83e-9`).
- **Bayesian Logistic Regression Replication (Gelman et al., 2008):** Solo replication demonstrating weakly informative Cauchy priors under complete separation, prior sensitivity grids, and Posterior Predictive Checks.

---

## Technical Stack

- **Languages & Data:** Python (`Pandas`, `Polars`, `NumPy`, `SciPy`, `GeoPandas`, `Statsmodels`), R (`Tidyverse`, `ggplot2`), SQL, LaTeX
- **Machine Learning & Deep Learning:** `PyTorch`, `TensorFlow / Keras`, `Scikit-Learn`, `CatBoost`, `XGBoost`, `LightGBM`, `OpenCV`, `Lifelines`, `PySAL`
- **Data Acquisition & BI:** `Selenium`, `yfinance`, `Tableau`, `Power BI`, `Microsoft Excel`, `Git`

---

*Note on Data Governance & Publication Ethics: Raw institutional exports from internship work and unpublished journal manuscripts/code are intentionally omitted from public distribution. All quantitative results reported above are directly verified from executed experimental outputs.*

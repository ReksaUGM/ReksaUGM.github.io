# 05. Multi-Horizon Highway Traffic Volume Forecasting (SimpleRNN, GRU & LSTM)

**Context:** Introduction to Deep Learning — Final Team Project (Group 6, Universitas Gadjah Mada)  
**Timeline:** October – December 2026 · **Role:** Team Member  
**Tech Stack:** `Python` · `TensorFlow / Keras` · `Scikit-Learn` · `Pandas` · `NumPy` · `Matplotlib`

---

## 1. Problem Overview
Accurate short-term and 24-hour highway traffic forecasting enables proactive congestion management. Using the public **UCI Metro Interstate Traffic Volume** dataset (**48,204 hourly observations** spanning 6 years), we constructed a leakage-free benchmarking study comparing classical linear/naive baselines against recurrent deep sequence architectures (`SimpleRNN`, `GRU`, `LSTM`).

---

## 2. Anti-Leakage Engineering & Methodology
- **Strict Chronological Split:** `70%` Train / `15%` Validation / `15%` Test with zero random shuffling and strictly train-fitted scalers.
- **Sensor Outage Gap Segmentation:** Audited timestamp continuity and isolated sensor outages exceeding 3 hours (**7,386 missing hours** segmented into continuous blocks *before* sliding-window generation), preventing synthetic cross-gap sequences.
- **Cyclical Temporal Encoding:** Encoded hour-of-day, day-of-week, and month using `sin`/`cos` projections alongside weather and holiday indicators.
- **Comprehensive Benchmarking:** Evaluated **3 baselines** (Naive persistence, 24h Seasonal Naive, Ridge Regression) against **8 recurrent configurations** spanning SimpleRNN, GRU, and LSTM with varying hidden units and lookback windows.

---

## 3. Verified Test-Set Performance

| Model | Horizon | Test MAE | Test RMSE | R² | sMAPE | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **LSTM (32 units, T=6h, Adam)** *(Winner)* | 1-step (h=1h) | **163.37** | **235.22** | **0.9859** | **7.44%** | Trained in **30.06s CPU** |
| **LSTM vs. Ridge Regression** | 1-step (h=1h) | — | **−23.05% RMSE** | — | — | **−60.51% MAE** at 06:00 rush hour |
| **LSTM Multi-Step** | 24-step (h=24h) | **−38.73% vs. Ridge** | — | **0.9474** | — | Strong diurnal stability |

---

## 4. Visual Evaluation
![LSTM vs Ridge 14-Day Forecast Zoom](./figures/lstm_vs_ridge_14d.png)
![Residual Distribution and Hourly MAE Profile](./figures/lstm_residuals_hourly_mae.png)

---

## 5. Key Takeaways
- Explicit **outage-gap segmentation** before windowing eliminates silent data corruption common in naive time-series pipelines.
- A compact **32-unit LSTM (6h lookback)** outperformed heavier recurrent variants in both accuracy and CPU efficiency, delivering the sharpest gains during rapid rush-hour inflection points (`06:00`).

---

## 6. Files in This Folder
- [`Peramalan_Traffic_Volume_RNN_GRU_LSTM.ipynb`](./Peramalan_Traffic_Volume_RNN_GRU_LSTM.ipynb) — Complete preprocessing, gap segmentation, baseline comparison, and RNN/GRU/LSTM training notebook.
- [`figures/`](./figures/) — 14-day zoom forecast comparison and hourly MAE/residual diagnostic plots.

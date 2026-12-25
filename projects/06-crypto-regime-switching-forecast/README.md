# 06. Hybrid Regime-Switching Cryptocurrency Return Forecasting (Markov-Switching + Random Forest)

**Context:** Undergraduate Thesis Proposal & Empirical Study (TA1 — Department of Mathematics, Universitas Gadjah Mada)  
**Timeline:** September – December 2026 · **Role:** Solo Researcher  
**Tech Stack:** `Python` · `Statsmodels (MarkovRegression)` · `Scikit-Learn` · `NumPy` · `Pandas` · `Matplotlib`

---

## 1. Research Motivation
Cryptocurrency markets exhibit abrupt transitions between calm and turbulent volatility regimes. While machine learning models capture non-linear return interactions, ignoring latent market regimes can degrade out-of-sample generalization. Conversely, naively splitting training samples by regime can inflate estimation variance. This study tests **how** causal Markov-Switching regime states should be integrated into Random Forest return forecasting.

---

## 2. Experimental Design (Zero Look-Ahead Bias)
- **Dataset:** **3,265 daily log-returns** for **Bitcoin (BTC)** and **Ethereum (ETH)** spanning January 2018 – December 2026.
- **Strictly Causal Rolling-Origin Backtest:** Expanding-window evaluation over **`T = 1,439` out-of-sample trading days (2023–2026)**. At every step, 2-state Markov-Switching variance regimes are estimated using only historical observations via the **real-time filtered Hamilton probability** (never smoothed full-sample probabilities).
- **8 Competing Models:**
  1. `M1` Random Walk (RW)
  2. `M2` ARMA
  3. `M3` GARCH(1,1)
  4. `M4` Global Random Forest
  5. `M5` **Random Forest + Causal Regime Probability**
  6. `M6` Hard Regime-Split Random Forest
  7. `M7` Soft Regime-Weighted Random Forest
  8. `M8` **20-Replication Markov Placebo Control** (verifying whether gains arise from true regime signal vs. extra noise features)
- **Statistical Significance Testing:** Evaluated forecast accuracy differences via **Diebold–Mariano (Harvey–Leybourne–Newbold correction with Newey–West HAC variance)** and directional timing via **Pesaran–Timmermann** tests.

---

## 3. Verified Empirical Findings
- **Clear Volatility Regimes:** The 2-state Hamilton filter captured persistent regime shifts with high-to-low volatility ratios of **$\sigma_2 / \sigma_1 = 3.20\times$ (BTC)** and **$2.68\times$ (ETH)**.
- **Feature Integration (`M5`) Beats Hard Sample-Splitting (`M6`):**
  - Feeding causal regime probabilities directly as a predictor (`M5`) outperformed Global Random Forest (`M4`) on both RMSE and directional accuracy (**50.52% vs. 49.20% on BTC**; **52.19% vs. 50.80% on ETH**).
  - Hard-splitting training data by regime (`M6`) degraded out-of-sample RMSE due to reduced effective sample size per regime (bias–variance trade-off).

![BTC and ETH Price and Log-Returns](./figures/fig4_1_harga_return.png)
![Causal Hamilton Regime Probabilities](./figures/fig4_2_prob_rezim.png)
![Out-of-Sample Relative RMSE Comparison](./figures/fig4_3_perbandingan_rrmse.png)

---

## 4. Files in This Folder
- [`Analisis_TA1_Markov_RF_Kripto.ipynb`](./Analisis_TA1_Markov_RF_Kripto.ipynb) — Empirical regime-switching & Random Forest causal backtesting code.
- [`figures/`](./figures/) — Generated return series, causal regime probabilities, and relative RMSE comparison charts.

# 07. IDX30 Equity Portfolio Optimization & Stress Testing: MVO vs. HRP vs. MVP

**Context:** Quantitative Investment & Risk Management Empirical Study (Universitas Gadjah Mada)  
**Timeline:** October 2026 · **Role:** Solo Author & Quantitative Analyst  
**Tech Stack:** `Python` · `SciPy (SLSQP & Hierarchical Clustering)` · `yfinance` · `Pandas` · `NumPy` · `Matplotlib`

---

## 1. Objective & Market Universe
Classical Markowitz Mean-Variance Optimization (MVO) often yields concentrated corner solutions sensitive to expected-return estimation error, whereas **Hierarchical Risk Parity (HRP)** allocates risk using correlation-tree clustering without matrix inversion. This study empirically compares **Max Sharpe (MVO)**, **HRP**, and **Minimum Variance (MVP)** against **IHSG (`^JKSE`)** and **Equal-Weight (1/N)** on **10 liquid Indonesian blue-chip stocks (IDX30/LQ45)**:
`BBCA`, `BBRI`, `BMRI`, `BBNI`, `TLKM`, `ASII`, `UNVR`, `ICBP`, `ADRO`, and `ANTM`.

---

## 2. Methodology & Data Rigor
- **Market Data:** `888` adjusted daily trading sessions (Jan 2023 – Sep 2026) downloaded via `yfinance` (`auto_adjust=True`), passed through an automated **6-rule data quality validator** (NaN checks, non-positive prices, >40% daily outlier guard, >10-day stale-price guard, boundary alignment).
- **Risk-Free Rate Calibration:** Constructed a **time-weighted average Bank Indonesia BI-Rate** (`rf = 5.74%` p.a.) directly from official RDG Bank Indonesia announcements across the 1,096 calendar days of the in-sample period.
- **Constraints & Split:**
  - **In-Sample Optimization:** `711` trading days (`2023–2025`), long-only, full investment, **`30%` maximum single-stock weight cap**.
  - **Out-of-Sample Buy-and-Hold Stress Test:** `176` trading days (`Jan – Sep 2026`), a severe bearish regime where **IHSG fell −29.79%**.
  - **Weight Stability Audit:** Re-optimized independently on the 1st and 2nd halves of the in-sample period (`355` vs. `356` days) to quantify **portfolio turnover**.

---

## 3. Verified Out-of-Sample Stress Test Results (Jan – Sep 2026)

| Metric (Buy-and-Hold OOS) | Max Sharpe (MVO) | HRP | Min Variance (MVP) | Equal-Weight (1/N) | IHSG (`^JKSE`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Cumulative Return** | **−2.67%** | −14.32% | −16.69% | −11.19% | −29.79% |
| **Excess Return vs. IHSG** | **+27.11 pp** | +15.47 pp | +13.10 pp | +18.60 pp | — |
| **Annualized Volatility** | 32.24% | **25.67%** | 26.41% | 25.44% | 27.89% |
| **1-Day Historical 95% VaR** | 3.60% | **2.26%** | 2.55% | 2.28% | 3.40% |
| **Maximum Drawdown** | −31.17% | **−31.11%** | −32.37% | −28.98% | −41.52% |
| **Sharpe Ratio** *(rf = 5.74%)* | **−0.139** | −0.957 | −1.075 | −0.767 | −1.880 |
| **Effective Stocks ($N_{\text{eff}}$)** | 4.1 | **8.0** | 5.4 | 10.0 | — |
| **Half-Sample Weight Turnover** | 87.3% | **18.3%** | 29.3% | 0.0% | — |

### Key Quantitative Insight
- **Return & Ratios:** MVO outperformed IHSG on 99.4% of trading days and Equal-Weight on 100% of days during the 2026 downturn—**but** carried severe concentration (`80.0%` in top 3 assets) and extreme estimation instability (**87.3% turnover**).
- **Risk Control & Stability:** HRP distributed exposure cleanly across correlation clusters (`N_eff = 8.0`, banking cluster automatically capped at `30.84%` combined), achieving the **lowest volatility, lowest 95% VaR (2.26%), lowest max drawdown among optimizers, and 4.8× lower turnover (18.3%)** than MVO.

---

## 4. Out-of-Sample Equity Curves & Drawdown
![Out-of-Sample Cumulative Return](./figures/oos_cumulative_return.png)
![Out-of-Sample Drawdown](./figures/oos_drawdown.png)

---

## 5. Files in This Folder
- [`portofolio_idx30_mvo_hrp_mvp.ipynb`](./portofolio_idx30_mvo_hrp_mvp.ipynb) — Executed Python notebook with yfinance acquisition, SLSQP MVO/MVP solvers, recursive-bisection HRP implementation, BI-Rate calibration, and full OOS evaluation.
- [`figures/`](./figures/) — Out-of-sample cumulative return and drawdown plots.

# 08. Denoised Correlation Cluster-Constrained Portfolio Optimization with Swarm Metaheuristics

**Context:** Co-Authored Quantitative Finance Research Manuscript *(prepared for UNP Journal of Statistics and Data Science with Dr. Abdurakhman et al., Universitas Gadjah Mada)*  
**Timeline:** October – December 2026 · **Role:** Co-Author & Quantitative Researcher  
**Tech Stack:** `Python` · `NumPy` · `SciPy` · `Scikit-Learn` · `Swarm Metaheuristics (GWO, WOA, HHO, MRFO)`

> **Publication Ethics Note:** This study is currently an **unpublished research manuscript**. To respect journal prior-publication and originality policies, the full manuscript PDF and experimental source code are kept private until publication. Below is a verified executive summary of the methodology and key statistical findings.

---

## 1. Research Question
Cardinality-constrained portfolio optimization is NP-hard and frequently solved with swarm intelligence algorithms. However, raw sample correlation matrices contain substantial estimation noise, causing swarm optimizers to converge to unstable, concentrated allocations across repeated runs. We investigated whether combining **Random Matrix Theory (RMT) denoising** with **correlation-cluster weight caps** improves portfolio stability and cross-algorithm consistency.

---

## 2. Methodology Overview
- **Asset Universe:** **55 U.S. equities** alongside **GLD** and **SPY** benchmarks (`2020–2026`), tested across **two distinct out-of-sample (OOS) market regimes**.
- **RMT Denoising & Clustering:** Filtered noisy eigenvalues from the empirical correlation matrix via the **Marchenko–Pastur distribution**, then clustered denoised correlation distances using k-means (**optimal $k = 4$** selected across **60 evaluated configurations**).
- **Feasibility Repair Operator:** Enforced a **35% maximum cluster-weight constraint** via a custom iterative projection/repair operator directly inside four swarm metaheuristics:
  - **Grey Wolf Optimizer (GWO)**
  - **Whale Optimization Algorithm (WOA)**
  - **Harris Hawks Optimization (HHO)**
  - **Manta Ray Foraging Optimization (MRFO)**
- **Monte Carlo Experimental Rigor:** **30 independent runs × 10,000 objective evaluations** per algorithm/configuration.
- **Formal Inference & Ablation:**
  - Pairwise Sharpe comparison via **Jobson–Korkie–Memmel** and **Ledoit–Wolf** tests with **Holm multiple-testing correction**.
  - Cross-run dispersion tested via **Brown–Forsythe variance tests**.
  - Single-stock concentration ablation isolating Eli Lilly (`LLY`), quantifying a **−0.96 Sharpe** sensitivity when removed.

---

## 3. Verified Headline Findings
- **Massive Stability Gain:** Imposing RMT-denoised cluster caps cut cross-run Sharpe standard deviation by **55%–60%** (**Brown–Forsythe $p < 0.001$**; standard deviation ratios **`0.40`** and **`0.45`**).
- **Algorithm Convergence:** Compressed inter-algorithm OOS Sharpe dispersion from **~0.7** down to **< 0.2** in OOS2—demonstrating that structural risk regularization matters far more than switching metaheuristic heuristics.

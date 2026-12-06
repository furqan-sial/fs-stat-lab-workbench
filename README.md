# Σ FS Creative Corner // STAT-LAB Decision Workbench (v3.9 QR-KERNEL)

**A Zero-Backend, Client-Side Quantitative Analytics, Householder QR Regression, Statistical Inference & Operations Research Suite.**

[![Live Demo](https://img.shields.io/badge/Live_Workbench-Launch_App-00e5ff?style=for-the-badge)](https://furqan-sial.github.io/fs-stat-lab-workbench/)
[![Release](https://img.shields.io/badge/Release-v3.9_QR--KERNEL-10b981?style=for-the-badge)](https://furqan-sial.github.io/fs-stat-lab-workbench/)
[![Studio](https://img.shields.io/badge/Studio-FS_Creative_Corner-7c4dff?style=for-the-badge)](https://furqan-sial.github.io/FS-Creative-Corner.github.io/)
[![Instagram](https://img.shields.io/badge/Instagram-%40furqan__sial__-E4405F?style=for-the-badge)](https://www.instagram.com/furqan_sial_?evlk=MW1hYWpjbmJjM3VtYQ==)

---

## Overview

**FS Creative Corner // STAT-LAB** is a standalone, single-file quantitative decision workbench engineered in pure HTML5, Tailwind CSS, and IEEE-754 Float64 JavaScript. Built for data analysts, product teams, researchers, and business decision-makers, it performs orthogonal **Householder QR regression**, **Newcombe–Wilson A/B inference**, **Monte Carlo & CLT simulations**, **one-step Holt / $\text{AR}(2)$ forecasting**, and **Simplex Linear Programming** directly inside the browser with **100% local data privacy** and zero server dependencies.

---

## Core Analytical Modules

### 01 // Data Studio, Schema Profiler & Session Persistence
* **RFC-4180 CSV Import & Export:** Full state-machine parser and encoder supporting quoted fields, embedded commas/newlines, and XSS-safe rendering.
* **Automated Schema & Quality Audit:** Infers column types (`FLOAT64` vs. `CATEGORY`), tracks missingness, measures cardinality, and summarizes bounds/modes.
* **Live Spreadsheet & Auto-Save:** Edit cells inline with automatic `localStorage` session persistence and a one-click `↺ RESET` restore control.
* **Validated Recursive-Descent Formula Parser:** Create derived features using `[Column_Name]` syntax with strict bracket, token, and division-by-zero checks (zero `eval()`).
* **Live-Synced Python & Full Executive Report Export:** Generates a dynamic `pandas` / `scipy` / `statsmodels` replication script mirroring active UI settings, plus a multi-section `.md` Executive Analytics Report.

### 02 // Exploratory Data Analysis (EDA), Boxplot & Householder QR-OLS
* **Distribution & Outlier Diagnostics:** Empirical histograms with Gaussian density overlays paired with **Tukey $1.5 \times \text{IQR}$ Boxplots** (supports segment splitting and anomaly flagging).
* **Orthogonal Householder QR Polynomial Regression ($d = 1, 2, 3$):** Mean-centered polynomial solver ($X = QR$) avoiding normal-equation ill-conditioning, complete with Student-$t$ **95% Mean Confidence Bands**, **95% Prediction Intervals**, and interactive scenario forecasting ($X_0 \rightarrow \hat{Y}_0$).
* **Complete-Case Correlation & Multicollinearity (VIF):** Pairwise complete-case Pearson correlation heatmap alongside Variance Inflation Factors ($\text{VIF}$).

### 03 // Inference, Newcombe A/B Testing, Power Curve & CLT Lab
* **Parametric Segment Testing:** Welch's Two-Sample $t$-test and One-Way ANOVA ($\eta^2$ effect size) powered by regularized incomplete Beta and Gamma special functions.
* **CRO A/B Conversion Engine:** Pooled two-proportion $Z$-test with relative lift and exact **Newcombe Method-10 Wilson Score 95% Confidence Intervals**.
* **Bayesian Belief Updater & Power Planner:** Computes posterior probability $P(H_1 \mid \text{Data})$, Bayes Factor $\text{BF}_{10}$, approximate sample size per arm, and an interactive **Statistical Power ($1 - \beta$) Curve**.
* **Interactive Distribution & CLT Lab:** Live Monte Carlo histograms, mean-centered tail probabilities, $H_0$ vs. $H_1$ sampling-mean power overlays, and Central Limit Theorem resampling across 7 probability families (Normal, Student's $t$, $\chi^2$, $F$, Exponential, Poisson, Binomial).

### 04 // Time Series Forecasting & Durbin-Levinson PACF
* **Forecasting Models:** True one-step-ahead **Holt Linear Exponential Smoothing**, **$\text{AR}(2)$ QR-OLS** with characteristic-root stationarity verification, and **Random Walk with Drift** with 95% prediction bands.
* **Correlogram Diagnostics:** Sample Autocorrelation ($\text{ACF}$) and exact recursive **Durbin-Levinson Partial Autocorrelation ($\text{PACF}$)** with $\pm 1.96/\sqrt{N}$ white-noise approximate bounds.

### 05 // Operations Research // Simplex Linear Programming Optimizer
* * **Ray-Verified 2D Polytope Visualizer:** Enumerates extreme vertices, tests recession-cone rays for diagonal unboundedness, shades the feasible polygon, and pinpoints $(x_1^\*, x_2^\*)$.
* **N-Variable Matrix Tableau Simplex:** Pivot solver with infeasibility detection, unboundedness checks, convergence guard, and dual shadow prices ($y^*$).

---

## Quick Start & Deployment

1. **Use Live Online:** Launch the hosted workbench at **[furqan-sial.github.io/fs-stat-lab-workbench](https://furqan-sial.github.io/fs-stat-lab-workbench/)**.
2. **Run Offline Locally:** Download `index.html` and open it directly in Chrome, Edge, Firefox, or Safari—no Python, R, or server installation required.

> **Validation Note:** Designed for exploratory data analysis, statistical education, and decision prototyping. Independently verify mission-critical production models against `SciPy` / `Statsmodels`.

---

## Author & Commercial Inquiries

Engineered and maintained by **Furqan Sial** — Founder of **FS Creative Corner**.

* **Portfolio & Studio:** [FS Creative Corner](https://furqan-sial.github.io/FS-Creative-Corner.github.io/)
* **Instagram:** [@furqan_sial_](https://www.instagram.com/furqan_sial_?evlk=MW1hYWpjbmJjM3VtYQ==)

---

*© 2026 FS Creative Corner • Furqan Sial. All Rights Reserved.*

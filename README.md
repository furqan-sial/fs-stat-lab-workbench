# Σ FS Creative Corner // STAT-LAB Decision Workbench

**An Enterprise-Grade, Client-Side Quantitative Analytics, Statistical Inference & Operations Research Suite.**

[![Live Demo](https://img.shields.io/badge/Live_Workbench-Launch_App-00e5ff?style=for-the-badge)](https://furqan-sial.github.io/fs-stat-lab-workbench/)
[![Studio](https://img.shields.io/badge/Studio-FS_Creative_Corner-7c4dff?style=for-the-badge)](https://furqan-sial.github.io/FS-Creative-Corner.github.io/)
[![Instagram](https://img.shields.io/badge/Instagram-%40furqan__sial__-E4405F?style=for-the-badge)](https://www.instagram.com/furqan_sial_?evlk=MW1hYWpjbmJjM3VtYQ==)

---

## Overview

**FS Creative Corner // STAT-LAB** is a zero-backend, single-file analytical workbench engineered in pure HTML5, Tailwind CSS, and IEEE-754 Float64 JavaScript. Designed for data analysts, quantitative researchers, operations teams, and business decision-makers, it performs exact numerical matrix inversions, probability density evaluations, Monte Carlo simulations, time-series forecasting, and Simplex Linear Programming directly inside the browser with zero external server dependencies.

---

## Core Analytical Modules

### 01 // Data Studio & Schema Profiler
* **Automated Schema & Data Quality Audit:** Infers column data types (`FLOAT64` vs. `CATEGORY`), tracks missingness, measures cardinality, and computes min/max bounds or modal categories.
* **Live Inline Spreadsheet Editor:** Edit cell values directly in the browser, add/remove rows, or load curated built-in business and experimental datasets.
* **Safe Recursive-Descent Formula Parser:** Create derived variables using intuitive `[Column]` bracket syntax without unsafe `eval()` execution.
* **Reproducible Code & Brief Export:** Generates ready-to-run `pandas` / `scipy` Python replication scripts and downloadable Markdown executive summaries.

### 02 // Exploratory Data Analysis (EDA), Boxplot & Polynomial OLS
* **Distribution & Outlier Diagnostics:** Empirical histograms with Gaussian kernel/density overlays paired with **Tukey 1.5×IQR Boxplots** (supports group/segment comparisons and anomaly flagging).
* **Polynomial Regression Engine ($d = 1, 2, 3$):** Exact Normal Equations $(X^\top X)^{-1}X^\top y$ solver for Linear, Quadratic, and Cubic models with 95% confidence bands and interactive point forecasting ($X_0 \rightarrow \hat{Y}_0$).
* **Multicollinearity & Correlation Matrix:** Full Pearson correlation heatmap alongside Multiple OLS Variance Inflation Factors ($\text{VIF}$) to detect predictor collinearity.

### 03 // Inference, Bayesian Updating, Power Curve & CLT Lab
* **Parametric Hypothesis Testing:** Welch's Two-Sample $t$-test and One-Way ANOVA powered by exact regularized incomplete Beta and Gamma special functions.
* **Conversion Rate A/B Calculator:** Two-proportion $z$-test with absolute/relative lift metrics and 95% confidence intervals.
* **Bayesian Belief Updater:** Computes posterior probabilities $P(H_1 \mid \text{Data})$ from prior odds and observed Bayes Factors.
* **Sample Size & Statistical Power Planner:** Interactive power curve ($1 - \beta$ vs. sample size per arm $n$) with 80% and 90% power benchmarks.
* **Central Limit Theorem (CLT) Simulator:** Live Monte Carlo resampling across Normal, Exponential, Uniform, and bimodal distributions.

### 04 // Time Series Forecasting & Correlogram Diagnostics
* **Forecasting Models:** Holt Linear Exponential Smoothing, Yule-Walker $\text{AR}(2)$ autoregression, and Random Walk with Drift models with 95% multi-step prediction intervals.
* **Autocorrelation Analysis:** Sample Autocorrelation Function ($\text{ACF}$) and recursive Durbin-Levinson Partial Autocorrelation ($\text{PACF}$) correlograms with 95% Bartlett significance bounds.

### 05 // Simplex Linear Programming (LP) Optimizer
* **Dual-Mode Solver:**
  * **2D Polytope Geometry Visualizer:** Renders feasible half-spaces, vertices, iso-profit lines, and optimal corner solutions.
  * **N-Variable Matrix Tableau Engine:** Full Simplex pivot solver with slack/surplus tracking and dual shadow price sensitivity analysis.

---

## Quick Start & Deployment

1. **Run Locally:** Download `index.html` and double-click to open it in any modern browser (Chrome, Edge, Firefox, Safari). No installation, Node.js, or Python environment required.
2. **Deploy via GitHub Pages:**
   * Upload `index.html` and `README.md` to your GitHub repository.
   * Navigate to **Settings → Pages**, select the `main` branch (`/root`), and click **Save**.

---

## Author & Commercial Inquiries

Engineered and maintained by **Furqan Sial** — Founder of **FS Creative Corner**.

* **Portfolio & Services:** [FS Creative Corner](https://furqan-sial.github.io/FS-Creative-Corner.github.io/)
* **Instagram:** [@furqan_sial_](https://www.instagram.com/furqan_sial_?evlk=MW1hYWpjbmJjM3VtYQ==)

---

*© 2026 FS Creative Corner. All Rights Reserved.*

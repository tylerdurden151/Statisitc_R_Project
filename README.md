# Azure VM CPU Utilization — Multiple Linear Regression

A STAT 420 project modeling **average CPU utilization** of Azure virtual machines using multiple linear regression, built on Microsoft's public production VM traces (2.7M+ VMs).

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![R Markdown](https://img.shields.io/badge/R%20Markdown-analysis-blue)
![License](https://img.shields.io/badge/license-MIT-green)

🔗 **[View the rendered report](https://tylerdurden151.github.io/Azure-VM-CPU-Prediction/)**

---

## Overview

This project uses the **vmtable**, **subscriptions**, and **deployments** traces from the [Azure Public Dataset V2](https://github.com/Azure/AzurePublicDataset/releases/tag/dataset-v2) — a sanitized, representative sample of Microsoft Azure's first-party VM workload from one region, collected over 30 days in 2019 (2,695,548 VM observations across 6,687 subscriptions).

The goal is to explain differences in a VM's average CPU utilization (`avg_cpu`) using both continuous predictors (VM lifetime, deployment size, subscription VM count, 95th-percentile max CPU) and categorical predictors (VM category, virtual core count bucket, memory size bucket). Because `p95_max_cpu` is measured over the same window as the response, the model explains *observed* utilization rather than predicting utilization at deployment time — a configuration-only model (excluding `p95_max_cpu`) is also fit to quantify what's lost without that information. The analysis is framed around **cloud capacity planning**.

---

## Screenshots

| Raw vs. Log-Transformed Response | Predictor Scatterplots |
|---|---|
| ![Raw vs log response](assets/screenshots/Raw%20vs%20Log%20Response.png) | ![Scatter plots of predictors vs log response](assets/screenshots/Scatter%20plots%20of%20predicters%20w%3Alog%20response.png) |

| Categorical Predictor Boxplots | Untransformed vs. Log Model Diagnostics |
|---|---|
| ![Box plots of categorical predictors](assets/screenshots/Box%20plot.png) | ![Untransformed vs log model diagnostics](assets/screenshots/Untransformed%20vs%20log%20model.png) |

---

## Methodology

1. **Data cleaning** — checked for missing values, incorrect data types, duplicate rows, spelling/typo errors in categorical fields, and range/logic outliers (e.g., CPU outside 0–100%, deletion timestamps before creation). No missing values, duplicates, or invalid ranges were found.
2. **Joining & sampling** — left-joined `deployment_size` and `count_vm_created` onto the VM table, computed VM lifetime from timestamps, excluded VMs with nonpositive lifetime or zero average CPU, then drew a seeded random sample of 100,000 VMs (from 2,551,061 eligible) for tractable plotting and testing.
3. **Exploratory data analysis** — examined the response and predictor distributions (skewness, transformations), categorical predictor frequencies, multicollinearity among continuous predictors, and relationships between each predictor and `avg_cpu`.
4. **Full model** — fit both an untransformed model and a fully-logged model (`log(avg_cpu)`, `log(lifetime_hrs)`), compared via 10-fold cross-validation, residual diagnostics, and VIF.
5. **Model improvement** — tested transformations (squared `p95_max_cpu`, log-scaled size predictors), automated AIC/BIC backward selection, and interaction terms (`p95_max_cpu` × VM category, `p95_max_cpu` × memory bucket), applied in parallel to both the untransformed and logged model families.
6. **Final model selection** — compared the best untransformed and logged interaction models on cross-validated RMSE/MAE, fitted-value validity (negative CPU predictions), and residual diagnostics (constant variance, normality).

---

## Key Findings

- The raw `avg_cpu` distribution is strongly right-skewed (skewness 1.57); log transformation reduces skew but doesn't fully normalize it.
- The untransformed model achieved a lower cross-validated RMSE (11.62 vs. 12.66 CPU points) than the logged model, but produced **5,553 impossible negative CPU predictions** and showed a wedge-shaped residual pattern with clear non-normality.
- The **final model** (`model_int3_log`) is a logged multiple regression with a quadratic `p95_max_cpu` term and interactions between `p95_max_cpu` and both VM category and memory bucket. It was chosen over the untransformed alternative because it produces only valid (positive) fitted values, has a lower cross-validated MAE (7.63 vs. 7.72), and better satisfies the constant-variance and normality assumptions.
- The final model explains **~85% of the variation** in logged average CPU utilization, with a cross-validated MAE of about 7.6 CPU percentage points (sample mean utilization: 15.9%).
- Doubling a VM's lifetime is associated with ~3.2% lower average CPU utilization; doubling deployment size is associated with ~9.3% higher utilization; doubling subscription VM count is associated with ~9.4% lower utilization.
- When restricted to configuration-only predictors (excluding `p95_max_cpu`, unavailable at deployment time), cross-validated MAE rises from ~7.6 to ~13.1 CPU points — the model is better suited to analyzing observed workloads than predicting a new VM's usage at deployment.

See the [full report](https://tylerdurden151.github.io/Azure-VM-CPU-Prediction/) for complete diagnostics, statistical tests, and discussion of limitations (non-independence of VMs within subscriptions, censored lifetimes, and aliasing between the highest core-count and memory categories).

---

## Repository Structure

```
Azure-VM-CPU-Prediction/
├── Project.Rmd                              # Full analysis: cleaning, EDA, modeling, diagnostics, conclusion
├── Project.html                              # Knitted HTML output
├── docs/index.html                           # Published version (GitHub Pages)
├── schema.csv                                 # Column definitions for the Azure trace files
├── trace_data_vmtable_vmtable.csv            # VM-level trace (not tracked — see below)
├── trace_data_deployments_deployments.csv    # Deployment-level trace (not tracked — see below)
├── trace_data_subscriptions_subscriptions.csv # Subscription-level trace (not tracked — see below)
├── assets/screenshots/                        # Key plots from the analysis
└── LICENSE
```

> **Note:** `.csv` data files are excluded via `.gitignore`. Download the vmtable, deployments, and subscriptions traces from the [Azure Public Dataset V2 release](https://github.com/Azure/AzurePublicDataset/releases/tag/dataset-v2) and place them in the project root to reproduce the analysis.

---

## Reproducing the Analysis

### Prerequisites

- R and RStudio
- Packages: `data.table`, `readr`, `dplyr`, `faraway`, `knitr`

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/tylerdurden151/Azure-VM-CPU-Prediction.git
   ```
2. Download the three Azure Public Dataset V2 trace CSVs (vmtable, deployments, subscriptions) and place them in the project root, alongside `schema.csv`.
3. Open `Azure-VM-CPU-Prediction.Rproj` in RStudio.
4. Knit `Project.Rmd` to reproduce the full report.

---

## License

This repository's code is licensed under the **MIT License** — see [LICENSE](LICENSE). That's an appropriate, standard choice for sharing the analysis code and should not need to change.

One thing worth calling out explicitly in the README (not a license *change*, just a clarification): the **underlying dataset** is Microsoft's Azure Public Dataset V2, released separately under a **CC-BY** license by Microsoft — it is not authored by this project and is not redistributed here (the `.csv` files are `.gitignore`d). The MIT license on this repo covers the analysis code (`Project.Rmd`) only, not the dataset itself.

---

## Author

Timothy Eckart — STAT 420, 2026

## Reference

Cortez, E., Bonde, A., Muzio, A., Russinovich, M., Fontoura, M., & Bianchini, R. (2017). Resource Central: Understanding and predicting workloads for improved resource management in large cloud platforms. In *Proceedings of the 26th Symposium on Operating Systems Principles (SOSP '17)* (pp. 153–167). ACM.

Microsoft Azure. (2019). *AzurePublicDataset: Microsoft Azure traces* (Version 2) [Data set]. GitHub. https://github.com/Azure/AzurePublicDataset

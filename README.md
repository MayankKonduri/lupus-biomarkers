<div align="center">

# Identification of Key Biomarkers in Patients with Lupus Nephritis

### Mohan Lab · University of Houston · Data Science Internship

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-Lasso_+_LogReg-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/pandas-Excel_I%2FO-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/BayesiaLab-Network_Analysis-005A9C?style=for-the-badge" alt="BayesiaLab" />
</p>
 
<p>
  <img src="https://img.shields.io/badge/panels-top_3_·_5_·_10-blue?style=flat-square" alt="Panels" />
  <img src="https://img.shields.io/badge/patient_data-not_included-lightgrey?style=flat-square" alt="Data" />
  <img src="https://img.shields.io/badge/scope-selected_portions-yellow?style=flat-square" alt="Scope" />
</p>

</div>

> [!IMPORTANT]
> This repository contains **selected portions** of the project — the application
> of *Lasso Regression* for biomarker optimization, along with data
> visualization conducted using tools like BayesiaLab and Google Sheets.
>
> **No patient data is included.** The scripts read Excel workbooks that are not
> part of this repository, so the pipeline is provided for review and reference
> rather than direct execution.

---

## Overview

This project involves advanced data analysis and machine learning techniques
applied to biomedical research, with a specific focus on identifying biomarkers
for Lupus Nephritis. The objective is to support ongoing efforts in the quest to
find effective treatments and potentially a cure for this kidney disease.

Concretely: given a panel of urinary and serum protein measurements, rank the
biomarkers by how much they contribute to separating patient groups, then check
whether a small combined panel classifies better than any single marker alone.

---

## Objectives

<table>
<tr>
<td width="55"><h3 align="center">📉</h3></td>
<td>

**Lasso Regression for Biomarker Optimization**

Applied Lasso Regression to improve the accuracy of biomarker data, shifting
from traditional models to a binary classification approach to optimize
biomarker panels for the highest possible ROC AUC scores.

</td>
</tr>
<tr>
<td width="55"><h3 align="center">🕸️</h3></td>
<td>

**Visualization of Protein Relationships in Lupus Nephritis**

Leveraging BayesiaLab, analyzed and visualized complex relationships between
various proteins within Lupus Nephritis data. This work enhances the
understanding of target genes associated with Lupus and refines biomarker
panels.

</td>
</tr>
<tr>
<td width="55"><h3 align="center">🗂️</h3></td>
<td>

**Data Aggregation Across Diverse Databases**

Aggregated and synthesized plots from over ten different databases, providing a
broad perspective on the impacts of Lupus across varied patient demographics.
This compilation aids researchers by revealing patterns that could inform more
effective treatments.

</td>
</tr>
</table>

---

## Project Highlights

- **Enhanced Biomarker Panels** through data-driven selection methods,
  emphasizing proteins and genetic markers relevant to Lupus Nephritis.
- **Detailed ROC Curves** for specific protein comparisons to assess diagnostic
  accuracy.
- **Cross-Platform Data Synthesis:** finalized a spreadsheet of aggregated plots,
  facilitating a clear view of trends for potential reference in multiple
  forthcoming publications.

---

## Pipeline

```
  Processed_LassoTestData.xlsx          (not in repo — patient data)
              │
              │  drop rows with missing Group label
              ▼
  ┌───────────────────────────────────────────────┐
  │  Split 75 / 25, stratified by Group           │
  │  StandardScaler fit on train only             │
  └───────────────────────┬───────────────────────┘
                          ▼
  ┌───────────────────────────────────────────────┐
  │  LassoCV     α ∈ logspace(-4, 1, 50), 5-fold  │
  │              → rank features by |coefficient| │
  └───────────────────────┬───────────────────────┘
                          ▼
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
     Top 3             Top 5            Top 10
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
  ┌───────────────────────────────────────────────┐
  │  LogisticRegression, L1 penalty, saga solver  │
  │  C = 1 / α_best                               │
  │  → accuracy · ROC AUC · confusion matrix      │
  └───────────────────────┬───────────────────────┘
                          ▼
      ┌───────────────────┴────────────────────┐
      ▼                   ▼                    ▼
  Equations.txt   Coefficients.xlsx   Classification.png
                          │
                          ▼
              Test 3 — per-protein ROC curves
              compared against the combined panel
```

Lasso serves as the **feature selector**, not the final classifier: its
coefficient magnitudes rank the biomarkers, and a separate L1-penalized logistic
regression is then fit on each top-*N* subset to produce the reported accuracy
and AUC.

---

## Repository Layout

```text
.
├── LassoTestData_LassoAlgorithm.py     # main pipeline — selection, fitting, export
│
├── Test_1_2_AUC_Values_Accumulation_Function.txt        # Tests class: per-protein AUC accumulation
├── Test_1_2_AUC_Values_Accumulation_Implementation.txt  # invocation with group sizes
├── Test_3_Plotting_ROC_Function.txt                     # test_3_roc_curve(): ROC plotting
├── Test_3_Plotting_ROC_Implementation.txt               # drives ROC plots from Lasso output
│
├── TrialLassoResults/
│   ├── Trial_Lasso_Equations.txt                # fitted equations + accuracy/AUC per panel
│   ├── Trial_Lasso_Coefficients_Top_N.xlsx      # one sheet per top-N panel
│   └── Trial_Lasso_Binary_Classification_Top_N.png
│
└── Test_1&2&3_Code_ForReference/                # (duplicate of the four .txt files above)
```

> [!NOTE]
> The four `Test_*.txt` files and the three `TrialLassoResults/` outputs each
> appear **twice** — once at the repository root and once inside a subfolder.
> See [Known Issues](#-known-issues).

---

## Results

<div align="center">

![Trial_Lasso_Binary_Classification_Top_N](https://github.com/user-attachments/assets/d7e24399-023b-4919-b10f-c146352ab880)

</div>

The selected panel, ranked by Lasso coefficient magnitude:

| Rank | Biomarker | Coefficient |
|:---:|:---|---:|
| 1 | L-selectin (ng/mg) | −0.1106 |
| 2 | Ferritin (ng/mg) | −0.0975 |
| 3 | TWEAK | −0.0867 |
| 4 | IL-2rβ (pg/mg) | −0.0679 |
| 5 | NCAM1 (ng/mg) | −0.0565 |
| 6 | TGFβ (pg/mg) | −0.0519 |
| 7–10 | CD163, Hemopexin, KIM-1, VCAM-1 | 0 (eliminated) |

Reported performance, from `Trial_Lasso_Equations.txt`:

| Panel | Accuracy | AUC | Zero coefficients | Individual AUCs exceeding the panel |
|:---|:---:|:---:|:---:|:---:|
| Top 3 | 0.91 | 0.96 | 0 | 0 |
| Top 5 | 0.91 | 0.96 | 0 | 0 |
| Top 10 | 0.91 | 0.96 | 4 | 0 |

The last column is the headline finding: **no single protein outperformed the
combined panel** in any of the three configurations. Lasso drove four of the top
ten features to exactly zero, so the effective panel saturates at six markers —
adding the fourth through tenth ranked features changed neither accuracy nor AUC.

> [!WARNING]
> These figures rest on a small test set. The Test 1–2 configuration specifies
> group sizes of **15 and 28** (43 samples); a stratified 25% split leaves
> roughly **11 test samples**, so an accuracy of 0.91 corresponds to about
> 10 correct out of 11. Confidence intervals on an AUC estimated from that many
> points are wide, and identical metrics across all three panels are consistent
> with a test set too small to distinguish them. Worth reporting alongside a
> bootstrap CI, or cross-validated rather than single-split, before these numbers
> go into a manuscript.

---

## Model Architecture and Tools

| Tool | Role |
|:---|:---|
| **Lasso Regression** (`LassoCV`) | Ranks biomarkers by coefficient magnitude; α selected by 5-fold CV over `logspace(-4, 1, 50)` |
| **Logistic Regression** (L1, `saga`) | Fits the classifier on each top-*N* subset; `C = 1/α_best` ties regularization strength to the Lasso solution |
| **StandardScaler** | Zero-mean, unit-variance scaling; fit on training data only |
| **BayesiaLab** | Visualizes relationships between proteins, aiding understanding of gene–protein interactions within Lupus Nephritis |
| **Google Sheets** | Synthesizes complex data across patient demographics for comprehensive visual analysis |

<details>
<summary><b>Supporting test scripts</b></summary>

<br>

**Test 1–2 — AUC accumulation.** A `Tests` class that reads the processed
workbook and computes per-protein AUC values and fold changes across the two
groups, writing a plottable output workbook.

**Test 3 — ROC plotting.** `test_3_roc_curve()` reads that plottable workbook,
parses stored TPR/FPR arrays, sorts by AUC then sensitivity, and overlays curves
for a chosen set of proteins. The implementation file drives it from the Lasso
coefficient workbook, so the panels plotted are exactly the ones Lasso selected.

Both are stored as `.txt` rather than `.py`, so they are reference listings
rather than importable modules.

</details>

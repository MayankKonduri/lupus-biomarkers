<div align="center">

# 🧬 Identification of Key Biomarkers in Patients with Lupus Nephritis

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

---

## ⚠️ Known Issues

Observations from reading the code. Nothing here has been changed.

> [!CAUTION]
> **Hardcoded absolute paths throughout.** `LassoTestData_LassoAlgorithm.py`
> contains five references to `/Users/mayank/Downloads/SemesterMohanLab/`, and
> the Test 1–2 and Test 3 files contain more. The script cannot run on any other
> machine as written. Lifting these into variables at the top — or reading a
> `DATA_DIR` environment variable — would make the pipeline portable without
> exposing any data.

> [!CAUTION]
> **All three confusion matrices show the same model.** The plotting loop runs
> after the `with open(...)` block has finished, so `log_reg` and `X_test_top_n`
> still hold values from the **final** iteration (Top 10). Every panel in
> `Trial_Lasso_Binary_Classification_Top_N.png` is therefore the Top 10 model's
> confusion matrix, labelled as Top 3, Top 5, and Top 10. Storing each fitted
> model in `results[top_n]` during the loop and reading it back when plotting
> would fix it. This affects the figure shown above.

> [!WARNING]
> **The printed equation isn't the model that produced the AUC.**
> `print_lasso_equation()` formats coefficients from the `LassoCV` fit, but the
> accuracy and AUC come from the separately fitted `LogisticRegression`. The
> output is labelled `Logit(Probability of Active LN) = ...`, which reads as the
> logistic model's equation. Same issue in the figure: the right-hand panels are
> titled *Logistic Regression Coefficients* but plot `lasso_coefficients`. Either
> label them as Lasso selection weights, or plot `log_reg.coef_`.

> [!WARNING]
> **Group labels differ between the README and the code.** This document
> mentions ROC curves for *CRC (Colorectal Cancer) vs. HC (Healthy Controls)*,
> while `Test_3_Plotting_ROC_Implementation.txt` sets `HC = 'Active Renal'` and
> `PG = 'Inactive SLE'`. If the CRC comparison belongs to a different sub-study,
> saying so would prevent a reader from assuming the results above are that
> comparison.

> [!NOTE]
> **Verify that `Group` is column 0.** `biomarker_columns = data.columns[1:]`
> assumes the label sits in the first column. If `Group` appears anywhere else,
> it lands in `X` and the model trains on the label — which would explain a high
> AUC. A one-line guard is cheap insurance:
> ```python
> biomarker_columns = data.columns.drop('Group')
> ```

> [!NOTE]
> **Every file is committed twice.** The four `Test_*.txt` files exist at the
> root and inside `Test_1&2&3_Code_ForReference/`; the three result files exist
> at the root and inside `TrialLassoResults/`. Byte-for-byte identical. Keeping
> only the subfolder copies would halve the tree and remove the risk of the two
> versions drifting apart. Also note that `&` in a directory name needs quoting
> in most shells.

> [!NOTE]
> **`LassoCV(tol=0.01)` is a loose convergence tolerance** — the scikit-learn
> default is `1e-4`. Combined with `max_iter=10000`, this may stop the
> coordinate descent well before convergence and shift which features surface in
> the ranking. Worth confirming the selected panel is stable at a tighter
> tolerance.

> [!NOTE]
> **Column names carry leading whitespace** — `' L-selectin ng/mg'` and
> `' TGFβ pg/mg'` both begin with a space. The AUC workbook is stripped with
> `rename(columns=lambda x: x.strip())`, but the biomarker columns are not, so
> the two sources can fail to join on name.

> [!NOTE]
> **No `requirements.txt`.** Dependencies are `pandas`, `numpy`, `matplotlib`,
> `scikit-learn`, and `openpyxl` for Excel I/O.

---

## References

[1] Tibshirani, R. (1996). *Regression shrinkage and selection via the lasso.*
Journal of the Royal Statistical Society: Series B, 58(1), 267–288.

---

<div align="center">
<sub>Mohan Lab · Department of Biomedical Engineering · University of Houston</sub>
</div>

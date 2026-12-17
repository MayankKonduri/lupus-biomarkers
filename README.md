# Lupus Biomarkers

**Finding a few proteins that show when lupus is attacking the kidneys.**

Lupus nephritis is kidney disease caused by lupus. Doctors need better ways to tell when it is active. In this project, I used machine learning to search a set of protein measurements for the few that best separate patients with active kidney disease from patients whose lupus is inactive.

I did this work as a data science intern in the Mohan Lab at the University of Houston.

**[See my end-of-internship presentation (PDF)](docs/MohanLab_Internship_Presentation.pdf)**

![Two charts. Left: the model sorted 10 of 11 test samples correctly. Right: the proteins that mattered most, led by L-selectin, ferritin and TWEAK](docs/results.png)

## What I found

- **Three proteins did most of the work:** L-selectin, ferritin and TWEAK.
- **The model sorted 10 of 11 test samples correctly** (accuracy 0.91, AUC 0.96). Adding more proteins didn't improve that.
- **The group beat any single protein.** No protein on its own scored higher than the combined set.

> **This is an early result from a small study:** 43 patient samples, 11 of them used for testing. It is research, not a medical test.

## How it works

1. **Split the data.** Three quarters of the samples train the model, and the rest test it.
2. **Rank the proteins.** A method called Lasso regression scores each protein and drops the ones that don't help.
3. **Test small groups.** A second model tries the top 3, 5 and 10 proteins and measures how well each group sorts the patients.

## What is in this repository

| File or folder | What it is |
|---|---|
| [`LassoTestData_LassoAlgorithm.py`](LassoTestData_LassoAlgorithm.py) | The main program |
| [`TrialLassoResults`](TrialLassoResults) | The results: charts, scores and the formula for each group |
| [`Test_1&2&3_Code_ForReference`](Test_1%262%263_Code_ForReference) | Code that scores each protein on its own and draws the comparison charts |

**No patient data is included.** The programs read files that stay with the lab, so you can read the code here but not run it.

Want the technical details? See [How it works](docs/HOW_IT_WORKS.md).

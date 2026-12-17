# Diabetes Risk Classification with Random Forest and XGBoost

This repository contains the code for the 7PAM2002 Machine Learning and Neural Networks individual assignment, which trains and compares a Random Forest and an XGBoost classifier on a 776-record diabetes screening dataset in two notebooks, one built with ChatGPT and one with Claude.

## What's in the repo

| File | Description |
|---|---|
| `25036692_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25036692_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the nine columns by position.
2. **Cleans** the data by parsing unit tags (mg/dL, kg/m2), comma decimals, quoted numerics and sentinel codes (-999, "zero"), mapping ten outcome-label variants onto a binary target, repairing a negative age, and removing 8 duplicate records, which keeps 768 of the 776 rows.
3. **Explores** the data with four plots: class balance, missing values per feature, feature distributions by class and a correlation matrix.
4. **Trains** Random Forest and XGBoost inside a sklearn Pipeline (scaler, KNN imputer, model) so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with Optuna (TPE sampler, 60 trials) using 5-fold stratified cross-validation on PR-AUC, then tests them at 80/20 and 65/35 train/test split fractions.
6. **Evaluates** with confusion matrices, ROC and precision-recall curves, split sensitivity over 10 random seeds, learning curves, permutation importance and an analysis of misclassified records.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session, then choose Runtime > Run all. Takes 2 to 4 minutes end to end.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run each one from top to bottom.

## Reproducibility

Random seeds are fixed at 53 in both notebooks, and every train/test split is stratified on the outcome label. Running either notebook top to bottom reproduces the numbers and figures reported in the accompanying write up. The scikit-learn version is capped below 1.9 in `requirements.txt`, because newer releases change the Random Forest results slightly.

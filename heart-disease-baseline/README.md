# heart-disease-baseline

A small, preliminary baseline experiment. It follows the same data, split and
preprocessing specification as `calibration-and-abstention`.

## Research Question

How do logistic regression and a random forest compare at distinguishing the
presence from the absence of heart disease in the UCI Cleveland subset, under a
leakage-free preprocessing pipeline?

## Dataset

- **Source:** [UCI Heart Disease](https://doi.org/10.24432/C52P4X), processed
  Cleveland subset (303 patients, 13 features; CC BY 4.0).
- **Target:** `num` (0–4), binarized as `num > 0`.
- **Numeric features:** `age`, `trestbps`, `chol`, `thalach`, `oldpeak`, `ca`.
- **Categorical features:** `sex`, `cp`, `fbs`, `restecg`, `exang`, `slope`, `thal`.
- **Missing values:** marked `?` in the raw file; they occur in `ca` and `thal`.
  The notebook prints the counts.
- **Data loading:** the notebook reads `data/heart_cleveland.csv` first. If it
  is absent, it downloads from UCI and caches that CSV; without a network it
  reads `data/processed.cleveland.data`. No data file is shipped; see
  [`data/README.md`](data/README.md).

## Methodology

1. Stratified 80/20 train/test split (`random_state=42`) **before** any
   imputation, scaling or encoding.
2. `Pipeline` + `ColumnTransformer`, fitted on the training set only:
   - Numeric: median imputation, then `StandardScaler`.
   - Categorical: most-frequent imputation, then
     `OneHotEncoder(handle_unknown="ignore")`.
3. Models:
   - `LogisticRegression(max_iter=1000)`
   - `RandomForestClassifier(n_estimators=300, random_state=42)`
4. Test-set metrics: ROC-AUC, PR-AUC (average precision), F1, sensitivity,
   specificity and confusion matrix. Threshold-based metrics use the default
   `predict` rule. No hyperparameter or threshold tuning.

## Preliminary Results

| Model | ROC-AUC | PR-AUC | F1 | Sensitivity | Specificity |
|---|---|---|---|---|---|
| Logistic Regression | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |
| Random Forest | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |

| Model | TN | FP | FN | TP |
|---|---|---|---|---|
| Logistic Regression | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |
| Random Forest | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |

Running the notebook writes `results/metrics.csv` and
`figures/baseline_comparison.png`. The tables above are filled in by hand.

## Limitations

- **Small sample size:** the test set has about 61 patients, so estimates have
  high variance. No confidence intervals or repeated splits are reported.
- **Single-center data:** only the Cleveland subset is used, from an older,
  selected clinical population.
- **No external validation:** performance on other sites or populations is unknown.
- **Preliminary scope:** two untuned models and one split. Calibration is not
  assessed here. Results must not be used for clinical decisions.

## How to reproduce

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace heart_disease_baseline.ipynb
```

Or open it with `jupyter lab` and choose **Run All**.

The notebook writes data and test-index hashes to
`results/split_fingerprint.json`. `calibration-and-abstention` checks itself
against that file. For exact
numerical reproduction, record your installed versions with `pip freeze`.

## Repository layout

```
heart_disease_baseline.ipynb
requirements.txt
data/       local fallback files
figures/    baseline_comparison.png (generated)
results/    metrics.csv (generated)
```

# AI Model Risk & Controls Review: CKD Prediction System

An independent-style assurance review of my own Chronic Kidney Disease (CKD) prediction model (Random Forest, 24 clinical features, Flask app). The aim was to audit it the way a risk consulting team would: find risks and control gaps, rate them, and recommend practical controls.

**Tools:** Python (pandas, scikit-learn, matplotlib), SHAP, Jupyter, Excel, ReportLab

## What was reviewed
| Area | What I checked |
|---|---|
| Data governance | Missing values, duplicates, class balance, stray whitespace, out-of-range values |
| Model performance | Leakage test, 5-fold CV, precision/recall/F1, confusion matrix, decision thresholds |
| Robustness | Noise, randomly blanked inputs |
| Fairness | Age-group performance (dataset has no gender field) |
| Explainability | Global feature importance and three local SHAP explanations from the app |
| Operational controls | Inference code tested with empty, invalid and unknown input; versioning and monitoring gaps |

## Headline results
- 5-fold CV: accuracy **99.0%**, recall **99.6%**. Strong, but on a small single-source dataset (400 rows), so treated as optimistic.
- Missing data: **1,009 values** (rbc 38%, rc 32.5%, wc 26.2%).
- An **empty form still returns "CKD" (P = 0.86)**; sugar = 30 and blood pressure = -80 are accepted without warning.
- A borderline CKD sample scores only 0.61 against a 0.5 cut-off.
- Imputation before the train/test split (leakage) found; no measurable effect on this data, but unsafe practice.
- **12 risks rated:** 5 High, 6 Medium, 1 Low, each with a recommended control.

## Repository structure
```
├── data/ckd.csv
├── notebooks/ckd_model_risk_review.ipynb   # full analysis (executed)
├── src/                                    # the audited app: train.py, inference.py, app.py, model
├── shap_plots/                             # 3 local SHAP explanations
├── reports/CKD_Model_Risk_Review.pdf       # client-style report (4 pages)
├── reports/*.png                           # charts used in the report
├── risk_register/risk_register.csv         # 12 risks: likelihood x impact, controls, owners
├── risk_register/audit_results.xlsx        # all result tables
└── requirements-audit.txt
```

## How to run
```bash
pip install -r requirements-audit.txt
cd notebooks
jupyter notebook ckd_model_risk_review.ipynb
```

## Limitations
Self-review on one 400-record dataset and one 80-row test split. No clinical validation; not for patient care. The genetic-algorithm work from the related paper is not part of this repository.

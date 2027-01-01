# Loan Default Risk Prediction

پیش‌بینی ریسک نکول وام با یادگیری ماشین — پروژه‌ی کارشناسی

An end-to-end ML pipeline that predicts the probability of a borrower defaulting on a loan.

## Dataset

`data/raw/dataset.csv` — 32,581 rows × 12 columns.

| Column | Description |
|---|---|
| `person_age` | Age of the applicant |
| `person_income` | Annual income |
| `person_home_ownership` | RENT / MORTGAGE / OWN / OTHER |
| `person_emp_length` | Employment length (years) |
| `loan_intent` | Purpose of the loan |
| `loan_grade` | Loan grade assigned by the lender (A–G) |
| `loan_amnt` | Loan amount |
| `loan_int_rate` | Interest rate (%) |
| `loan_status` | **Target** — 1 = default, 0 = repaid |
| `loan_percent_income` | loan_amnt / person_income |
| `cb_person_default_on_file` | Previous default on record (Y/N) |
| `cb_person_cred_hist_length` | Credit history length (years) |

## Project structure

```
├── data/
│   ├── raw/          # original dataset (not tracked in git)
│   └── processed/    # cleaned data
├── notebooks/        # 01_eda, 02_preprocessing, 03_modeling, 04_evaluation
├── src/              # reusable python modules
├── models/           # trained model artifacts
├── reports/figures/  # charts used in the report
└── requirements.txt
```

## Roadmap

- [ ] Phase 1 — EDA & data cleaning
- [ ] Phase 2 — Preprocessing pipeline
- [ ] Phase 3 — Model training & comparison
- [ ] Phase 4 — Evaluation, threshold tuning & SHAP
- [ ] Phase 5 — Final report

## How to run

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

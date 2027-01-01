# Healthcare Claim Denial Analytics

An end-to-end data analytics and machine learning portfolio project using **Python, SQL, Excel, SQLite, scikit-learn, and Streamlit** to explore healthcare insurance claim denials.

> **Important:** This educational project uses synthetic data only. It does not contain real patient, hospital, or insurance-company records. Denial patterns are deliberately planted in the generated data; findings are demonstrations, not evidence about real-world payers or providers.

## Objectives

- Generate and clean a synthetic healthcare claims dataset.
- Measure claim volume, denial rate, and denied billed amount.
- Analyze denials by reason, payer, department, authorization status, filing delay, and month.
- Compare Logistic Regression and Random Forest using chronological validation.
- Evaluate threshold trade-offs with precision, recall, F1-score, and confusion-matrix counts.
- Deliver an interactive Streamlit dashboard and Excel report.

## Technology stack

| Area | Tools |
|---|---|
| Programming and data | Python, pandas, NumPy |
| Database and querying | SQLite, SQL |
| Machine learning | scikit-learn, joblib |
| Dashboard | Streamlit |
| Reporting | Excel, openpyxl |
| Testing | pytest |

## Repository structure

```text
healthcare-claim-denial-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── dashboard.py
├── queries.sql
├── src/
│   ├── __init__.py
│   ├── generate.py
│   ├── clean.py
│   ├── analyze.py
│   └── predict.py
├── tests/
│   └── test_project.py
├── models/
│   └── denial_model.joblib
├── output/
│   ├── denial_report.xlsx
│   ├── feature_importance.csv
│   ├── model_comparison.csv
│   └── threshold_analysis.csv
├── data/
│   └── README.md
└── Sample_results/
    └── screenshots
```

Raw CSV and SQLite files are generated locally and excluded from Git. The saved model and compact analysis outputs are included as portfolio artifacts.

## Run locally

### 1. Clone

```bash
git clone https://github.com/DEEPA-coder20/healthcare-claim-denial-analytics.git
cd healthcare-claim-denial-analytics
```

### 2. Create a virtual environment

**Windows PowerShell**
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the complete pipeline from the repository root

```bash
python -m src.generate
python -m src.clean
python -m src.analyze
python -m src.predict
```

This generates the synthetic raw CSV, SQLite database, Excel report, model comparison, feature importance, threshold analysis, and trained Random Forest model.

### 5. Launch the dashboard

```bash
streamlit run dashboard.py
```

Open the local address printed by Streamlit in your browser.

### 6. Run tests

```bash
python -m pytest -q
```

## Model evaluation

The committed model comparison was generated with a chronological split: earlier claims for training and later claims for testing.

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 85.73% | 35.04% | 59.79% | 44.18% | 0.7698 |
| Random Forest | 90.11% | 48.04% | 57.23% | 52.23% | 0.7768 |

Random Forest is the saved model used by the dashboard. These metrics describe only the included synthetic test data; they are not expected real-world performance.

### Threshold comparison

| Threshold | Precision | Recall | F1-score |
|---:|---:|---:|---:|
| 0.30 | 19.50% | 70.21% | 30.53% |
| 0.40 | 33.26% | 62.55% | 43.43% |
| 0.50 | 48.04% | 57.23% | 52.23% |
| 0.60 | 67.11% | 53.83% | 59.74% |
| 0.70 | 76.29% | 53.40% | 62.83% |

A lower threshold increases recall but also creates more false positives. Threshold choice should reflect business costs and must be validated on representative real-world data before any operational use.

## Deliverables

- **Streamlit dashboard:** executive KPIs, payer and department analysis, monthly trends, model metrics, feature importance, threshold analysis, confusion matrix, and an individual claim risk demonstration.
- **SQL analysis:** KPI, denial-reason, payer, department, authorization, filing-delay, and monthly-trend queries.
- **Excel report:** multi-sheet report generated from SQL query results.
- **ML artifacts:** saved Random Forest pipeline, model comparison, feature importance, and threshold analysis.
- **Automated tests:** data-cleaning checks, denial-code consistency, SQL reconciliation, and Excel export.

## Screenshots

See [`Sample_results/`](Sample_results/) for dashboard and analysis screenshots.

## Limitations and responsible use

- Data is synthetic and contains intentionally designed denial relationships.
- Feature importance is not proof of causation.
- At the 0.50 threshold, accuracy (90.1%) is slightly below predicting every claim as paid (90.6%), so precision and recall matter more.
- Thresholds were compared on the test set; a separate validation set would be better.
- This is a portfolio demonstration, not a clinical, billing, or insurance decision system.
- Real deployment would require authorized data access, privacy and security controls, data-quality checks, monitoring, bias assessment, and domain-expert validation.

## Author

**Deepa Tigalannavar**, aspiring Data Analyst

[GitHub](https://github.com/DEEPA-coder20) | [LinkedIn](https://linkedin.com/in/deepapt)

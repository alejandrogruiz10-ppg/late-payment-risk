# Accounts receivable: late payment risk

**Business question:** Which invoices should we follow up before they fall due?

**Tools:** Python, pandas, scikit-learn

## Key findings
- 35.6% of invoices are paid late.
- Disputed invoices are late 68% of the time vs 26%.
- Using only information known on the invoice date: test AUC 0.86; following up the riskiest 30% reaches 69% of late invoices.

## Recommendation
Contact high-risk customers before the due date and resolve disputes quickly.

## Limitations
Small sample dataset (2,466 invoices, 100 customers); licence listed as unknown, so the data is not redistributed.

## How to run
1. Download the data from [Kaggle](https://www.kaggle.com/datasets/hhenry/finance-factoring-ibm-late-payment-histories) into `data/`.
2. `pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter`
3. Open `cobranza.ipynb` and run all cells.

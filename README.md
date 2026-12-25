# Who is going to pay late?

Which invoices should a collections team follow up before they are due? I looked at 2,466 invoices from IBM's sample data.

About one in three was paid late (35.6%). Disputed invoices were much worse: 68% late, compared with 26%.

I also built a simple logistic regression using only what is known when the invoice is issued. Following up the 30% it ranks as riskiest reaches 69% of the late ones (test AUC 0.86).

The data has only 100 customers and its licence is listed as unknown, so it is not included here. Download it from [Kaggle](https://www.kaggle.com/datasets/hhenry/finance-factoring-ibm-late-payment-histories), put the CSV in `data/`, and run `cobranza.ipynb` (pandas, scikit-learn, matplotlib, seaborn).

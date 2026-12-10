# Bank Marketing – Term Deposit Subscription

**Business question:** which clients should the bank call for a term deposit, minimising wasted calls (€5) and missed subscribers (€50)?

**Data:** UCI Bank Marketing, https://archive.ics.uci.edu/dataset/222/bank+marketing. Download the zip, unzip `bank.zip` and place `bank-full.csv` in `data/`.

**Install**

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Run:** open `evaluation_report.ipynb`, select the `.venv` kernel, then Restart and Run All. Figures are saved in `figures/`.

**Result:** Random Forest with class weighting, threshold 0.21, cuts the test-set cost by 49% versus calling nobody.

**Commit history** (`git log --oneline`, excerpt)

```
77c7c00 Complete Section 6 with top three customer SHAP explanations
5cc9f90 Complete threshold optimization and final model selection
7937349 Complete class imbalance comparison
bc00103 Complete classification metric suite
2b9b39c Complete project setup and business framing
```

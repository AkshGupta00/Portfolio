# Loan Default Prediction

Predicts whether a borrower will default on a loan.

## Data
`credit_risk_dataset.csv`: 32,581 records, 12 columns. Target `loan_status`: 0 = non-default, 1 = default.

## Method
1. Drop rows with missing values and the top 1% of incomes
2. Explore distributions and relationships with default
3. One-hot encode categorical features and split 80/20
4. Train Random Forest and SVM, both with balanced class weights

## Results (test set, 5,671 loans)
| Model | Accuracy | Precision (default) | Recall (default) | ROC-AUC |
|---|---|---|---|---|
| Random Forest | 93.7% | 0.97 | 0.72 | 0.937 |
| SVM | 88.5% | 0.71 | 0.75 | 0.907 |

Random Forest is the chosen model. It still misses 28% of defaulters.

## Findings
- Defaults are more common with high loan-to-income ratios and high interest rates
- Default rates fall as income rises

## Limitations
- Missing values are dropped rather than imputed
- Implausible ages and employment lengths remain in the data
- `loan_grade` and `loan_int_rate` may reflect the lender's own risk assessment
- No cross-validation or threshold tuning yet

## How to run
Place `credit_risk_dataset.csv` next to the notebook. Install pandas, matplotlib, seaborn and scikit-learn, then run all cells.

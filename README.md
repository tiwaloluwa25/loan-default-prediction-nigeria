# Loan Default Prediction: Nigerian Fintech

Predicting which borrowers are likely to default on a loan, using Python and machine learning.

## Overview
This project follows a full analysis from start to finish: data cleaning, exploratory analysis, feature engineering and a prediction model. The aim is to show how a fintech or bank in Nigeria could spot risky borrowers before approving a loan.

## Dataset
- 5,000 loan records, 14 columns
- Simulated Nigerian fintech data: Naira amounts, Nigerian states and realistic income ranges
- Contains no real customer data
- Columns include age, gender, state, employment type, monthly income, loan amount, loan term, interest rate, credit score, dependents, loan purpose, previous default and default status

## Tools
Python 3.12, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook, VS Code

## Method
1. **Cleaning:** checked for duplicates, missing values and data types, and tidied text and column names
2. **Exploration:** charts of default patterns by employment type, loan purpose, credit score and repayment burden
3. **New columns:** loan-to-income ratio, monthly repayment, repayment burden and a High Risk flag
4. **Model:** Random Forest, trained on 80% of the data and tested on the other 20%

## Key Findings
- Overall default rate: 32.7%
- Self-employed borrowers have the highest default rate of the employment types
- Medical loans have the highest default rate of the loan purposes
- Defaulters have lower credit scores than non-defaulters
- Default rate rises with repayment burden, reaching 38.2% in the heaviest group
- Customers with a credit score below 500 and a previous default (366 customers) default at 73.0%, against 29.6% for everyone else

![Default rate by repayment burden](chart_05_default_by_burden.png)

## Model Results (Random Forest)
- Accuracy: 69.1%
- Defaulter precision: 0.53 | recall: 0.57 | F1: 0.54
- The model caught 185 of the 327 actual defaulters in the test set
- Top drivers: credit score, loan-to-income ratio, interest rate

Note: about 67% of customers do not default, so a model that always said "no default" would score around 67% accuracy. Recall (how many real defaulters are caught) is the better measure here.

![Feature importance](chart_07_feature_importance.png)

## Data Limitations
- The data is simulated, not from real customers
- Some borrowers have a monthly repayment larger than their monthly income. The top 5% have repayments above 183% of income. I kept these rows and report them here
- This is a first version. With real data, tuning and more features should improve recall

## How to Run
1. Download the notebook and the CSV file into the same folder
2. Install the libraries: `pip install pandas matplotlib scikit-learn jupyter`
3. Open `loan_default_analysis.ipynb` and run the cells in order

## About
**Tiwaloluwa Ogunoye**, Data Analyst
[Portfolio](https://tiwaloluwa25.github.io) | [LinkedIn](https://linkedin.com/in/tiwaloluwa-ogunoye)

## License
This project is licensed under the MIT License. The dataset is simulated and contains no real customer data.

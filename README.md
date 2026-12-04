# Banking Transaction Data Pipeline

## Project Overview
This project processes banking transaction data using Python, PySpark, and Databricks. It focuses on data cleaning, validation, transformation, and analysis to generate useful banking transaction insights.

## Technologies Used
- Python
- PySpark
- Databricks

## Dataset
- Generated 5,000 sample banking transaction records.
- Added duplicate records, missing account IDs, and invalid transaction amounts to simulate real-world data quality issues.

## Data Processing Steps
1. Generated sample banking transaction data.
2. Created a PySpark DataFrame.
3. Identified duplicate, missing, and invalid records.
4. Removed duplicate transaction IDs.
5. Removed records with missing account IDs.
6. Filtered transactions with invalid amounts.
7. Performed account-wise, transaction-status-wise, and monthly analysis.

## Data Analysis
- Account-wise transaction summaries
- Deposit and withdrawal totals
- Transaction status analysis
- Monthly transaction summaries

## Output
The cleaned dataset and analysis results were saved in a Databricks Unity Catalog Volume.

Output folders:
- cleaned_transactions
- account_summary
- status_summary
- monthly_summary

## Project Outcome
Successfully processed 5,000 banking transaction records using PySpark and generated cleaned banking data with summary reports for further analysis.

## Tools
- Databricks Notebook
- Visual Studio Code
- GitHub
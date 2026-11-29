# Bank Loan Analysis Dashboard

Interactive Power BI dashboard analyzing loan applications, funded amounts, repayments and risk across good and bad loans.

## Overview
This project provides a summary of a bank's lending performance. It helps answer
how many loans were applied for and funded, how much has been received back,
and how loans split between good (Fully Paid, Current) and bad (Charged Off).

## Key Metrics (KPIs)
- Total Loan Applications
- Total Funded Amount
- Total Amount Received
- Average Interest Rate
- Average DTI (Debt-to-Income)

Each KPI shows the MTD value and the MoM change.

## Good vs Bad Loans
- Good Loan % with applications, funded amount and amount received
- Bad Loan % with applications, funded amount and amount received

## Loan Status Summary
Table by loan status (Fully Paid, Current, Charged Off) showing applications,
funded amount, amount received, MTD figures, average interest rate and average DTI.

## Pages
- Summary
- Overview
- Details

## Filters
Purpose, Grade and State.

## Tools Used
- Power BI Desktop
- DAX (KPIs, MTD, MoM, good vs bad loan measures)
- Power Query (data cleaning and transformation)
- Data modeling

## Project Structure
- data/ : source dataset
- report/ : .pbix file
- screenshots/ : dashboard images
- README.md


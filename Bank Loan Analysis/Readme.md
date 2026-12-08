# Bank Loan Analysis Dashboard | SQL, Power BI, DAX

A 3-page Power BI report that tracks a bank's loan portfolio: how many loans were applied for, how much was funded and collected, and how risky the portfolio is, by splitting loans into good and bad and breaking them down by state, term, purpose, employment length and home ownership.

**Tools:** SQL · Power BI Desktop · DAX · Data Modelling
**Period covered:** Loans issued 01 Jan 2021 – 12 Dec 2021

---

## Key Insights

- The bank received **38.6K loan applications** and funded **$435.8M**, with **$473.1M** collected, at an average interest rate of **12.0%** and an average DTI of **13.3%**.
- **86.2%** of loans are good loans (Fully Paid or Current) and **13.8%** are bad loans (Charged Off).
- Good loans have returned about **118%** of the amount funded, while bad loans have recovered only about **57%** ($37.3M received on $65.5M funded).
- **60-month loans are riskier:** about **22%** of them are charged off, compared with about **11%** of 36-month loans, and their interest rates are higher (14.5%–15.8% vs 10.9%–12.4%).
- Loan applications and collections grew steadily through the year, with monthly amount received rising from **$27.6M in January to $58.1M in December**.
- **Debt consolidation** is the largest purpose, bringing in about **54%** of the amount received, followed by credit card and home improvement loans.
- Borrowers with **10+ years of employment** contribute the most, and **mortgage** and **rent** holders account for most of the amount received.

---

## Report Preview

| Data Model | Summary |
|:---:|:---:|
| ![Data Model](Data%20Model.png) | ![Summary](Summary.png) |

| Overview | Details |
|:---:|:---:|
| ![Overview](Overview%20.png) | ![Details](Details.png) |

---

## 1. Business Problem

A bank needs a clear view of its loan portfolio to answer questions like:

- How many loans were applied for, and how much was funded and received?
- How are applications, funding and collections changing month to month?
- What share of loans are good, and how much risk comes from bad loans?
- Which states, loan terms, purposes and borrower groups bring in the most business, and which carry the most risk?

This report turns 38,576 loan records into an interactive dashboard that answers these questions.

---

## 2. Dataset & Data Model

| Table | Description | Rows |
|---|---|---|
| `bank_loan_data` | Loan-level data: loan ID, member ID, issue date, state, loan status, term, grade, sub grade, purpose, employment length, employer title, home ownership, application type, annual income, loan amount, interest rate, instalment, DTI, total payment received, payment dates | 38,576 |
| `Date Table` | Calendar table related to the loan issue date, used for MTD and MoM calculations | – |
| `Select Measure` | Field parameter table that lets users switch the Overview charts between Amount Received, Funded Amount and Loan Applications | 3 |

**Relationship:** `Date Table` → `bank_loan_data` (one-to-many, on the issue date). The `Select Measure` table is a field parameter and has no relationship. A calculated column, `Good Vs Bad Loan`, groups the loan status into Good and Bad.

![Data Model](Data%20Model.png)

**Loan classification**

- **Good loans:** Fully Paid and Current
- **Bad loans:** Charged Off

---

## 3. Report Pages

### 3.1 Summary

**What this page is for:** This is the main page and gives a quick health check of the loan portfolio. The cards at the top show the headline numbers (applications, funded amount, amount received, interest rate and DTI) with month-to-date (MTD) and month-over-month (MoM) comparison. Below them, the page separates good loans from bad loans so the risk is visible at a glance. The table at the bottom breaks everything down by loan status and term. Use the filters on the right to look at a particular state, purpose, term or home ownership group.

**Key visuals**
- KPI cards with MTD and MoM: Total Loan Applications, Total Funded Amount, Total Amount Received, Average Interest Rate, Average DTI
- Good Loan vs Bad Loan split with applications, funded amount and amount received
- Loan Status and Term summary table
- Slicers: Issue Date, Address State, Loan Status, Term, Purpose, Home Ownership

![Summary](Summary.png)

### 3.2 Overview

**What this page is for:** This page shows where the loan business comes from and how it changes over time. It looks at the monthly trend, the split between 36-month and 60-month loans, and the amount by state, employment length, home ownership and loan purpose. A "Select Measure" switch lets the user change every chart between Total Amount Received, Total Funded Amount and Total Loan Applications without opening a new page. It helps answer questions like "Which states and purposes bring in the most money?" and "Is the business growing?"

**Key visuals**
- Monthly trend of the selected measure
- Split by loan term (36 vs 60 months)
- Map by state
- Breakdown by employment length, home ownership and loan purpose
- Select Measure switch (Amount Received, Funded Amount, Loan Applications)
- Slicers: Issue Date, Loan Status, Term, Purpose

![Overview](Overview%20.png)

### 3.3 Details

**What this page is for:** This page is the loan-level view behind the numbers. It lists every loan with its issue date, status, state, application type, term, grade, purpose, employment length, employer, home ownership and instalment, so users can check the individual records that make up the totals on the other pages. The slicers narrow the list to a specific group, such as all Charged Off loans in a state for one purpose. It is useful for audits, validation and finding patterns in risky loans.

**Key visuals**
- Loan-level table with all key borrower and loan fields
- Slicers: Issue Date, Address State, Loan Status, Term, Purpose, Home Ownership

![Details](Details.png)

---

## 4. Key DAX Measures

```DAX
Total Loan Applications = COUNT(bank_loan_data[id])

Total Funded Amount = SUM(bank_loan_data[loan_amount])

Total Amount Received = SUM(bank_loan_data[total_payment])

Avg Interest Rate = AVERAGE(bank_loan_data[int_rate])

Avg DTI = AVERAGE(bank_loan_data[dti])

MTD Funded Amount =
TOTALMTD([Total Funded Amount], 'Date Table'[Date])

PMTD Funded Amount =
CALCULATE([MTD Funded Amount], DATEADD('Date Table'[Date], -1, MONTH))

MoM Funded Amount =
DIVIDE([MTD Funded Amount] - [PMTD Funded Amount], [PMTD Funded Amount])

Good Loan Applications =
CALCULATE([Total Loan Applications],
    bank_loan_data[loan_status] IN {"Fully Paid", "Current"})

Good Loan % = DIVIDE([Good Loan Applications], [Total Loan Applications])

Bad Loan Applications =
CALCULATE([Total Loan Applications], bank_loan_data[loan_status] = "Charged Off")

Bad Loan % = DIVIDE([Bad Loan Applications], [Total Loan Applications])
```

---

## 5. SQL Analysis

SQL was used to calculate the KPIs and validate the numbers before building the report.

```SQL
-- Overall KPIs
SELECT
    COUNT(id)            AS total_loan_applications,
    SUM(loan_amount)     AS total_funded_amount,
    SUM(total_payment)   AS total_amount_received,
    AVG(int_rate) * 100  AS avg_interest_rate,
    AVG(dti) * 100       AS avg_dti
FROM bank_loan_data;

-- Good vs bad loan split
SELECT
    CASE WHEN loan_status IN ('Fully Paid', 'Current')
         THEN 'Good Loan' ELSE 'Bad Loan' END AS loan_type,
    COUNT(id)          AS applications,
    SUM(loan_amount)   AS funded_amount,
    SUM(total_payment) AS amount_received
FROM bank_loan_data
GROUP BY CASE WHEN loan_status IN ('Fully Paid', 'Current')
              THEN 'Good Loan' ELSE 'Bad Loan' END;
```

---

## 6. Features

- Page navigation buttons for easy movement between pages
- KPI cards with MTD and MoM comparison
- Good vs bad loan analysis for lending risk
- "Select Measure" switch to change charts between amount received, funded amount and applications
- Map, trend, donut and bar visuals with slicers on every page
- Loan-level details table for validation

---

## 7. Skills Demonstrated

- Writing SQL for KPIs, aggregations and validation
- Writing DAX for MTD, MoM and conditional measures
- Data modelling with a fact table, a Date table and a field parameter
- Dashboard design and storytelling for business users
- Lending risk analysis (good vs bad loans)


## 10. Author

**[Bhakti N Kulkarni]**
Power BI / BI Developer
LinkedIn: [[your-linkedin-url](https://www.linkedin.com/in/bhakti-kulkarni-5aab201b7/)] · GitHub: [kbhakti2305](https://github.com/kbhakti2305)

# Retail Sales Performance Dashboard | Power BI

An end-to-end, 5-page Power BI report that tracks sales, profitability, store performance, product performance and budget achievement for a multi-store sports retail business across India.

**Tools:** Power BI Desktop · DAX · Power Query · Data Modelling (Star Schema) · Excel
**Period covered:** 01 Jan 2025 – 15 Sep 2026

---

## Report Preview

| Sales & Profitability Overview | Actuals By Month |
|:---:|:---:|
| ![Sales & Profitability Overview](Sales%20%26%20Profitability%20Overview.png) | ![Actuals By Month](Actuals%20By%20Month.png) |

| Actual Vs Budget | Stores Overview |
|:---:|:---:|
| ![Actual Vs Budget](Actual%20Vs%20Budget.png) | ![Stores Overview](Stores%20Overview.png) |

| Products Overview | Data Model |
|:---:|:---:|
| ![Products Overview](Products%20Overview.png) | ![Data Model](Data%20Model%20%28Semantic%20Model%29.png) |

---

## 1. Business Problem

A retail business with 30 stores across 5 regions needs one place to answer questions like:

- How are sales and profit performing compared with last year?
- Which sports, products, stores and regions drive the revenue and margin?
- Are we meeting our budget, and where are the biggest gaps?
- Which stores are growing or declining month over month?

This report turns 84,000 sales transactions into an interactive dashboard that answers these questions.

---

## 2. Dataset & Data Model

| Table | Description | Rows |
|---|---|---|
| `sales` | Transaction lines: date, product, store, channel, payment method, quantity, discount, net sales, COGS, gross profit, returns | 84,000 |
| `products` | Product name, sport, product type, brand label, tier, colour, list price, unit cost | 240 |
| `store` | Store name, city, state, region, store format, floor area | 30 |
| `Date Table` | Custom calendar table (year, month, month number) | – |
| `Budget` | Monthly net sales budget by Region and Sport (2025 and 2026) | 1,200 |
| `Region` | Dimension table used to filter actuals and budget together | 5 |

**Relationships (star schema)**

- `Date Table` → `sales` and `Date Table` → `Budget` (one-to-many)
- `store` → `sales` and `products` → `sales` (one-to-many)
- `Region` → `store` and `Region` → `Budget` (one-to-many), so one Region slicer filters both actuals and budget

![Data Model](Data%20Model%20%28Semantic%20Model%29.png)

> **Note:** The data and the budget are simulated for portfolio purposes. The budget was created by applying growth targets to prior-year sales, so the numbers do not represent a real company.

---

## 3. Report Pages

### 3.1 Sales & Profitability Overview
High-level view of business health.

- YTD KPI cards with previous-year (PYTD) and YoY comparison: Net Sales, Gross Profit, Gross Margin %, Units Sold, Orders, AOV
- Net Sales trend by year and month
- Net Sales and Gross Profit by Sport
- Top 5 products by Gross Profit
- Net Sales YTD share by Region
- Store-wise sales and profit table

![Sales & Profitability Overview](Sales%20%26%20Profitability%20Overview.png)

### 3.2 Actuals By Month
Month-over-month store performance for the selected year.

- Net Sales, Previous Month Net Sales, Difference and % Change for every month
- Dynamic row dimension (Product, Sport, Region, State or Store) switched with a **field parameter**
- Slicers: Year, Date range, Product, Store, Region

![Actuals By Month](Actuals%20By%20Month.png)

### 3.3 Actual Vs Budget
Budget achievement analysis by Region, Year and Month.

- Net Sales vs Budget, Variance and Variance % for each region
- Year → Month drill-down in a matrix
- Variance = Actual − Budget (positive means above budget)

![Actual Vs Budget](Actual%20Vs%20Budget.png)

### 3.4 Stores Overview
Where the business performs best.

- Store performance table: Orders, Units, Net Sales, Gross Profit, Gross Margin %
- Net Sales by State (map)
- Net Sales and Gross Profit by Store Format (Standard vs Large Format)
- Top 5 stores by Net Sales (treemap)
- Slicers: Year, Date, Region, State, Store, City

![Stores Overview](Stores%20Overview.png)

### 3.5 Products Overview
Which products and tiers generate sales and profit.

- Product performance table: Orders, Units, Net Sales, Gross Profit, Gross Margin
- Net Sales and Gross Profit by Product Tier (Performance, Active, Essential)
- Top 5 products by Net Sales
- Slicers: Year, Date, Product Name, Product Type, Sport, Brand Label

![Products Overview](Products%20Overview.png)

---

## 4. Key Insights

- The business generated about **₹121M net sales** with a **~39% gross margin** over the period.
- YTD net sales are up **24%** on the same period last year, with margin improving slightly.
- **Hiking** is the largest sport by sales, followed by Badminton and Cricket.
- **South** is the largest region (about 32% of YTD sales); **Central** is the smallest (about 5%).
- Sales are spread evenly across the top stores (Bengaluru, New Delhi, Mumbai, Kolkata and Pune), each contributing about ₹7.7M–₹8.2M.
- **Standard-format** stores contribute most of the sales (₹73M vs ₹48M for Large Format), while margins are similar across formats.
- **Performance-tier** products generate the highest sales and gross profit, ahead of Active and Essential tiers.

---

## 5. Key DAX Measures

```DAX
Net Sales = SUM(sales[Net_Sales_INR])

Gross Margin % = DIVIDE(SUM(sales[Gross_Profit_INR]), [Net Sales])

Net Sales YTD = TOTALYTD([Net Sales], 'Date Table'[Date])

Net Sales PYTD =
CALCULATE([Net Sales YTD], SAMEPERIODLASTYEAR('Date Table'[Date]))

YoY % = DIVIDE([Net Sales YTD] - [Net Sales PYTD], [Net Sales PYTD])

Budget = SUM(Budget[Budget_Net_Sales_INR])

Variance = [Net Sales] - [Budget]

Variance % = DIVIDE([Variance], [Budget])

Previous Month Net Sales =
CALCULATE([Net Sales], DATEADD('Date Table'[Date], -1, MONTH))

MoM % Change =
DIVIDE([Net Sales] - [Previous Month Net Sales], [Previous Month Net Sales])
```

---

## 6. Features

- Page navigation buttons for easy movement between pages
- Consistent layout, theme and filter panels across all pages
- Time intelligence: YTD, PYTD, YoY, month-over-month
- Field parameter for dynamic dimension switching
- Date range, Region, Store, Product and Sport slicers
- Matrix with Year → Month drill-down
- Conditional formatting and data bars for quick reading

---

## 7. Skills Demonstrated

- Data modelling with a star schema and a shared dimension (Region)
- Writing DAX for time intelligence, variance analysis and ranking
- Data cleaning and transformation in Power Query
- Dashboard design and storytelling for business users
- Budget vs actual analysis

---

## 8. Repository Structure

```
Retail Performance Dashboard/
├── Sales & Profitability Overview.png
├── Actuals By Month.png
├── Actual Vs Budget.png
├── Stores Overview.png
├── Products Overview.png
├── Data Model (Semantic Model).png
└── README.md
```

---

## 9. How to Use

1. Download the `.pbix` file and the data files (if shared).
2. Open the report in Power BI Desktop.
3. If prompted, update the data source paths to the location of the Excel files (Transform data → Data source settings).
4. Click **Refresh**.

---

## 10. Author

**[Your Name]**
Power BI / BI Developer
LinkedIn: [your-linkedin-url] · GitHub: [kbhakti2305](https://github.com/kbhakti2305)

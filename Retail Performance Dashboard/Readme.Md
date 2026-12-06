# Retail Sales Performance Dashboard | Power BI

An end-to-end, 5-page Power BI report that tracks sales, profitability, store performance, product performance and budget achievement for a multi-store sports retail business across India.

**Tools:** Power BI Desktop · DAX · Power Query · Data Modelling (Star Schema) · Excel
**Period covered:** 01 Jan 2025 – 15 Sep 2026

---

## Key Insights

- The business generated about **₹121M net sales** with a **~39% gross margin** over the period.
- YTD net sales are up **24%** on the same period last year, with margin improving slightly.
- **Hiking** is the largest sport by sales, followed by Badminton and Cricket.
- **South** is the largest region (about 32% of YTD sales); **Central** is the smallest (about 5%).
- Sales are spread evenly across the top stores (Bengaluru, New Delhi, Mumbai, Kolkata and Pune), each contributing about ₹7.7M–₹8.2M.
- **Standard-format** stores contribute most of the sales (₹73M vs ₹48M for Large Format), while margins are similar across formats.
- **Performance-tier** products generate the highest sales and gross profit, ahead of Active and Essential tiers.

---

## Report Preview

| Data Model | Sales & Profitability Overview |
|:---:|:---:|
| ![Data Model](Data%20Model%20%28Semantic%20Model%29.png) | ![Sales & Profitability Overview](Sales%20%26%20Profitability%20Overview.png) |

| Actuals By Month | Actual Vs Budget |
|:---:|:---:|
| ![Actuals By Month](Actuals%20By%20Month.png) | ![Actual Vs Budget](Actual%20Vs%20Budget.png) |

| Stores Overview | Products Overview |
|:---:|:---:|
| ![Stores Overview](Stores%20Overview.png) | ![Products Overview](Products%20Overview.png) |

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

**What this page is for:** This is the main page of the report and gives a quick health check of the business. It answers three simple questions: how much did we sell, how much profit did we make, and how does this compare with the same period last year? The cards at the top show the headline numbers with last-year comparison, and the charts below show which months, sports, products, regions and stores contribute the most. Use the filters on the left to look at a specific year, date range, product or store.

**Key visuals**
- YTD KPI cards with previous-year (PYTD) and YoY comparison: Net Sales, Gross Profit, Gross Margin %, Units Sold, Orders, AOV
- Net Sales trend by year and month
- Net Sales and Gross Profit by Sport
- Top 5 products by Gross Profit
- Net Sales YTD share by Region
- Store-wise sales and profit table

![Sales & Profitability Overview](Sales%20%26%20Profitability%20Overview.png)

### 3.2 Actuals By Month

**What this page is for:** This page is used to track how sales move from one month to the next. For each store, it shows the month's Net Sales next to the previous month's sales, the difference in rupees and the % change. This makes it easy to spot which stores are growing and which are falling behind. With the field parameter, the same table can be switched to show Product, Sport, Region or State instead of Store, so users can analyse the data in different ways without opening another report. It is useful for monthly review meetings.

**Key visuals**
- Month-wise matrix: Net Sales, Previous Month Net Sales, Difference and % Change
- Dynamic row dimension (Product, Sport, Region, State or Store) switched with a **field parameter**
- Slicers: Year, Date range, Product, Store, Region

![Actuals By Month](Actuals%20By%20Month.png)

### 3.3 Actual Vs Budget

**What this page is for:** This page checks whether the business is meeting its sales targets. For each region, it compares actual Net Sales with the budget, month by month and year by year, and shows the Variance (Actual − Budget) and Variance %. A positive variance means sales beat the budget, and a negative one means a shortfall. Managers can use it to see which regions and months are ahead of or behind target, and where to focus. The budget in this project is simulated.

**Key visuals**
- Net Sales vs Budget, Variance and Variance % for each region
- Year → Month drill-down in a matrix
- Slicers: Year, Date range, Region
- KPI cards: Net Sales, Budget, Variance, Variance %

![Actual Vs Budget](Actual%20Vs%20Budget.png)

### 3.4 Stores Overview

**What this page is for:** This page shows how each of the 30 stores is performing. It compares stores on orders, units sold, Net Sales, Gross Profit and margin, so it is easy to see which stores are strong and which need attention. The map shows where sales come from by state, the treemap highlights the top 5 stores, and the format chart compares Standard and Large Format stores. It helps answer questions like "Which city sells the most?" and "Do bigger stores perform better?"

**Key visuals**
- Store performance table: Orders, Units, Net Sales, Gross Profit, Gross Margin %
- Net Sales by State (map)
- Net Sales and Gross Profit by Store Format (Standard vs Large Format)
- Top 5 stores by Net Sales (treemap)
- Slicers: Year, Date, Region, State, Store, City

![Stores Overview](Stores%20Overview.png)

### 3.5 Products Overview

**What this page is for:** This page focuses on what the business sells. It lists all 240 products with their orders, units sold, Net Sales, Gross Profit and margin, so best sellers and high-margin products are easy to find. Users can filter by sport, product type, brand or product name. The tier chart compares Performance, Active and Essential products, and the top 5 chart shows the products that sell the most. It helps decide which products to promote and which to review.

**Key visuals**
- Product performance table: Orders, Units, Net Sales, Gross Profit, Gross Margin
- Net Sales and Gross Profit by Product Tier (Performance, Active, Essential)
- Top 5 products by Net Sales
- Slicers: Year, Date, Product Name, Product Type, Sport, Brand Label

![Products Overview](Products%20Overview.png)

---

## 4. Key DAX Measures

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

## 5. Features

- Page navigation buttons for easy movement between pages
- Consistent layout, theme and filter panels across all pages
- Time intelligence: YTD, PYTD, YoY, month-over-month
- Field parameter for dynamic dimension switching
- Date range, Region, Store, Product and Sport slicers
- Matrix with Year → Month drill-down
- Conditional formatting and data bars for quick reading

---

## 6. Skills Demonstrated

- Data modelling with a star schema and a shared dimension (Region)
- Writing DAX for time intelligence, variance analysis and ranking
- Data cleaning and transformation in Power Query
- Dashboard design and storytelling for business users
- Budget vs actual analysis

---

## 7. Repository Structure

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

## 9. Author

**[Bhakti N Kulkarni]**
Power BI / BI Developer
LinkedIn: [https://www.linkedin.com/in/bhakti-kulkarni-5aab201b7/] · GitHub: [kbhakti2305](https://github.com/kbhakti2305)

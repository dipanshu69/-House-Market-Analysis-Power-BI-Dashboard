# 🏠 House Market Analysis — Power BI Dashboard

> **End-to-end Business Intelligence project** analyzing Danish housing market trends across regions, house types, and sales categories — powered by Google BigQuery, Microsoft SQL Server, and Power BI.

---

## 📸 Dashboard Preview

### Sales Performance
![Sales Performance](./screenshots/sales_performance.png)

### House Market Overview
![House Market Overview](./screenshots/house_market_overview.png)

### House Type Analysis
![House Type Analysis](./screenshots/house_type_analysis.png)

---

## 📌 Project Overview

This project delivers a multi-page interactive Power BI report that enables stakeholders to explore housing market performance across Danish regions. It covers sales trends, price comparisons, regional breakdowns, and economic indicators like inflation, interest rates, and yield — with full drill-down capability via slicers.

---

## 🎯 Business Questions Answered

- Which region generates the highest total purchase price?
- How does offer price compare to actual purchase price across house types?
- What is the Year-over-Year (YOY) sales growth by sales type?
- How do inflation, interest rates, and yield vary across house types?
- Which buyer age group most influences a decrease in purchase price?
- What are the average SQM and SQM price by house type?
- How has median sales price changed by region over time?

---

## 📊 Dashboard Pages

### 1. Sales Performance
- **Total YTD Sales table** — Year, Quarter, Month, Day breakdown with running totals
- **Average Price SQM by Region** — Donut chart (Zealand 35.6%, Jutland 23.06%, Fyn & Islands 23.25%, Bornholm 18.1%)
- **Sales by Region** — Horizontal bar chart (Zealand 95bn, Jutland 81bn, Fyn & Islands 15bn, Bornholm 1bn)
- **Offer to SQM Ratio by Sales Type** — Comparing regular sale, other sale, family sale, auction
- **Key Influencers visual** — AI-powered insight: Age 16–45 decreases purchase price by 512.9K

### 2. House Market Overview
- **Median Sales Price Change by Region** — Jutland leads positive change; Bornholm negative
- **KPI Cards** — Units Sold (Last Year & Quarter): **77 units**, **14bn** total value
- **Offer Price vs Purchase Price Scatter Plot** — Strong linear correlation up to 40M
- **YOY Sales Growth by Sales Type** — Auction (+0.29), Regular Sale (−0.21), Other Sale (−0.21), Family Sale (−0.75)

### 3. House Type Analysis *(with interactive slicers)*
- **Slicers** — City, Area, Sales Type, Region (fully interactive)
- **Avg Offer Price / Purchase Price by House Type** — Villa (1.88M), Apartment (1.80M), Townhouse (1.06M)
- **Avg Inflation / Interest / Yield by House Type** — Apartment leads yield at 7.7
- **Avg SQM / SQM Price by House Type** — Apartment (74 SQM, 24.3K/SQM), Villa (172 SQM, 10.6K/SQM)

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Data Source | Google BigQuery |
| Database | Microsoft SQL Server |
| ETL & Cleaning | Power Query Editor |
| Data Modeling | Power BI Desktop |
| DAX Calculations | Power BI DAX |
| Publishing | Power BI Service (Workspace) |

---

## 🧮 DAX Measures Used

```DAX
-- YOY Sales Growth
YOY Sales Growth = 
IF(
    CALCULATE(SUM(Sales[purchase_price]), YEAR(Sales[date]) = MAX(YEAR(Sales[date])) - 1) = BLANK(), 
    BLANK(),
    DIVIDE(
        SUM(Sales[purchase_price]) - CALCULATE(SUM(Sales[purchase_price]), YEAR(Sales[date]) = MAX(YEAR(Sales[date])) - 1),
        CALCULATE(SUM(Sales[purchase_price]), YEAR(Sales[date]) = MAX(YEAR(Sales[date])) - 1)
    )
)

-- Total YTD Sales
Total YTD Sales = TOTALYTD(SUM(Sales[purchase_price]), Sales[date])

-- Units Sold (Last Year & Quarter)
Units Sold LY&Q = 
CALCULATE(
    DISTINCTCOUNT(Sales[sale_id]),
    YEAR(Sales[date]) = MAX(YEAR(Sales[date])) - 1,
    QUARTER(Sales[date]) = MAX(QUARTER(Sales[date]))
)

-- Median Sales Price Change by Region
Median Price Change = 
MEDIANX(
    VALUES(Sales[region]),
    DIVIDE(
        SUM(Sales[purchase_price]) - CALCULATE(SUM(Sales[purchase_price]), SAMEPERIODLASTYEAR(Sales[date])),
        CALCULATE(SUM(Sales[purchase_price]), SAMEPERIODLASTYEAR(Sales[date]))
    )
)

-- Last 12 Month Sales
Last 12M Sales = 
CALCULATE(
    SUM(Sales[purchase_price]),
    DATESINPERIOD(Sales[date], MAX(Sales[date]), -12, MONTH)
)

-- Sales by Region (excluding region filter)
Sales by Region = 
CALCULATE(SUM(Sales[purchase_price]), ALLEXCEPT(Sales, Sales[region]))
```

---

## 🔄 Data Pipeline

```
Google BigQuery  →  SQL Transformations  →  Power Query (Cleaning)  →  Power BI Data Model  →  DAX Measures  →  Dashboard  →  Power BI Service
```

---

## 📐 Data Transformations

- Connected **Google BigQuery** to Power BI via native connector
- Used **SQL in BigQuery** for initial data understanding and transformations
- Cleaned and shaped data in **Power Query Editor** (null handling, data types, column renaming)
- Added **Age column** derived from buyer birth year for Key Influencers visual
- Added **Offer Price column** for scatter plot and comparison charts
- Loaded transformed data into **Microsoft SQL Server** as intermediate layer

---

## 📂 Project Structure

```
House_Market_Analysis/

├── 📁 screenshots/
│   ├── sales_performance.png
│   ├── house_market_overview.png
│   └── house_type_analysis.png
│
├── 📄 House_Market_Analysis.pbix         # Power BI report file
└── 📄 README.md
```

---

## 🔑 Key Insights

- **Zealand** dominates with **35.6%** of average SQM price share and **95bn** in total sales
- **Auction** is the only sales type with **positive YOY growth (+29%)** while family sales dropped **−75%**
- **Apartments** yield the highest price per SQM at **24.3K** despite smaller size (74 SQM)
- Buyers aged **16–45** are associated with a **512.9K decrease** in purchase price
- Strong **linear correlation** between offer price and purchase price — minimal negotiation gap at higher values

---

## 🚀 How to Run

1. Clone this repository
2. Open `House_Market_Analysis.pbix` in **Power BI Desktop**
3. Update the **BigQuery** connection credentials in `Transform Data > Data Source Settings`
4. Refresh the data
5. Publish to **Power BI Service** via `Home > Publish`

---

## 👤 Author

**Dipanshu Patil** — MIS Analyst · Data Analyst · Data Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deepanshu-patil-b5a1b02a1/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/dipanshu69)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:deepanshu.patil69@gmail.com)

---

*Tools: Power BI · Google BigQuery · Microsoft SQL Server · DAX · Power Query*

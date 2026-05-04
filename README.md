# 🛒 Blinkit Grocery Sales Analysis (Python + SQL + Power BI)

> End-to-end sales analysis of Blinkit's grocery outlet data — tracking $1.20M in revenue across 8,500+ items, outlet tiers, sizes, and product categories using Python, SQL, and Power BI.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Data Cleaning](#-data-cleaning)
- [SQL Analysis](#-sql-analysis)
- [Python EDA](#-python-eda)
- [Key Findings](#-key-findings)
- [Power BI Dashboard](#-power-bi-dashboard)
- [How to Run This Project](#-how-to-run-this-project)
- [Repository Structure](#-repository-structure)
- [About the Author](#-about-the-author)

---

## 📌 Project Overview

Blinkit (formerly Grofers) is one of India's leading instant grocery delivery platforms. This project conducts a comprehensive analysis of Blinkit's sales performance, customer satisfaction, and inventory distribution across outlet types, locations, and product categories.

The goal is to identify key revenue drivers, underperforming categories, and actionable opportunities for optimization — delivered through 4 KPIs, 7 chart types, and an interactive Power BI dashboard.

This project demonstrates an end-to-end BI workflow: **Excel → Python → SQL → Power BI**, mirroring how a real BI Analyst would handle a retail analytics brief.

---

## ❓ Business Questions

1. What is the total revenue, average sales, item count, and average customer rating?
2. How does fat content (Low Fat vs Regular) impact total sales across outlet tiers?
3. Which product categories generate the most revenue?
4. How do outlet size and location tier affect sales performance?
5. Which outlet type drives the most revenue and has the best ratings?
6. How has sales performance changed across outlet establishment years?

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| **File** | `Blinkit Grocery Data.xlsx` |
| **Items** | 8,523 records |
| **Outlet Types** | Supermarket Type 1/2/3, Grocery Store |
| **Location Tiers** | Tier 1, Tier 2, Tier 3 |
| **Outlet Sizes** | Small, Medium, High |
| **Period** | 2012 – 2022 |

### Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `Item_Fat_Content` | VARCHAR | Low Fat or Regular |
| `Item_Identifier` | VARCHAR | Unique product code |
| `Item_Type` | VARCHAR | Product category (Fruits, Snacks, Dairy etc.) |
| `Item_Visibility` | DECIMAL | % shelf visibility of item in outlet |
| `Item_Weight` | DECIMAL | Weight of the product |
| `Outlet_Establishment_Year` | INT | Year outlet was established |
| `Outlet_Identifier` | VARCHAR | Unique outlet code |
| `Outlet_Location_Type` | VARCHAR | Tier 1 / Tier 2 / Tier 3 city |
| `Outlet_Size` | VARCHAR | Small / Medium / High |
| `Outlet_Type` | VARCHAR | Supermarket Type 1/2/3 or Grocery Store |
| `Sales` | DECIMAL | Item sales value |
| `Rating` | DECIMAL | Customer rating for the item |

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3.x** | Data cleaning, KPI calculation, EDA |
| **Pandas & NumPy** | Data wrangling and aggregation |
| **Matplotlib & Seaborn** | EDA visualisations |
| **SQL (MySQL)** | Data storage, KPI extraction, granular queries |
| **Power BI** | Interactive dashboard |
| **Excel** | Raw data source and initial exploration |

---

## 🔄 Project Workflow

```
Raw Excel (Blinkit Grocery Data.xlsx)
        │
        ▼
1. Initial Exploration (Excel)    ← Review structure, spot issues
        │
        ▼
2. Data Cleaning (Python)         ← Standardize fat content labels, handle nulls
        │
        ▼
3. Load to MySQL (SQL)            ← Create BLINKIT table, import cleaned data
        │
        ▼
4. KPI Extraction (SQL)           ← Total Sales, Avg Sales, Item Count, Avg Rating
        │
        ▼
5. Granular Analysis (SQL)        ← By fat content, item type, outlet, location, size
        │
        ▼
6. EDA & Visualisations (Python)  ← 6 charts: pie, bar, stacked, line, scatter
        │
        ▼
7. Power BI Dashboard             ← 7 visuals, 3 slicers, 4 KPI cards
```

---

## 🧹 Data Cleaning

Performed in [`notebook/Blinkit Analysis.ipynb`](notebook/Blinkit%20Analysis.ipynb).

**Key issue — `Item_Fat_Content` had 5 inconsistent values:**

```python
# Before cleaning
['Low Fat', 'Regular', 'LF', 'low fat', 'reg']

# Fix
df['Item_Fat_Content'] = df['Item_Fat_Content'].replace({
    'LF'      : 'Low Fat',
    'low fat' : 'Low Fat',
    'reg'     : 'Regular'
})

# After cleaning
['Low Fat', 'Regular']
```

Same standardization also applied in SQL:

```sql
UPDATE BLINKIT
SET Item_Fat_Content =
    CASE
        WHEN Item_Fat_Content IN ('LF', 'low fat') THEN 'Low Fat'
        WHEN Item_Fat_Content = 'reg'              THEN 'Regular'
        ELSE Item_Fat_Content
    END;
```

---

## 🗄 SQL Analysis

All queries in [`sql/blinkit_analysis.sql`](sql/blinkit_analysis.sql).

### KPIs

```sql
-- Total Sales
SELECT CAST(SUM(Sales)/1000000 AS DECIMAL(10,2)) AS Total_Sales_Millions FROM BLINKIT;
-- Result: $1.20M

-- Average Sales
SELECT CAST(AVG(Sales) AS DECIMAL(10,0)) AS Average_Sales FROM BLINKIT;
-- Result: $141

-- Number of Items
SELECT COUNT(*) AS Number_Of_Items FROM BLINKIT;
-- Result: 8,523

-- Average Rating
SELECT CAST(AVG(Rating) AS DECIMAL(10,2)) AS Average_Rating FROM BLINKIT;
-- Result: 3.9
```

---

### Sales by Fat Content
```sql
SELECT Item_Fat_Content,
       CAST(SUM(Sales) AS DECIMAL(10,2)) AS Total_Sales
FROM BLINKIT
GROUP BY Item_Fat_Content;
```
> 📌 Low Fat ($776K) outsells Regular ($425K) by nearly 2:1.

---

### Sales by Item Type
```sql
SELECT Item_Type,
       CAST(SUM(Sales) AS DECIMAL(10,2)) AS Total_Sales
FROM BLINKIT
GROUP BY Item_Type
ORDER BY Total_Sales DESC;
```
> 📌 Fruits & Vegetables and Snack Foods lead at $0.18M each.

---

### Sales % by Outlet Size (Window Function)
```sql
SELECT Outlet_Size,
       CAST(SUM(Sales) AS DECIMAL(10,2)) AS Total_Sales,
       CAST((SUM(Sales) * 100.0 / SUM(SUM(Sales)) OVER()) AS DECIMAL(10,2)) AS Sales_Percentage
FROM BLINKIT
GROUP BY Outlet_Size
ORDER BY Total_Sales DESC;
```
> 📌 Medium outlets lead with $507.90K (42.27%), followed by Small at $444.79K.

---

### All Metrics by Outlet Type
```sql
SELECT Outlet_Type,
       CAST(SUM(Sales) AS DECIMAL(10,2))                                      AS Total_Sales,
       CAST((SUM(Sales)*100.0 / SUM(SUM(Sales)) OVER()) AS DECIMAL(10,2))     AS Sales_Percentage,
       CAST(AVG(Sales) AS DECIMAL(10,1))                                       AS Avg_Sales,
       COUNT(*)                                                                 AS No_Of_Items,
       CAST(AVG(Rating) AS DECIMAL(10,2))                                      AS Avg_Rating
FROM BLINKIT
GROUP BY Outlet_Type
ORDER BY Total_Sales DESC;
```
> 📌 Supermarket Type 1 dominates with $787.55K (65.6% of total revenue) and 5,577 items.

---

## 📊 Python EDA

6 visualisations produced in [`notebook/Blinkit Analysis.ipynb`](notebook/Blinkit%20Analysis.ipynb):

| Chart | Type | Insight |
|-------|------|---------|
| Sales by Fat Content | Pie chart | Low Fat = 64.6% of total sales |
| Sales by Item Type | Bar chart | Top 2: Fruits & Snack Foods at $0.18M each |
| Fat Content by Outlet Tier | Stacked bar | Tier 3 leads in both Low Fat and Regular sales |
| Sales by Establishment Year | Line chart | Peak at 2018 ($205K), steady from 2015–2022 |
| Sales by Outlet Size | Pie chart | Medium outlets = largest share |
| Sales by Outlet Location | Horizontal bar | Tier 3 > Tier 2 > Tier 1 |

---

## 💡 Key Findings

- 💰 **Total revenue: $1.20M** across 8,523 items with an average sale of $141
- 🥗 **Low Fat items** ($776K) outsell Regular ($425K) — health-conscious purchasing is dominant
- 🍎 **Fruits & Vegetables and Snack Foods** are the top two categories at $0.18M each
- 🏙️ **Tier 3 outlets ($472K) outperform Tier 1 ($336K)** — smaller cities drive higher volume
- 🏪 **Medium-sized outlets** generate the highest revenue ($507.90K, 42.27% share)
- 🏆 **Supermarket Type 1** leads all outlet types with $787.55K (65.6% of total revenue)
- 📅 **Outlets established around 2018** show the strongest historical sales peak ($205K)

---

## 📊 Power BI Dashboard

![Blinkit Dashboard](reports/Blinkit_dashboard_image.jpg)

The interactive dashboard ([`reports/Blinkit Dashboard.pbix`](reports/Blinkit%20Dashboard.pbix)) includes:

| Visual | Type | Description |
|--------|------|-------------|
| KPI Cards | Cards | Total Sales, Avg Sales, No of Items, Avg Rating |
| Fat Content | Donut chart | Sales split by Low Fat vs Regular |
| Item Type | Bar chart | Revenue by product category |
| Fat by Outlet | Stacked column | Fat content breakdown per outlet tier |
| Outlet Establishment | Line chart | Sales trend by outlet founding year |
| Outlet Size | Donut chart | Revenue share by outlet size |
| Outlet Location | Funnel map | Sales by Tier 1/2/3 location |
| Outlet Type Matrix | Matrix card | All KPIs broken down by outlet type |

**Filter panel includes slicers for:** Outlet Location, Outlet Size, Item Type

---

## ▶️ How to Run This Project

### Prerequisites
- Python 3.x + Jupyter Notebook
- MySQL Server
- Power BI Desktop

### Step 1 — Install Python dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Run the notebook
```bash
jupyter notebook "notebook/Blinkit Analysis.ipynb"
```
> Update the file path in the notebook to point to `data/Blinkit Grocery Data.xlsx`.

### Step 3 — Set up MySQL
Run [`sql/blinkit_analysis.sql`](sql/blinkit_analysis.sql) in MySQL Workbench to create the database, table, import data, and run all queries.

> Update the `COPY` file path in the SQL script to your local path.

### Step 4 — Explore the dashboard
Open [`reports/Blinkit Dashboard.pbix`](reports/Blinkit%20Dashboard.pbix) in Power BI Desktop.

---

## 📁 Repository Structure

```
blinkit-sales-analysis/
│
├── README.md                                  ← Project documentation (you are here)
├── requirements.txt                           ← Python dependencies
│
├── notebook/
│   └── Blinkit Analysis.ipynb                 ← Data cleaning, KPIs, EDA, visualisations
│
├── sql/
│   └── blinkit_analysis.sql                   ← Schema, data load, KPIs, granular queries
│
├── data/
│   └── Blinkit Grocery Data.xlsx              ← Raw dataset
│
└── reports/
    ├── Blinkit_dashboard_image.jpg            ← Dashboard screenshot
    ├── Blinkit Dashboard.pbix                 ← Power BI interactive dashboard
    ├── Blinkit Dashboard.pdf                  ← Dashboard PDF export
    └── Blinkit Sales & Insights Analysis.pdf  ← Full project report
```

---

## 👩‍💻 About the Author

**Sakshi Tiwari** — Data & BI Analyst
📍 Essen, Germany | 🎓 MSc Web & Data Science, Koblenz University

Detail-oriented analyst with 3+ years of experience in global business development, banking, and IT. Skilled in building end-to-end data pipelines, Power BI dashboards, and SQL analytics.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/sakshi-tiwari-362652188)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*If you found this project useful or have suggestions, feel free to open an issue or connect on LinkedIn!*

# Supply Chain Analytics Dashboard | Power BI & SQL Server

## 1. Project Overview

A supply chain analytics project built using **Power BI** and **SQL Server** to analyze operational and financial performance across suppliers, products, transportation, and manufacturing processes. The report contains two focused pages: Overview and Operations.

## 2. Business Problem

Supply chain teams need visibility into revenue, operational costs, supplier performance, transportation efficiency, manufacturing, and product quality. This project brings these measures together in an interactive report and supports deeper investigation through SQL analysis.

## 3. Project Objectives

- Monitor revenue and cost performance across product types and locations.
- Compare supplier costs and quality indicators.
- Evaluate shipping and manufacturing operations.
- Analyze inspection results across suppliers.
- Apply Row-Level Security to restrict supplier-level report visibility.

## 4. Tools & Technologies

- Microsoft Power BI
- SQL Server
- DAX
- Power Query
- Row-Level Security (RLS)
- SQL Window Functions
- SQL Subqueries
- Aggregate Functions

## 5. Data Preparation & Analysis

Power Query was used for data preparation and transformation before building the Power BI report. SQL Server was used to retrieve and analyze data through filtering, aggregations, joins, subqueries, and window functions.

SQL topics covered:
- **Basic SQL:** `SELECT`, `WHERE`, `ORDER BY`, `TOP`, `DISTINCT`
- **Aggregations:** `SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()`
- **GROUP BY & HAVING:** Revenue by supplier, cost by product type, average manufacturing cost, and supplier performance
- **Subqueries:** Products with revenue above average, top-performing products, revenue comparisons, and supplier revenue analysis
- **Window Functions:** `ROW_NUMBER()` and `RANK()` for supplier and product ranking

## 6. Dashboard Features

The dashboard contains two pages.

### Overview

**KPIs**
- Total Revenue
- Total Cost
- Gross Margin

**Visualizations**
- Revenue by Product Type
- Total Cost by Supplier
- Revenue by Customer Gender
- Revenue by Location

### Operations

**KPIs**
- Average Lead Time
- Average Shipping Time
- Manufacturing Cost
- Average Defect Rate

**Visualizations**
- Shipping Cost by Carrier
- Average Shipping Time by Transportation Mode & Supplier
- Average Defect Rate by Supplier
- Inspection Results by Supplier

### Row-Level Security

Row-Level Security was implemented to restrict dashboard visibility by supplier, allowing users to access only the data assigned to them.

## 7. Key KPIs

The following values were verified against the dashboard review:

| KPI | Value |
|---|---:|
| Total Revenue | 577.60K |
| Total Cost | 52.92K |
| Gross Margin | 90.84% |
| Average Lead Time | 15.96 |
| Average Shipping Time | 5.75 |
| Manufacturing Cost | 4.73K |
| Average Defect Rate | 2.28 |

Average Unit Price is not included because its displayed value requires further validation.

## 8. Key Business Insights

- Skincare generated the highest revenue among product types (242K).
- Supplier 1 had the highest total cost (15.5K).
- Carrier B had the highest shipping cost (237).
- Supplier 5 recorded the highest average defect rate (2.67).
- Mumbai (138K) and Kolkata (137K) generated the highest revenue by location.
- Revenue by customer gender was distributed as Male (51.89%), Female (27.96%), and Non-binary (20.15%).

## 9. Skills Demonstrated

- Data Preparation with Power Query
- Data Modeling & DAX
- Power BI Dashboard Development
- KPI Design & Business Analysis
- SQL Querying & Aggregations
- Joins, Subqueries & Window Functions
- Row-Level Security (RLS)
- Supplier & Operations Performance Analysis

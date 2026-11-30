# Customer Churn, Loyalty & RFM Segmentation Analysis

An end-to-end Data Analytics project built with **SQL** and **Power BI** to evaluate customer retention, identify churn risk, and classify buyers into actionable health tiers (`Exclusive`, `Hiva`, and `Non Hiva`).

<p align="center">
  <img src="powerbi/Dashboard_RFM-1.png" alt="Executive BI Dashboard" width="850">
</p>

<p align="center">
  👉 <a href="https://htmlpreview.github.io/?https://github.com/andreibat97/Sql-PowerBI-customer-churn-rfm/blob/main/powerbi/dashboard_html.html" target="_blank"><strong>Interactive Dashboard (Power BI simulation)</strong></a>
</p>

<p align="center">
  <img src="queries/entity_relation_schema.webp" alt="Executive BI Dashboard" width="850">
</p>

## Business Problem
Acquiring new customers is significantly more expensive than retaining existing ones. This project analyzes transactional order data across **EMEA** and **AMER** regions to answer three core business questions:
1. Which customers are at high risk of churning based on purchase recency?
2. How does purchase behavior differ between **B2B** (corporate domains) and **B2C** (`gmail`/`hotmail`) clients?
3. Which high-value customers (`Exclusive` tier) should marketing prioritize for retention campaigns?

## Repository Structure
* `datasets/`: Raw transactional CSV files (`Customers.csv`, `Orders.csv`, `Items.csv`, `Bills.csv`).
* `queries/`: SQL scripts for relational schema setup, behavioral feature engineering, and RFM health scoring.
* `datasets_processed/`: Cleaned and segmented analytical tables exported from SQL (`CustomerChurnLoyaltySegmentation.csv`, `RFMComputingPoints.csv`).
* `powerbi/`: Interactive Power BI report (`RFMChurnAnalysis.pbix`).
* `assets/`: Visual previews used in documentation.

---

## Tech Stack & Skills Demonstrated
* **Database Design & DDL (SQL):** Relational schema creation (`customers`, `orders`, `items`, `bills`), Primary/Foreign Keys, and `CHECK` constraints to enforce data integrity.
* **Data Transformation & Feature Engineering (SQL):** Aggregations, date interval calculations (`DATEDIFF`, `TIMESTAMPDIFF`), string parsing, `VIEWS`, and Common Table Expressions (`CTEs`).
* **Customer Segmentation:** Custom RFM-inspired scoring model (`Recency`, `Frequency`, `Customer Span`) and churn risk classification.
* **Data Visualization (Power BI):** Interactive KPI cards, regional breakdowns, and customer segment filtering.

---

## Data Pipeline & Methodology

1. **Database Architecture (`queries/01_Schema_tables.sql`):** Designed a normalized 4-table relational schema enforcing non-negative monetary values, valid order statuses (`PAID`, `SHIPPED`, `PENDING`, `NEW`, `CANCELLED`), and email format validation.
2. **Behavioral Feature Engineering (`queries/02_CustomerChurnLoyaltySegmentation.sql`):**
   * Classified clients into **B2B vs. B2C** based on email domains and mapped countries into **EMEA** and **AMER** regions.
   * Calculated customer activity span and average days between orders.
   * Segmented churn risk (`Low Risk` < 90 days, `Medium Risk` 90–180 days, `High Risk` > 180 days).
3. **Health Score Modeling (`queries/03_RFMComputingPoints.sql`):** Created a reusable SQL view (`v_customer_features`) and multi-step `CTEs` to score customers on a 1–4 scale across three dimensions, grouping them into **Exclusive** (> 7 pts), **Hiva** (4–7 pts), and **Non Hiva** (< 4 pts).
4. **Executive Dashboard (`powerbi/RFMChurnAnalysis.pbix`):** Connected the processed datasets to visualize segment distribution, order volume, and churn exposure.

---

## Key Insights & Recommendations
* **[Replace with 1 real metric from your Power BI]:** e.g., *X% of total customers fall into the "High Risk" churn segment (>180 days inactive), representing an immediate win-back email campaign opportunity.*
* **[Replace with B2B vs B2C insight]:** e.g., *B2B accounts show a higher average order frequency compared to B2C buyers in the EMEA region.*
* **[Replace with Exclusive tier insight]:** e.g., *Customers in the "Exclusive" health tier maintain an average repurchase cycle of X days.*

---

## How to Reproduce
1. Run `queries/01_Schema_tables.sql` in MySQL to create the tables and constraints.
2. Import the files from `datasets/` in dependency order: `Customers.csv` -> `Orders.csv` -> `Items.csv` -> `Bills.csv`.
3. Execute `queries/02_CustomerChurnLoyaltySegmentation.sql` and `queries/03_RFMComputingPoints.sql` to generate the analytical views and segmented outputs saved in `datasets_processed/`.
4. Open `powerbi/RFMChurnAnalysis.pbix` in Power BI Desktop to explore the dashboard.

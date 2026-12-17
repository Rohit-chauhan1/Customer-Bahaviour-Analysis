# Customer-Bahaviour-Analysis
End-to-end customer behavior analysis using Python (pandas, SQLAlchemy) for data cleaning and MySQL ingestion, SQL CTEs for customer segmentation, and Power BI for interactive reporting.
# Customer Behavior Analysis

An end-to-end data analytics project exploring customer purchasing patterns, review ratings, and segmentation using **Python**, **MySQL**, and **Power BI**.

## Overview
This project cleans raw customer transaction data in Python, loads it into a local MySQL database (`customer_behavior`), runs analytical SQL queries (including CTEs for customer segmentation), and connects directly to Power BI for interactive visualization and reporting.

## Tech Stack
- **Python**: `pandas`, `sqlalchemy`, `pymysql` (data cleaning, feature engineering, ETL)
- **Database**: MySQL (`customer_behavior` database)
- **Querying**: SQL (CTEs, aggregations, segmentation logic)
- **Visualization**: Power BI Desktop (16:9 interactive dashboard)

## Key Steps & Workflow
1. **Data Cleaning & Feature Engineering (Python / Jupyter Notebook)**
   - Imputed missing `Review Rating` values using the **median by `Category`**.
   - Mapped `frequency_of_purchases` strings to numeric `purchase_frequency_days` (ranging from 7 to 365 days).
2. **Database Ingestion (MySQL)**
   - Loaded the cleaned dataset into the `customer` table inside the `customer_behavior` MySQL database using SQLAlchemy and `pymysql`.
3. **SQL Analysis**
   - Wrote analytical queries and CTEs on the `customer` table to evaluate customer segments, purchase frequencies, and category-level performance.
4. **Dashboard & Visualization (Power BI)**
   - Connected Power BI Desktop directly to MySQL (`127.0.0.1:3306;customer_behavior`) using Database authentication to build interactive visuals and KPIs.


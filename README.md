# SQL Data Analytics: End-to-End Business Intelligence Project

## 📌 Project Overview
This project demonstrates a comprehensive SQL data analytics workflow. The objective was to transform raw transactional data into actionable business intelligence. The process covers the entire lifecycle of a data project: from initial data profiling and exploratory analysis to advanced trend tracking, customer segmentation, and the creation of production-ready reporting views.

---

## 🛠️ Technical Workflow & Key Features

### 1. Data Profiling & Exploratory Analysis
The journey began by "interviewing" the dataset to understand its grain and quality.
* **Automated Auditing:** Used `INFORMATION_SCHEMA` to map out the database structure and table relationships without manual navigation.
* **Dimensional Mapping:** Identified unique categorical values (**Dimensions**) such as Geography and Product Categories to understand the scope of the data.
* **KPI Baseline:** Calculated "The Big Numbers" (**Measures**), including Total Revenue, Average Order Value (AOV), and Total Quantity, to establish a performance baseline.
* **Magnitude Analysis:** Ranked top and bottom performers to immediately identify high-value assets and potential business bottlenecks.

### 2. Advanced Analytical Logic
Once the baseline was established, I implemented complex SQL logic to extract deeper insights into business health and growth.
* **Time-Series & Seasonality:** Aggregated data across various time grains (Year, Month) to identify peak sales periods.
* **Cumulative Growth:** Implemented **Window Functions** (`SUM() OVER`) to calculate running totals, providing a clear view of Year-to-Date (YTD) performance.
* **Performance Benchmarking:** Utilized `LAG()` and `LEAD()` functions to perform **Year-over-Year (YoY)** and **Month-over-Month (MoM)** comparisons, tracking growth velocity.
* **Strategic Segmentation:** Applied `CASE WHEN` logic to create meaningful business buckets:
    * **Customer Tiers:** Classified users into "VIP," "Regular," or "New" based on spending habits.
    * **Product Tiers:** Classified inventory into "High," "Mid," or "Low" revenue generators.

### 3. Final Business Reporting (Views)
The culmination of the project involved consolidating all logic into reusable **Database Views**. These are designed to feed directly into BI tools like Power BI or Tableau for automated dashboarding.
* **`view_customer_report`**: A unified 360-degree profile of customer behavior, including lifetime value (LTV), transaction frequency, and recency.
* **`view_product_report`**: A strategic overview of product performance, tracking monthly revenue shifts and inventory health.

---

## 📊 Tech Stack & Skills
* **Language:** SQL (Structured Query Language)
* **Advanced Techniques:** Common Table Expressions (CTEs), Window Functions, Data Modeling, Schema Auditing.
* **Business Concepts:** Revenue Growth, Customer Segmentation, YTD Analysis, Dimensional Modeling.

---

## 📂 Project Structure
* `/scripts/01_database_setup.sql`: Scripts for table creation and data loading.
* `/scripts/02_analytics_workflow.sql`: The complete sequence of queries from EDA to advanced logic.
* `/scripts/03_final_views.sql`: The DDL scripts for the final reporting layer.

---

## 🧠 Core Takeaways
By treating data as a combination of **Dimensions** (the "how") and **Measures** (the "how much"), this project moves beyond simple queries into true business storytelling. The final views provide a scalable way for stakeholders to monitor KPIs without needing to write a single line of code.

---
*Project inspired by Data with Baraa.*

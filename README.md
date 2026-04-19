# 📊 Retail Sales & Customer Analytics Pipeline

## 🎯 Project Objective
To build an end-to-end data analytics pipeline demonstrating the Extract, Transform, Load (ETL) process and Business Intelligence (BI) dashboarding. 

## 🛠️ Tools Used
* **Python (Pandas):** Data cleaning, manipulation, and imputation.
* **Power BI:** Data modeling (DAX), visualization, and interactive dashboard design.

## 🧹 Phase 1: Data Wrangling (Python)
Processed a raw, unformatted dataset of retail transactions. Key transformations included:
* **Time-Series Standardization:** Converted multiple mixed date formats into standardized `datetime` objects.
* **Text Normalization:** Standardized categorical text using `.str.title()` and dictionary mapping to fix human-entry errors.
* **Currency Cleaning:** Used regex-free string manipulation to strip currencies (`$`, `PKR`) and cast object types to `float64`.
* **Data Imputation:** Filled missing pricing data using category-specific statistical medians via `.groupby().transform()`.

## 📈 Phase 2: Business Intelligence (Power BI)
Built an interactive dashboard to uncover business insights.
* Engineered custom DAX measures for core KPIs: **Total Revenue**, **Total Transactions**, and **Average Order Value (AOV)**.
* Developed interactive time-series and categorical visuals with dynamic cross-filtering.

## 🖼️ Dashboard Preview
![Dashboard Preview](dashboard_preview.png) 
*(Make sure to upload your screenshot to the repo so this image loads!)*

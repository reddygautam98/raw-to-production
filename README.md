# 🛒 E-Commerce Sales Data Analysis & Remediation

## 📌 Project Overview
This project performs an end-to-end data quality audit and remediation on a raw e-commerce sales dataset. The goal was to transform a compromised dataset containing logical errors (e.g., shipping before purchase) and invalid financial data into a **production-ready asset** for revenue reporting.

## 📂 File Structure

| File Name | Description |
| :--- | :--- |
| **`final (1).xlsx - orders.csv`** | The **Raw Data**. Contains the original 21,864 transaction records with quality issues. |
| **`final (1).xlsx - Complete Cleaned data .csv`** | The **Golden Record**. The final, cleaned dataset (21,823 rows) ready for analysis. |
| **`final (1).xlsx - error check process✅.csv`** | The **Audit Trail**. A side-by-side comparison of original vs. cleaned columns, showing exactly which values were changed. |
| **`final (1).xlsx - invalid amount in the usd_price.csv`** | The **Rejection Log**. Contains the specific rows removed due to `$0.00` or invalid prices. |
| **`final (1).xlsx - region.csv`** | **Reference Table**. A lookup file mapping Country Codes to Global Regions. |

---

## 🛠️ Data Quality Fixes Applied

### 1. Timeline Logic Repair ("Time Travel" Fix)
* **Issue:** A significant portion of the dataset contained records where the `Ship Date` occurred *before* the `Purchase Date`.
* **Fix:** Implemented a logic-based swap. Timestamps were re-evaluated, assigning the earlier date as `Purchase Date` and the later date as `Ship Date`.
* **Impact:** **21,106 records** were standardized to ensure a logical timeline flow.

### 2. Revenue Integrity (Price Cleaning)
* **Issue:** Identified ghost transactions with a price of `$0.00` or missing values.
* **Fix:** Strict exclusion of these invalid rows to prevent skewing of Average Order Value (AOV) and Total Revenue.
* **Impact:** **41 rows** were permanently removed from the dataset.

### 3. Missing Data Imputation
* **Issue:** Categorical columns like `marketing_channel`, `account_creation_method`, and `country_code` contained null values.
* **Fix:** Imputed missing values (likely with "Unknown" or similar placeholders) to ensure no nulls in grouping dimensions.

---

## 📊 Key Analysis Findings (From Cleaned Data)

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | **$6,149,667.00** |
| **Total Orders** | **21,685** |
| **Top Selling Product** | **Nintendo Switch** (10,376 units) |
| **Top Region** | *Unknown* (10,505 sales)* |

> **⚠️ Analyst Note:** The "Top Region" is currently listed as "Unknown." This indicates that the `region.csv` reference file maps many high-volume country codes (e.g., IE) to "Unknown." Updating this reference file is recommended for better geographic analysis.

---

## 🚀 How to Use
1.  **For Reporting:** Use `Complete Cleaned data .csv` as the source for all dashboards and financial reports.
2.  **For Auditing:** Refer to `error check process✅.csv` to validate specific changes made to order dates or product names.

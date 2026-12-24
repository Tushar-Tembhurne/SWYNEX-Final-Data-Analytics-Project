# Retail Sales Data Analysis & Interactive Dashboard

**SWYNEX Technologies — Data Analysis Internship (Final Project)**

## 1. Problem Statement
The goal of this project is to clean, explore, and analyze retail sales transactions to identify revenue drivers, customer purchasing patterns, channel competitiveness, and payment preferences—and deliver an interactive Power BI dashboard for clear business reporting.

## 2. Dataset Information
* **Raw & Cleaned Files:** `retail_store_sales.csv` and `Cleaned_retail_sales.csv`
* **Total Records:** 12,575 retail transactions across 11 columns
* **Date Coverage:** 2022–2025 *(Note: 2025 contains partial-year data with 213 transactions and is excluded from full-year trend comparisons)*
* **Key Columns:** `Transaction ID`, `Customer ID`, `Category`, `Item`, `Price Per Unit`, `Quantity`, `Total Spent`, `Payment Method`, `Location` (`Online` / `In-Store`), `Transaction Date`, `Discount Applied`
* **Total Revenue:** 1,617,605.0 (~1.62M)

## 3. Data Cleaning & Preparation Process
* Handled data type standardization, missing/duplicate checks, and order-total consistency in `cleaning_sales.ipynb`.
* Exported the cleaned dataset as `Cleaned_retail_sales.csv`.
* Modeled the data in Power BI using a star schema approach with dimension tables (`Date_table`, `Product_info`, `Payment_info`) linked to the retail sales fact table via `1-to-many` (single-direction) relationships.
* Separated partial 2025 records from full-year comparisons so annual performance is not misread.

## 4. Exploratory Data Analysis (Python)
Completed in `insights and visualization.ipynb` using `pandas`, `matplotlib`, and `seaborn`:
* **Average Order Value (Mean):** 128.64 | **Median:** 108.50 (Range: 5.0 – 410.0)
* **Average Quantity per Order:** 5.56 units
* **Yearly Performance (2022–2024):**
  * **2022:** 533,006.0 revenue | 4,134 transactions | 128.93 AOV
  * **2023:** 510,733.5 revenue | 3,987 transactions | 128.10 AOV
  * **2024:** 547,123.5 revenue | 4,241 transactions | 129.01 AOV
  * **2025 (Partial):** 26,742.0 revenue | 213 transactions | 125.55 AOV
* **Monthly Pattern (2022):** Peaked in January (55,298.5), then stayed steady around 40k–47k with secondary highs in September (47,307.0) and July (46,858.5).
* <img width="1503" height="832" alt="image" src="https://github.com/user-attachments/assets/445a4c07-8af7-4041-a4da-78670439fe9f" />


## 5. Interactive Power BI Dashboard (`Retail_dashboard.pbix`)
### KPIs
* **Total Revenue:** 1.62M
* **Total Units Sold:** 70K
* **Total Transactions:** 13K
* **Average Order Value:** 128.64
* **Total Customers:** 25
* <img width="1291" height="720" alt="Screenshot 2026-12-23 214336" src="https://github.com/user-attachments/assets/7d6d0cf6-bf7b-4c95-8bcf-751562477c94" />


### Visuals & Interactive Filters
* **Total Revenue by Year (Line Chart):** Tracks full-year revenue across 2022 (533K), 2023 (511K), and 2024 (547K).
* **Total Revenue by Category (Column Chart):** Compares performance across all 8 product categories.
* **Total Revenue by Location (Column Chart):** Compares Online (0.82M) vs. In-Store (0.80M).
* **Transactions by Payment Method (Pie Chart):** Shows Cash (34.27%), Digital Wallet (32.95%), and Credit Card (32.77%).
* **Slicers:** Interactive **Month Name** dropdown and **Year** checkbox filters (`2022`, `2023`, `2024`).

## 6. Key Business Insights
* **Volume Drives Revenue, Not Basket Size:** Average order value stayed nearly constant (~128–129) across full years, meaning the 2023 dip and 2024 rebound came from transaction volume.
* **Balanced Category Mix:** Revenue is spread evenly across categories, led by **Butchers (0.22M)** and **Electric Household Essentials (0.21M)**.
* **Competitive Omnichannel Demand:** **Online (0.82M)** slightly edges out **In-Store (0.80M)**.
* **Even Checkout Adoption:** Customers split payments almost equally across **Cash (4.31K)**, **Digital Wallet (4.14K)**, and **Credit Card (4.12K)**.

## 7. Repository Structure
```text
├── README.md
├── Cleaned_retail_sales.csv
├── retail_store_sales.csv
├── cleaning_sales.ipynb
├── insights and visualization.ipynb
└── Retail_dashboard.pbix

# Retail Sales & Customer Insights Dashboard



<img width="1315" height="729" alt="image" src="https://github.com/user-attachments/assets/916d6594-ea33-4f6c-bb8a-214bb6402a5b" />


## Project Overview
This project is an end-to-end data analysis of a supermarket chain with branches in **Yangon, Mandalay, and Naypyitaw**. Using **Power BI**, I transformed raw sales data into an interactive dashboard to help store managers understand sales trends, optimize staffing during peak hours, and identify high-value customer segments.

## Business Problem
The supermarket management needed a clear view of their operations to answer three key questions:
1.  **When are the busiest times?** (To optimize staff scheduling).
2.  **Which product lines perform best?** (To adjust inventory and marketing).
3.  **How do the three branches compare?** (To benchmark performance).

## Tech Stack & Methodology
* **Tool:** Microsoft Power BI Desktop
* **Data Cleaning (Power Query):** * Transformed the `Time` column into a standardized "Hour" dimension for temporal analysis.
    * Verified data types for `Total` (Revenue) and `Gross Income` (Profit).
* **Data Modeling (DAX):** Created explicit measures for key metrics to ensure accuracy:
    * `Total Revenue` = SUM(Sales)
    * `Total Profit` = SUM(Gross Income)
    * `Transaction Count` = COUNT(Invoice ID)
    * `Avg Transaction Value` = [Total Revenue] / [Transaction Count]

##  Key Findings & Insights
Based on the analysis of **1,000 transactions**:

### 1. Sales Performance
* **Total Revenue:** $322.97K generated across all branches.
* **Top Category:** **"Food and Beverages"** is the highest revenue driver (~$56K), closely followed by **"Sports and Travel"**.
* **Profitability:** The business operates at a consistent profit margin, generating ~$15.38K in total profit.

### 2. Operational Efficiency (Peak Hours)
* The store experiences two distinct peak traffic windows:
    * **Morning Spike:** Around **10:00 AM**.
    * **Evening Spike:** Around **7:00 PM (19:00)**.
* **Recommendation:** Shift schedules to maximize cashier availability during these two windows to reduce wait times.

### 3. Branch Comparison
* Performance is remarkably consistent across all three cities (Yangon, Naypyitaw, Mandalay), with **Naypyitaw** showing a slight lead in profitability. This suggests successful standardization of operations across locations.

## Dashboard Design
The report uses a modern **"Card UI"** design system:
* **Canvas:** Light Grey background to reduce eye strain.
* **Visuals:** Floating white cards with rounded corners (10px) and drop shadows for depth.
* **UX Features:** * **KPI Cards:** Immediate visibility of top-line numbers (Revenue, Profit, Transactions).
    * **Slicers:** Interactive filtering by "Customer Type" (Member vs. Normal) to analyze loyalty behavior.
    * **Reset Button:** Allows users to instantly clear filters and return to the default view.
    * **Dynamic Timestamp:** Shows the "Last Refreshed" date/time for data currency.

##  How to Run This Project
1.  **Download** the `.pbix` file from this repository.
2.  Open **Microsoft Power BI Desktop**.
3.  Load the file to interact with the slicers and graphs.

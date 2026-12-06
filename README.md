# FMCG Sales, Inventory & Promotion Analytics Dashboard

## Project Overview
This project analyzes sales performance, inventory health, and marketing promotion return on investment (ROI) for an FMCG business across 2023 and 2024. The goal is to help business leaders spot seasonal trends, optimize stock levels, evaluate sales rep performance, and stop wasted marketing spend.

## Dashboard Preview
![FMCG Dashboard Preview](FMCG%20Dashboard.png)

## Tools & Workflow
- **MySQL:** Cleaned currency formatting (`$` and `,`) and ran Quality Assurance (QA) queries to verify overall and Year-over-Year (2023 vs. 2024) KPIs including Total Sales, Profit Margin, Total Quantity Sold, Average Basket Value, and Total Loss.
- **Microsoft Excel (`FMCG_Dataset.xlsx`):** Stored and organized the cleaned multi-table dataset.
- **Power BI (`FMCG sales and performance dashboard.pbix`):** Built a relational star-schema data model and designed interactive stakeholder visuals.

## Data Modeling
The Power BI data model connects core fact tables (`sales_transactions`, `inventory`, `deliveries`) with dimension tables (`products_master`, `store_master`, `customer_master`, `sales_rep`, `supplier_management`, `promotions`, and a custom `Date_Table`) using one-to-many relationships.

![Power BI Data Model](FMCG%20data_modeling.png)

## Dashboard Visuals & Business Solutions

### 1. Monthly Revenue & Profit Trend (2023 vs. 2024)
- **What it shows:** Compares monthly revenue (blue bars) and profit (dark blue line) across 2023 and 2024. Sales and profit grew in 2024, peaking in October and November while slowing down in February and March.
- **Business Problem Solved:** Helps leaders plan stock and staff ahead of peak months (October–November) and immediately flags when heavy discounts or rising costs reduce profit despite strong sales.

### 2. Sales Representative Performance
- **What it shows:** Ranks sales representatives from highest to lowest based on total revenue (light blue) and profit (dark blue). Amit Malhotra and Suresh Nair lead in both metrics, while Karan Patel brings in the lowest numbers.
- **Business Problem Solved:** Helps managers reward top performers, provide targeted coaching to low-performing reps, and ensure reps generate healthy profits rather than chasing sales with heavy discounts.

### 3. Inventory Closing Stock vs. Stockout Days by Category
- **What it shows:** Compares closing stock (light blue) against total stockout days (dark blue) across product categories. Snacks, Beverages, and Dairy experience the highest stockout days.
- **Business Problem Solved:** Guides the supply chain team to increase safety stock or reorder faster for high-demand items to prevent lost sales, while avoiding excess cash tied up in slow-moving goods.

### 4. Promotion Spend vs. Incremental Sales
- **What it shows:** Compares promotion spend against extra sales generated across channels. While higher spend generally lifts sales, a few promotions deliver almost zero extra sales despite high spend.
- **Business Problem Solved:** Helps the marketing team cut budget on ineffective promotions and reallocate funds into high-return campaigns and channels.

## Repository Files
- `FMCG_Dataset.xlsx` - Cleaned multi-sheet FMCG dataset.
- `FMCG sales and performance dashboard.pbix` - Interactive Power BI dashboard file.
- `FMCG Dashboard.png` - Screenshot of the final Power BI dashboard.
- `FMCG data_modeling.png` - Screenshot of the Power BI data model.

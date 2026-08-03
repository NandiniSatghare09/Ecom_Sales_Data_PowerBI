# 📊 Ecom_Sales_Data Using Power BI
The primary goal of this project is to transform raw retail data into actionable business insights, specifically focusing on profitability, customer behavior, and regional performance. 

1. Data Preparation (Power Query)
Before building visuals, clean the dataset to ensure accurate calculations:
Column Formatting: Set Sales, Profit, and Discount to Decimal Number. Ensure Postal Code is Text to prevent Power BI from summing it.
Calculated Columns: Create a Delivery Time column using the formula [Ship Date] - [Order Date] and convert it to a Whole Number to track shipping efficiency.
Data Quality: Check for missing values or duplicates in Order ID. Some analysts prefer keeping only the lowest Row ID for duplicate orders to maintain unique records.

2. Essential DAX Measures
Move beyond basic drag-and-drop by creating these custom DAX measures: 
Total Sales: SUM('Orders'[Sales]).
Profit Margin %: DIVIDE([Total Profit], [Total Sales], 0).
Average Order Value: DIVIDE([Total Sales], DISTINCTCOUNT('Orders'[Order ID])).
Year-over-Year (YoY) Sales: ([Total Sales] - [Previous Year Sales]) / [Previous Year Sales].

4. Strategic Business Insights
Design your dashboard to answer these critical retail questions: 
Product Performance: Which categories (Technology, Furniture, Office Supplies) drive the most profit? Technology is often the most profitable, while Furniture may have lower margins due to shipping costs.
Regional Trends: Which states are underperforming? Use a Filled Map to highlight areas with high sales but negative profit, which may indicate issues with local taxes or high shipping distances.
Discount Impact: Use a Scatter Plot to visualize how different discount levels (e.g., 0% vs 20%+) affect net profit. High discounts on "Machines" or "Tables" often result in losses.
Shipping Strategy: Analysis shows Standard Class is the most preferred ship mode (roughly 60% of orders), indicating customers prioritize cost over speed.


Screenshots / Demos
Show what the dashboard looks like.
Example: ![Dashboard Preview](https://github.com/NandiniSatghare09/Ecom_Sales_Data_PowerBI/blob/main/Screenshot%202026-08-03%20125508.png)






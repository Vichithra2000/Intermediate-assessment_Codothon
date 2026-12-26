# Power BI – Module End Evaluation
Dataset: SalesData_1000Rows_WithIssues_copy.csv

Core Cleaned Record Count: 998 clean rows 
## Overview

This repository contains the Power BI solution for the Module End Evaluation covering data preparation in Power Query, interactive visualizations and trend insights, and DAX calculations.
## Q1: Data Cleaning and Loading 
a) Import: Loaded SalesData_1000Rows_WithIssues_copy.csv into Power BI Desktop via Power Query Editor.

b) Cleaning Steps:

i) Missing values: Audited and handled missing/blank entries across columns (retaining Unknown categories where applicable, and removing/filtering the 4 rows with missing OrderDate or Profit: OrderIDs 1741, 1175, 1733, and 1762).

ii) Duplicate removal: Removed 18 exact duplicate rows from the 1,020 raw rows (leaving 1,002), then filtered the 4 incomplete date/profit rows to arrive at 998 rows.

iii) Date standardization: Standardized OrderDate into a consistent date format for hierarchy and time-series analysis.

c) Load: Applied changes (Close & Apply) to load the cleaned 998-row dataset into the Power BI data model.

## Q2: Visualizations and Insights
a) Order Distribution Across Regions (Pie Chart)

Visual Title: Order Distribution Across Regions

Fields: Legend: Region | Values: Count of OrderID

Notes (998 rows): Regional shares closely match the deduplicated profile (East leading, followed by South, West, North, and a small Unknown share), with slight adjustments where incomplete rows were filtered.

b) Top 5 Trending Products (Column Chart)

Visual Title: Top 5 Trending Products by Order Count

Fields: X-axis: Product | Y-axis: Count of OrderID (Top N = 5, sorted descending)

Reference Top 5 (1,002-row baseline): Monitor (132), Laptop (131), Bookshelf (129), Cabinet (125), Headphones (124) — verify exact bars in your 998-row visual.
c) Profit Trend Over Time (Line Chart)

Visual Title: Profit Trend Over Time (1970–2025)

Fields: X-axis: OrderDate (Year) | Y-axis: Profit / TotalProfit

Key Takeaways: Yearly profit fluctuates considerably between 1970 and 2025 rather than following a single steady trend, with notable peaks in 1986 (₹142,123), 1990 (₹140,165), and 2015 (₹136,253), and low points in 1976 (₹49,010), 1979 (₹48,220), and partial-year 2025 (₹29,807).

## Q3: DAX Calculations

a) Calculated Table — EastRegionOrders

EastRegionOrders =
FILTER(
    'SalesData_1000Rows_WithIssues_copy',
    'SalesData_1000Rows_WithIssues_copy'[Region] = "East"
)

b) Calculated Column — ProfitCostDifference

ProfitCostDifference =
'SalesData_1000Rows_WithIssues_copy'[Profit] - 'SalesData_1000Rows_WithIssues_copy'[Cost]

c) Calculated Measure — TotalProfit

TotalProfit = SUM('SalesData_1000Rows_WithIssues_copy'[Profit])

Visual Title (Card): Total Profit Earned
₹5,135,725 (displays as ~5.14M on the card visual across the 998 cleaned rows).

## Summary of Findings

After removing 18 exact duplicates and filtering 4 rows with missing OrderDate or Profit in Power Query, the model contains 998 clean orders generating ₹5,135,725 (~5.14M) in total profit. Regional demand remains balanced with East in the lead, product orders are topped by Monitor and Laptop, and multi-year profits over 1970–2025 show recurring swings rather than a uniform trend.





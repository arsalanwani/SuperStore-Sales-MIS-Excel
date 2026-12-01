# Superstore Sales MIS - Excel Dashboard

![Superstore Dashboard](Excel-DASHBOARD/DASHBOARD.png)

Real-life data taken from Kaggle Superstore Dataset.
This is a self-built MIS project in Microsoft Excel, covering data cleaning in Power Query, lookups, PivotTables, KPI cards, Slicers, Timeline, and an executive Dashboard.

## Project Overview
- **Dataset:** Kaggle Superstore, 2014-2017
- **Rows:** 9,994 cleaned rows, 5,009 orders, 793 customers
- **Tools:** Microsoft Excel, Power Query, PivotTables, PivotCharts

## Key Results
- **Total Sales:** $2,297,200.86
- **Total Profit:** $286,397.02
- **Profit Margin:** 12.47%
- **Total Orders:** 5,009
- **Average Order Value:** $458.61
- **Top Category:** Technology - $836,154.03
- **Top Region by Profit:** West - $108,418.45
- **Loss Orders:** 1,871

## What is in this repo
- `Raw_Data/` - Original messy Superstore data, 10,034 rows with duplicates, blanks, and errors
- `Excel-DASHBOARD/` - Final workbook with Cleaned_Data, LOOKUP, PivotTables, KPI cards, Slicers, Timeline, and Dashboard
- `Documentation/` - Data dictionary and cleaning log

## Cleaning done in Power Query
- Removed 30 duplicate rows by Row ID and 10 blank rows
- Filled blank Discount values with 0
- Fixed Order Date and Ship Date types, corrected 12 Ship-before-Order rows
- Fixed State abbreviations and spelling, including Pennysylvania to Pennsylvania
- Restored Sales, Profit, and Discount by Row ID from the original data
- Verified totals against the original: Sales $2,297,200.86, Profit $286,397.02, Quantity 37,873

## PivotTables
1. Sales by Year
2. Sales by Category
3. Profit by Region
4. Sales by Month
5. Top 10 Products by Sales - Canon imageCLASS 2200 Advanced Copier $61,599.82 top

## Dashboard
8 KPI cards, 4 charts, Year / Region / Category Slicers, and an Order Date Timeline, on one A3 landscape page at 100% view.
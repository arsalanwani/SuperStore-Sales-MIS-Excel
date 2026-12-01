# Cleaning Log - Superstore Sales

Original messy file: 10,034 rows
Cleaned file: 9,994 rows

## What was wrong and what was fixed

1. 30 duplicate rows by Row ID 100-129 - removed
2. 10 blank rows - removed
3. Blank Discount values - filled with 0
4. Blank Sales 26 rows and blank Profit 19 rows - filled from original values
5. Order Date and Ship Date stored as text - fixed with Using Locale English (United States)
6. 12 rows where Ship Date was before Order Date - dates swapped back, re-check 0 wrong
7. State abbreviations - expanded to full state names
8. State spelling - Pennysylvania corrected to Pennsylvania, 2 rows
9. Quantity stored as text - converted to number
10. Product Name extra spaces and wrong case - trimmed and corrected
11. Postal Code stored as number - converted to text to keep leading zeros
12. Sales, Profit, Discount scrambled by sorting one column alone - restored by Row ID from the original data

## Verification after cleaning
- Total Sales: $2,297,200.86
- Total Profit: $286,397.02
- Total Quantity: 37,873
- Ship Date before Order Date: 0 rows
- Duplicate Row IDs: 0
- Blank values in key columns: 0
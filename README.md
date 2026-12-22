# Vector Inc. — Excel Data Cleaning & Revenue Analysis

A hands-on data cleaning and financial modeling project completed on the **Vector Inc.** sales dataset as part of training with **10alytics**. The goal was to transform raw, inconsistent records into a structured, calculation-ready Excel workbook supporting margin and discount analysis.

## Tools & Excel Functions Used
* **Data Cleaning:** Text to Columns, Find & Replace, `PROPER()`, `TRIM()`, `VALUE()`, Number Formatting
* **Financial & Scenario Modeling:** Calculated columns, `SUM()`, Mixed Cell Referencing (`$`)

## Step-by-Step Workflow
1. **Customer Name Parsing:** Separated and cleaned the `Customer Name` column using **Text to Columns**.
2. **Brand Normalization:** Used **Find & Replace** to enforce a single, unique naming convention for **Nike**.
3. **Product Standardization:** Applied the **`PROPER`** function to the `Product` column for consistent capitalization.
4. **Location Hygiene:** Removed unwanted leading, trailing, and extra spaces from the `Location` column using **`TRIM`**.
5. **Price Formatting:** Standardized the number system in the `Price` column using Excel **Number Formatting**.
6. **Data Type Correction:** Converted numeric values stored as text into usable numbers using the **`VALUE`** function.
7. **Core Financial Metrics:** Created dedicated calculated columns for **Revenue**, **Cost**, and **Profit**.
8. **Summary Totals:** Aggregated total Revenue, Cost, and Profit using the **`SUM`** function.
9. **Discount Sensitivity Analysis:** Used **mixed cell referencing** to dynamically calculate **5%, 7%, and 10% discount scenarios** on generated revenue.

## Preview
* **Before Cleaning:** `[<img width="1366" height="768" alt="Screenshot of Vector Data Inc messy data" src="https://github.com/user-attachments/assets/47e40298-8c2a-41a6-b061-1887db6680b6" />
]`
* **After Cleaning & Discount Model:** `[<img width="1366" height="768" alt="Screenshot of Vector Data Inc cleaned1" src="https://github.com/user-attachments/assets/fc856ff6-dedb-40dd-8477-e3a429fd654b" />
<img width="1366" height="768" alt="Screenshot of Vector Data Inc cleaned2" src="https://github.com/user-attachments/assets/12a60129-051a-4635-aac3-3ecfe858052f" />
]`

## Files in This Repository
* `vector_inc_cleaned_analysis.xlsx` — Final cleaned workbook with formulas and discount table *

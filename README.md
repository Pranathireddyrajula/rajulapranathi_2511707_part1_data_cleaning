# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary

The retail company provided order-level sales data collected from multiple internal systems. Since the data came from different sources, it contained formatting issues, missing values, duplicate records, date inconsistencies, and calculation errors. The objective of this assignment was to clean the data, validate it using business rules, and create summary reports that can be used for business analysis and decision-making.

## Dataset Description

The dataset used for this assignment was `raw_orders.xlsx`.

It contains 932 order records and 21 columns covering order details, customer information, product information, dates, sales figures, discounts, costs, profits, payment status, and order status.

Based on the order dates available in the dataset, the records cover the period from 2024 to 2025.

## Tools Used

The following Excel features and functions were used during the cleaning and analysis process:

* Microsoft Excel
* TRIM
* PROPER
* DATEVALUE
* Text to Columns
* IF and Nested IF
* COUNTIF and COUNTIFS
* TEXTJOIN
* Conditional Formatting
* Go To Special
* Pivot Tables
* Sorting and Filtering

## Cleaning Steps Performed

* Standardized text fields by removing extra spaces and correcting inconsistent capitalization.
* Converted date columns into a consistent format and validated date values.
* Identified missing values and replaced them according to the provided business rules.
* Checked for duplicate records and separated exact duplicates from records requiring review.
* Validated discount values and created a cleaned discount field.
* Added calculated fields such as calculated sales, profit, profit margin, shipping delay, order month, and order year.
* Created validation flags to identify records with potential data quality issues.

## Business Rules Applied

* Missing region values were replaced with "Unknown".
* Missing ship mode values were replaced with "Unknown".
* Missing discount values were treated as 0 when other sales fields were available.
* Negative discount values were flagged as invalid.
* Discount values above the allowed range were flagged as invalid.
* Cancelled orders were excluded from completed sales reporting.
* Failed payment records were excluded from completed sales reporting.
* Refunded orders were analyzed separately.
* Records with ship dates earlier than order dates were flagged for review.

## Summary of Data Quality Issues Found

During the cleaning process, the following issues were identified:

* 25 missing region values
* 21 missing ship mode values
* 18 missing discount values
* 40 exact duplicate rows
* 23 records with duplicate order IDs requiring review
* 21 ship date issues where shipping occurred before the order date
* 15 negative discount values
* 15 discount values above the allowed range
* 54 sales calculation mismatches
* 54 profit calculation mismatches

## Summary of Final Pivot Reports

### Sales and Profit by Region

The South region generated the highest sales and profit figures, while the Unknown region contributed the least due to records with missing region information.

### Sales and Profit by Category and Sub-Category

Technology was the highest-performing category in terms of sales, followed closely by Furniture. Several technology-related sub-categories also showed strong profitability.

### Order Count by Ship Mode

Standard Class(242 orders) was the most frequently used shipping method. Orders with Unknown ship mode represented the smallest group after missing values were standardized.

### Profit Margin by Customer Segment

Profit margins were relatively consistent(~30-31%) across all customer segments, with the Consumer segment showing a slightly higher average margin.

### Refunded, Cancelled, and Failed Orders by Region

The North region recorded the highest number of cancelled orders (48)compared to other regions.

### Monthly Sales Trend

Monthly sales fluctuated throughout the period, with several months showing stronger performance than others. The trend helps identify seasonal variations in customer demand and sales activity.

## Key Business Insights

* The South region is the strongest-performing region and contributes a significant share of overall revenue.
* Technology products continue to be one of the most important revenue drivers for the business.
* Standard Class is the preferred shipping option among customers and handles the majority of orders.
* Data quality issues such as duplicate records, missing values, and invalid discounts can affect reporting accuracy if not addressed.
* Monitoring cancelled, refunded, and failed-payment orders can help the company identify operational and customer service improvement opportunities.

## Assumptions and Limitations

* Discounts between 0% and 25% were treated as valid based on the business rules applied during cleaning.
* Invalid discount values were replaced with 0 rather than estimating a new value.
* Duplicate order IDs with conflicting information were retained and flagged for review.
* The exact cause of sales and profit calculation mismatches could not be determined from the available data.
* Returned orders were excluded from completed sales analysis based on business interpretation.

## Screenshots

The following screenshots have been included in the repository:

* screenshots/raw_data_preview.png
* screenshots/cleaned_data_preview.png
* screenshots/pivot_summary_1.png
* screenshots/pivot_summary_2.png

# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student:** Lakshmi S R
**Student ID:** bitsom_ba_2511906
**Program:** BITSoM Business Analytics with Gen & Agentic AI
**Repository:** lakshmisr_bitsom_ba_2511906_part1_data_cleaning

---

## Problem Summary

A retail company exported order-level sales data from multiple internal systems. The raw dataset contained several data quality issues including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, and calculation mismatches. The goal was to clean and validate this dataset, apply business rules, and produce summary reports for business review.

---

## Dataset Description

| Property | Details |
|---|---|
| File | raw_orders.xlsx |
| Raw Records | 932 rows |
| Columns | 21 columns |
| Date Range | 2024 – 2025 |
| Fields | Order details, customer info, product info, pricing, discount, sales, cost, profit, order status, payment status |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python (pandas, numpy) | Data cleaning, validation, calculated columns |
| Microsoft Excel | Pivot table creation, screenshots |
| GitHub | Version control and submission |

---

## Cleaning Steps Performed

### 1. Text Field Standardization
- Stripped leading, trailing, and internal extra spaces from all text fields
- Applied Title Case to: segment, region, state, city, category, sub_category, ship_mode, payment_status, order_status, customer_name
- Result: values like "SMALL BUSINESS", "  small business  ", "Small  Business" all standardized to "Small Business"

### 2. Date Cleaning
- Identified 4 different date formats in raw data: DD Mon YYYY, YYYY-MM-DD, MM/DD/YYYY, DD-MM-YYYY
- Applied multi-format parser to standardize all dates to YYYY-MM-DD (ISO format)
- All 932 dates successfully parsed — 0 unparseable
- Created shipping_delay_days column = ship_date − order_date
- Flagged 21 records where ship date was before order date as Invalid

### 3. Duplicate Handling
- Found 20 exact duplicate rows — removed, keeping first occurrence
- Found 24 rows with duplicate order_ids but conflicting information — retained and flagged as Warning for manual review
- Final cleaned dataset: 912 records

### 4. Discount Cleaning
- Converted 8 percentage string values (e.g. "70%" → 0.70)
- Flagged 15 negative discount values as Invalid
- Filled 18 missing discount values with 0 per business rule BR-03

### 5. Missing Value Handling
- 25 missing region values → filled as "Unknown", flagged Warning
- 21 missing ship_mode values → filled as "Unknown", flagged Warning

### 6. Calculated Columns Added
- cleaned_discount, calculated_sales, calculated_profit, profit_margin
- shipping_delay_days, order_month, order_year, data_quality_flag

---

## Business Rules Applied

| Rule | Condition | Action |
|---|---|---|
| BR-01 | Missing region | Filled as Unknown, flagged Warning |
| BR-02 | Missing ship_mode | Filled as Unknown, flagged Warning |
| BR-03 | Missing discount | Set to 0 |
| BR-04 | Negative discount | Flagged Invalid |
| BR-05 | Discount above 100% | Flagged Invalid |
| BR-06 | Cancelled orders | Excluded from sales summary pivots |
| BR-07 | Failed payments | Excluded from sales summary pivots |
| BR-08 | Refunded orders | Separately summarized in pivot sheet 5 |
| BR-09 | Ship date before order date | Flagged Invalid |

---

## Summary of Data Quality Issues Found

| Issue | Count | Action |
|---|---|---|
| Missing region | 25 | Filled as Unknown |
| Missing ship_mode | 21 | Filled as Unknown |
| Missing discount | 18 | Set to 0 |
| Negative discounts | 15 | Flagged Invalid |
| Percentage string discounts | 8 | Converted to decimal |
| Exact duplicate rows | 20 | Removed |
| Conflicting duplicate order_ids | 24 | Flagged Warning |
| Ship date before order date | 21 | Flagged Invalid |
| Sales calculation mismatch | 56 | Flagged Warning |
| Profit calculation mismatch | 59 | Flagged Warning |

### Final Quality Flag Distribution

| Flag | Count | Percentage |
|---|---|---|
| Clean | 757 | 83.0% |
| Warning | 119 | 13.1% |
| Invalid | 36 | 3.9% |
| **Total** | **912** | **100%** |

---

## Summary of Pivot Reports

### Pivot 1 — Sales & Profit by Region (Completed orders only)
South region leads with highest total sales. All 4 regions show healthy profit margins above 24%.

### Pivot 2 — Sales & Profit by Category & Sub-Category
Technology is the top-performing category. Copiers have the highest sales among all sub-categories at ₹668,423.

### Pivot 3 — Order Count by Ship Mode
Standard Class is the most used shipping method (242 orders), followed by First Class (223).

### Pivot 4 — Profit Margin by Segment
Corporate segment has the highest profit margin at 29.27%, while Consumer has the lowest at 26.42%.

### Pivot 5 — Problematic Orders by Region
North region has the highest number of cancelled orders (48). Total problematic orders across all regions: 448.

### Pivot 6 — Monthly Sales Trend (Completed orders)
2024 total sales: ₹3,200,794.74. February 2025 was the strongest month with ₹416,377.14 in sales.

---

## Key Business Insights

1. **South region drives the most revenue** — ₹1,553,621 in completed sales, making it the top priority region for the business
2. **Technology is the highest-revenue category** — Copiers and Phones lead sub-category sales
3. **Corporate segment is most profitable** — 29.27% margin despite not being the highest in total sales
4. **Standard Class dominates shipping** — 26.5% of all orders use Standard Class
5. **North region has most cancellations** — 48 cancelled orders needs investigation
6. **February 2025 was the best month** — ₹416,377 suggests strong seasonal demand in early 2025
7. **83% of records are clean** — data quality is reasonably good but 119 Warning records need review

---

## Assumptions and Limitations

### Assumptions
1. Slash-separated dates (e.g. 08/31/2024) are in MM/DD/YYYY format — confirmed by values like day 31 which cannot be a month
2. Dash-separated dates (e.g. 28-11-2024) are in DD-MM-YYYY format — confirmed by values like day 28 which cannot be a month
3. Missing discount values treated as 0 when other sales fields are valid
4. Sales formula: calculated_sales = quantity × unit_price × (1 – cleaned_discount)
5. Profit formula: calculated_profit = calculated_sales – cost

### Limitations
1. Ambiguous dates like "07/09/2024" are interpreted as MM/DD — source system confirmation would eliminate this uncertainty
2. Conflicting duplicate order_ids cannot be resolved without a business audit log — manual review of 24 flagged rows is recommended
3. Root cause of 56 sales mismatches is unknown — could be unapplied discounts or data entry errors
4. Region-state mapping not validated against a master reference table

---

## Screenshots Included

| File | Shows |
|---|---|
| raw_data_preview.png | Raw dataset before cleaning — mixed formats, inconsistent text |
| cleaned_data_preview.png | Cleaned dataset with all 8 calculated columns visible |
| pivot_summary_1.png | Sales and Profit by Category & Sub-Category |
| pivot_summary_2.png | Problematic Orders by Region |

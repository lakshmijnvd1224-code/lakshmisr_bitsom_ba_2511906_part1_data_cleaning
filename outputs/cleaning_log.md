# Data Cleaning Log
## Part 1 — Business Data Cleaning, Validation & Excel Reporting
**Student:** Lakshmi S R | **ID:** bitsom_ba_2511906
**Date:** 2026-06-22
**Dataset:** raw_orders.xlsx (932 rows × 21 columns)

---

## 1. Issues Found

| # | Area | Issue | Count |
|---|------|-------|-------|
| 1 | region | Missing values | 26 |
| 2 | ship_mode | Missing values | 22 |
| 3 | discount | Missing values | 18 |
| 4 | discount | Negative values (invalid) | 15 |
| 5 | discount | Stored as percentage strings (e.g. "70%") | 8 |
| 6 | order_date / ship_date | Mixed formats — 4 different formats in same column | All rows |
| 7 | order_date / ship_date | Ship date earlier than order date | 21 |
| 8 | Multiple text fields | Inconsistent case (UPPER / lower / Mixed), extra spaces | All rows |
| 9 | order_id | Exact duplicate rows | 20 |
| 10 | order_id | Duplicate IDs with conflicting field values | 24 |
| 11 | sales | Calculation mismatch vs qty × unit_price × (1 – disc) | 56 |
| 12 | profit | Calculation mismatch vs calculated_sales – cost | 59 |

---

## 2. Cleaning Actions Performed

### Text Fields
- Applied clean_text(): stripped leading/trailing whitespace, normalized internal double-spaces
- Applied Title Case standardization to: segment, region, state, city, category, sub_category, ship_mode, payment_status, order_status, customer_name
- Result: values like "SMALL BUSINESS", "  small business  ", "Small  Business" all become "Small Business"
- product_name: whitespace-cleaned only (title case not applied to preserve product formatting)

### Date Fields
- Identified 4 date formats in raw data: DD Mon YYYY (e.g. 21 Jul 2024), YYYY-MM-DD, MM/DD/YYYY, DD-MM-YYYY
- Applied multi-format parser in order: text → ISO → US-slash → EU-dash
- All 932 dates successfully parsed (unparseable order_dates: 0, ship_dates: 0)
- Standardized output format: YYYY-MM-DD (ISO standard)
- Created shipping_delay_days = ship_date_clean − order_date_clean (number of days)

### Duplicates
- Detected 20 exact duplicate rows (all 21 fields identical)
- Removed exact duplicates keeping first occurrence → 912 records remain
- Detected 24 rows sharing an order_id but with differing field values
- Decision: conflicting records retained and flagged Warning — cannot determine correct version programmatically

### Discount Column
- Percentage strings (8 records): converted to decimal (e.g. "70%" → 0.70)
- Negative discounts (15 records): flagged Invalid; cleaned_discount = NaN
- Missing discounts (18 records): set to 0.0 per business rule BR-03

### Missing Region / Ship Mode
- 25 missing region values filled as 'Unknown' and flagged Warning
- 21 missing ship_mode values filled as 'Unknown' and flagged Warning

---

## 3. Business Rules Applied

| Rule | Condition | Action |
|------|-----------|--------|
| BR-01 | Missing region | Filled as 'Unknown'; flagged Warning |
| BR-02 | Missing ship_mode | Filled as 'Unknown'; flagged Warning |
| BR-03 | Missing discount | Set to 0.0 (other sales fields assumed valid) |
| BR-04 | Negative discount | Flagged Invalid; cleaned_discount = NaN |
| BR-05 | Discount > 1.0 (above 100%) | Flagged Invalid |
| BR-06 | Cancelled orders | Excluded from completed-sales pivot summaries |
| BR-07 | Failed payments | Excluded from completed-sales pivot summaries |
| BR-08 | Refunded orders | Separately summarized in pivot sheet 5 |
| BR-09 | Ship date before order date | Flagged Invalid; shipping_delay_days will be negative |

---

## 4. Assumptions Made

1. **Date format for slash-separated dates:** MM/DD/YYYY assumed for all slash dates. Justified by unambiguous values like "08/31/2024" where day 31 cannot be a month.
2. **Date format for dash-separated dates:** DD-MM-YYYY assumed for all dash dates. Consistent with values like "28-11-2024" where 28 cannot be a month.
3. **Missing discount treatment:** Treated as 0 only when the discount field is null. Other invalid forms (negative, %) are handled separately.
4. **Sales formula:** calculated_sales = quantity × unit_price × (1 – cleaned_discount). Standard retail sales calculation.
5. **Profit formula:** calculated_profit = calculated_sales – cost.
6. **Mismatch threshold:** A difference greater than 1% between calculated and stored values is flagged as a mismatch.
7. **Conflicting duplicate order_ids:** Both records retained and flagged — correct version cannot be determined without a business audit log.

---

## 5. Records Summary

| Action | Count |
|--------|-------|
| Raw records (original file) | 932 |
| Exact duplicate rows removed | 20 |
| Records in cleaned file | 912 |
| Records flagged Clean | 757 (83.0%) |
| Records flagged Warning | 119 (13.0%) |
| Records flagged Invalid | 36 (3.9%) |

---

## 6. Limitations

1. **Ambiguous dates:** Dates like "07/09/2024" are interpreted as July 9 (MM/DD). If the source system used DD/MM for some entries, a small number of dates may be mis-parsed. Source-system confirmation would resolve this.
2. **Conflicting duplicate order_ids:** 24 rows share an order_id with conflicting field values. Without a business audit log, the correct record cannot be identified. Manual review recommended.
3. **Sales mismatch root cause unknown:** The 56 sales mismatches could stem from unapplied discounts, rounding differences, or data entry errors. The cause cannot be determined from the data alone.
4. **Region–state validation not performed:** Some states may be mapped to incorrect regions. A master state-region reference table would be needed to validate.
5. **Negative discounts:** Business meaning of negative discount values (e.g. −0.19) is unclear — could represent surcharges, adjustments, or data entry errors. Flagged but not removed.

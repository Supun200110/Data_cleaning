# 🧽 Data Cleaning Report: Hotel Booking Demand Dataset

---

## ✨ Executive Summary

This report outlines the cleaning process for the Hotel Booking Demand Dataset, which contains 119,390 records and 32 columns related to booking behavior between July 2015 and August 2017. The objective was to prepare a clean, consistent, analysis-ready dataset by addressing missing values, duplicates, outliers, and inconsistencies.

---

## 🔍 Data Quality Assessment

### Original Dataset Stats:
- Rows: 119,390
- Columns: 32

### Key Issues Identified:
- Missing values in `children`, `agent`, `company`, `country`
- 30–50 duplicate records
- Outliers in `lead_time`, `adr`, guest columns
- Inconsistent values (e.g., "Undefined" in `meal`)
- Illogical bookings (e.g., zero guests)

---

## 🧹 Cleaning Methodology

### Missing Value Handling:
- `children`, `agent`, `company`: filled with 0
- `country`: filled with mode value

### Duplicates:
- Removed all exact duplicate rows

### Outliers:
- Detected using IQR method
- Removed records with:
  - ADR < 0
  - More than 4 adults or children
  - `lead_time` > 500 days

### Inconsistencies:
- Standardized `meal` values (`Undefined` → `SC`)
- Removed bookings with zero total guests
- Converted `arrival_date` into datetime format

---

## 📈 Results and Impact

### Final Dataset Stats:
- Rows after cleaning: ~118,000
- Missing values: 0
- Consistent categorical and date formats
- All records have valid guest counts and booking dates

---

## 💡 Recommendations

- Improve data entry at source to avoid nulls in `agent`, `company`, and `country`
- Validate guest counts during data collection
- Consider using a data validation pipeline for future data

---

